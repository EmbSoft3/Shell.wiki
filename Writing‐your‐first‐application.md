## Usage

This section walks through building and running your first Mk application, using the
[Shell](https://github.com/EmbSoft3/Shell) application as a reference example.

---

### How Mk applications work

An Mk application is a position-independent `.elf` file loaded at runtime by the dynamic loader
into a 64 KB page of external SDRAM. It is fully self-contained and references the Mk kernel API
directly — no copy of the kernel code is needed in the application binary.

Every application is structured around three components:

| Component | Description |
|-----------|-------------|
| **Application descriptor** | Declares the entry point, stack, task type, and metadata. Placed in the `.descriptor` section. |
| **Entry point** | The function called by the loader when the application is launched. Receives a `T_mkApplication*` handle. |
| **Event listeners** | Callbacks invoked by the graphical engine when input or system events occur. |

---

### Step 1 — Declare the application descriptor

Every application must declare a `T_mkApplicationDynamicHeader` structure in the `.descriptor`
linker section. This is how Mk identifies and launches your application.

```c
#define K_MK_SECTION_STACK      __attribute__((section(".stack"), used))
#define K_MK_SECTION_DESCRIPTOR __attribute__((section(".descriptor"), used))

/* Application stack — size in 32-bit words */
K_MK_SECTION_STACK uint32_t g_mkStack[1024];

/* Application descriptor */
K_MK_SECTION_DESCRIPTOR T_mkApplicationDynamicHeader g_mkApplicationDynamicHeader =
{
    /* Header */
    {
        K_MK_DISPLAY_APPLICATION_DYNAMICHEADER_MAGICNUMBER, /* Magic number — do not change */
        sizeof(T_mkApplicationDynamicHeader),               /* Header size */
        0xFFFFFFFF,                                         /* Reserved */
        1,                                                  /* Version */
        &g_mkApplicationDynamicHeader.descriptor,           /* Pointer to descriptor */
        sizeof(T_mkApplicationDescriptor),                  /* Descriptor size */
        &g_mkApplicationDynamicHeader.metadata,             /* Pointer to metadata */
        sizeof(T_mkApplicationMetadata),                    /* Metadata size */
        &g_mkApplicationDynamicHeader.args,                 /* Pointer to command-line arguments */
        sizeof(T_mkApplicationCmdLineArguments)             /* Arguments size */
    },

    /* Descriptor */
    {
        K_MK_APPLICATION_TYPE_DYNAMIC,      /* Dynamic graphical application */
        K_MK_TYPE_FLOATING_PRIVILEGED,      /* Privileged task with floating-point support */
        K_MK_TRUE,                          /* Allocate a graphical memory page */
        K_MK_FALSE,                         /* No standard memory page */
        g_mkStack,                          /* Stack address */
        1024,                               /* Stack size (32-bit words) */
        myApplication_main,                 /* Entry point */
        K_MK_NULL                           /* Argument (static applications only) */
    },

    /* Metadata */
    {
        (T_str8) "MyApp",                   /* Application name */
        (T_str8) "Author Name",             /* Author */
        (T_str8) "V1.0",                    /* Version */
        (T_str8) "Short description.",      /* Description */
        (T_str8) "myapp.bmp",               /* Icon path (relative, stored on disk) */
        K_MK_NULL                           /* Bitmap address (NULL = load from file) */
    },

    /* Command-line arguments */
    {
        { 0 }
    }
};
```

**Task types** — set in the descriptor's second field:

| Constant | Privilege | Floating-point |
|----------|-----------|----------------|
| `K_MK_TYPE_FLOATING_PRIVILEGED` | Privileged (Handler mode) | Yes |
| `K_MK_TYPE_FLOATING_UNPRIVILEGED` | Unprivileged (Thread mode) | Yes |
| `K_MK_TYPE_DEFAULT_PRIVILEGED` | Privileged | No |
| `K_MK_TYPE_DEFAULT_UNPRIVILEGED` | Unprivileged | No |

> Unprivileged tasks cannot access protected memory regions. Any violation triggers a MemFault
> and terminates the offending application cleanly.

---

### Step 2 — Define the application instance

Every application declares a single global instance that aggregates all its runtime objects.
This instance is passed by pointer to every function — it is the central state of your application.

```c
/* Application instance — one per application, declared as a global */
T_mkMyApp g_myApp;
```

The instance structure groups all the objects your application owns:

```c
typedef struct T_mkMyApp T_mkMyApp;
struct T_mkMyApp
{
    T_mkApplication*  application;  /* Handle provided by the loader — do not modify */
    T_mkMyAppMemory   memory;       /* Pointers into the graphical memory page */
    T_mkContainer*    container;    /* Graphical container (root of the UI tree) */
    T_mkLayer         layer;        /* Layer configuration (foreground/background) */
    T_mkConsole       console;      /* Console widget (output window + input prompt) */
    /* Add your own objects here: T_mkMutex, T_mkMail, custom state... */
};
```

If your application uses a console, declare a companion memory structure to hold the buffer
pointers. Mk does not allocate these buffers — you carve them out of the graphical memory page
provided by the loader (`p_application->page.gfxAddr`):

```c
typedef struct T_mkMyAppMemory T_mkMyAppMemory;
struct T_mkMyAppMemory
{
    T_mkAddr windowCache;  /* Rendering cache for the console window (ChromART/DMA2D) */
    T_mkAddr promptCache;  /* Rendering cache for the input prompt (set to NULL to disable) */
    T_mkAddr windowAddr;   /* Text buffer for the console window */
    T_mkAddr promptAddr;   /* Text buffer for the input prompt */
};
```

**Memory layout within the graphical page**

The graphical page is a contiguous block of external SDRAM allocated by Mk when the application
is launched. You partition it manually in your `init` function:

```
Graphical page  (p_application->page.gfxAddr)
│
├─ [0]                    windowCache   ← 4 × width × height bytes (ChromART back-buffer)
├─ [+ CACHE_SIZE]         windowAddr    ← text ring buffer for the console window
├─ [+ WINDOW_BUFFER_SIZE] promptAddr    ← text buffer for the input prompt
└─ remaining bytes        available for other use
```

```c
static void myApplication_initMemory(T_mkMyApp* p_app, T_mkApplication* p_application)
{
    /* windowCache starts at the base of the graphical page */
    p_app->memory.windowCache = (uint8_t*) p_application->page.gfxAddr;

    /* windowAddr follows immediately after the cache */
    p_app->memory.windowAddr  = (uint8_t*) p_app->memory.windowCache
                                + K_MK_APP_CONSOLE_CACHE_SIZE;

    /* promptAddr follows the window buffer */
    p_app->memory.promptAddr  = (uint8_t*) p_app->memory.windowAddr
                                + K_MK_APP_CONSOLE_WINDOW_SIZE;

    /* promptCache is disabled — the prompt is redrawn directly */
    p_app->memory.promptCache = K_MK_NULL;
}
```

> **Page size:** the graphical page is 1 228 800 bytes (1200 × 1024 bytes, allocated in external
> SDRAM). Plan your buffer sizes accordingly to ensure they fit within this budget.

---

### Step 3 — Write the entry point

The entry point receives the `T_mkApplication*` handle passed by the loader. It must initialize
the application, run its main loop, and call `mk_application_close()` before returning.

```c
void myApplication_main(T_mkAddr p_param)
{
    T_mkCode l_result = K_MK_OK;

    /* Retrieve the application handle provided by the loader */
    T_mkApplication* l_application = (T_mkApplication*) p_param;

    /* Initialize your application */
    l_result = myApplication_init(&g_myApp, l_application);

    /* Main loop — run until a fatal error occurs */
    while (l_result == K_MK_OK)
    {
        T_mkShellMessage l_message;

        /* Block until a message arrives in the mailbox */
        l_result = mk_mail_pend(K_MK_NULL,
                                g_myAppMessageArea.mail,
                                (T_mkAddr) &l_message,
                                K_MK_TASK_WAIT_FOREVER);

        if (l_result == K_MK_OK)
        {
            /* Process the message */
            l_result = myApplication_handleMessage(&g_myApp, &l_message);
        }
    }

    /* Clean up resources */
    myApplication_delete(&g_myApp);

    /* Close the application and return control to the system */
    mk_application_close(l_application, K_MK_NULL);

    /* Should never be reached */
    while (1) {}
}
```

---

### Step 4 — Handle input and system events

Mk uses an event-driven model. Your application registers a **container** with one or more
**listener callbacks**. The graphical engine calls these callbacks whenever an input event
(keyboard, mouse, joystick) or a system event (suspend, resume, close) occurs.

#### Application-level listener

Handles system lifecycle events: suspend, resume, close, uninstall.

```c
T_mkCode myApplication_listenApplication(
    T_mkContainer* p_container,
    T_mkField*     p_field,
    T_mkCtrlId     p_appCtrlId,
    T_mkAddr       p_appCtrl,
    T_mkCtrlEvent  p_evtCtrl,
    uint32_t       p_ctrlId)
{
    T_mkCode l_result = K_MK_OK;
    T_mkApplication* l_application = mk_container_getOwner(p_container);

    if ((p_appCtrl == l_application) && (p_appCtrlId == K_MK_CONTROL_APPLICATION))
    {
        if (p_evtCtrl == K_MK_EVENT_RESUME)
        {
            /* Application brought to foreground — restore visibility */
            mk_container_setVisibility(g_myApp.container, K_MK_FIELD_VISIBLE);
            mk_container_setActivity(g_myApp.container, K_MK_FIELD_ACTIF);
        }
        else if (p_evtCtrl == K_MK_EVENT_SUSPEND)
        {
            /* Application sent to background — hide UI */
            mk_container_setVisibility(g_myApp.container, K_MK_FIELD_INVISIBLE);
            mk_container_setActivity(g_myApp.container, K_MK_FIELD_INACTIF);
        }
        else if ((p_evtCtrl == K_MK_EVENT_CLOSE) || (p_evtCtrl == K_MK_EVENT_UNINSTALL))
        {
            /* Application is being closed — release resources */
            l_result = myApplication_delete(&g_myApp);
        }
    }

    (void) p_field; (void) p_appCtrlId; (void) p_ctrlId;
    return l_result;
}
```

#### Keyboard listener example

```c
T_mkCode myApplication_listenConsole(
    T_mkContainer* p_container,
    T_mkField*     p_field,
    T_mkCtrlId     p_appCtrlId,
    T_mkAddr       p_appCtrl,
    T_mkCtrlEvent  p_evtCtrl,
    uint32_t       p_ctrlId)
{
    T_mkCode l_result = K_MK_OK;

    if (p_appCtrlId == K_MK_CONTROL_KEYBOARD)
    {
        if ((p_field->focus == K_MK_FIELD_STATE_FOCUS) &&
            (p_evtCtrl    == K_MK_EVENT_KEY_DOWN)      &&
            (p_ctrlId     == K_MK_KEYBOARD_ENTER))
        {
            /* User pressed Enter — handle the input */
            l_result = myApplication_processInput();
        }
    }

    /* Always call the default listener to handle built-in behavior */
    if (l_result == K_MK_OK)
    {
        l_result = mk_console_defaultListener(p_container, p_field,
                                              p_appCtrlId, p_appCtrl,
                                              p_evtCtrl, p_ctrlId);
    }

    return l_result;
}
```

---

### Step 5 — Initialize the application

The initialization function sets up the graphical layer, the console, the message mailbox,
and registers the container with the graphical engine.

```c
T_mkCode myApplication_init(T_mkMyApp* p_app, T_mkApplication* p_application)
{
    T_mkCode l_result = K_MK_OK;

    /* Store the application handle */
    p_app->application = p_application;

    /* --- Graphical layer --- */
    mk_layer_init(&p_app->layer);
    mk_layer_set(&p_app->layer, K_MK_LAYER_FOREGROUND_VISIBLE);
    mk_layer_setAlpha(&p_app->layer, 255, 255);

    /* --- Console --- */
    mk_console_init(&p_app->console,
                    promptBuffer,  K_MK_APP_CONSOLE_PROMPT_SIZE,
                    windowBuffer,  K_MK_APP_CONSOLE_WINDOW_SIZE);

    mk_console_setPosition(&p_app->console, K_MK_CONSOLE_WINDOW, 5, 5);
    mk_console_setDimension(&p_app->console, K_MK_CONSOLE_WINDOW,
                            mk_display_getWidth()  - 11,
                            mk_display_getHeight() - 40);
    mk_console_setBackgroundColor(&p_app->console, K_MK_CONSOLE_WINDOW, K_MK_COLOR_ARGB_BLACK);
    mk_console_setTextColor(&p_app->console, K_MK_COLOR_ARGB_ORANGE);
    mk_console_setTextEncoding(&p_app->console, K_MK_FONT_UTF8);
    mk_console_setVisibility(&p_app->console, K_MK_FIELD_VISIBLE);
    mk_console_setFocus(&p_app->console, K_MK_FIELD_STATE_FOCUS);
    mk_console_setListener(&p_app->console, myApplication_listenConsole);

    /* --- Mailbox --- */
    if (l_result == K_MK_OK)
    {
        l_result = mk_pool_initArea(&g_myAppMessageArea.area,
                                    g_myAppMessageArea.heap,
                                    K_MK_APP_MESSAGE_AREA_SIZE);
    }

    if (l_result == K_MK_OK)
    {
        l_result = mk_mail_create(&g_myAppMessageArea.mail,
                                  K_MK_AREA_PROTECTED,
                                  &g_myAppMessageArea.area,
                                  K_MK_APP_MESSAGE_SIZE,
                                  K_MK_APP_MESSAGE_COUNT);
    }

    /* --- Container --- */
    if (l_result == K_MK_OK)
    {
        l_result = mk_container_create(&p_app->container, 0,
                                       myApplication_listenApplication,
                                       K_MK_NULL);
    }

    if (l_result == K_MK_OK)
    {
        l_result  = mk_container_addField(p_app->container, &p_app->layer.field, K_MK_NULL);
        l_result |= mk_console_addContainer(&p_app->console, p_app->container);
    }

    if (l_result == K_MK_OK)
    {
        l_result = mk_factory_addContainer(p_app->container, K_MK_NULL);
    }

    return l_result;
}
```

---

### Step 6 — Clean up on exit

Always release all resources when the application is closed or uninstalled.

```c
T_mkCode myApplication_delete(T_mkMyApp* p_app)
{
    T_mkCode l_result;

    l_result  = mk_mail_delete(g_myAppMessageArea.mail);
    l_result |= mk_console_delete(&p_app->console);

    return l_result;
}
```

---

### Step 7 — Build the application

The application Makefile is structured identically to the Mk kernel Makefile.

1. Set `TOOLCHAIN_PATH` in `Shell/Make/makefile` to your ARM toolchain directory.
2. Set `INCLUDES_API_PATH` to point to the Mk `Includes/` directory.
3. Build:

```
make clean
make all
```

This produces `shellRelease.elf` — the file to install on the target.

> The linker script (`linker.ld`) places the application descriptor first (`.descriptor` section),
> followed by `.data`, `.bss`, `.stack`, `.got`, `.text`, and `.rodata`. The `.descriptor` section
> must always come first so the loader can find the application header at the base address of the
> loaded page.

---

### Step 8 — Install and run

Copy the `.elf` file to the root of a FAT-formatted SD card or USB drive, then use the shell:

```
install shellRelease.elf
```

The application will appear in the home screen application list. To launch it directly from the
shell:

```
launch shellRelease.elf
```

To stop a running application:

```
terminate shellRelease.elf
```

To remove an installed application:

```
uninstall shellRelease.elf
```

---

### Error codes

All Mk API functions return a `T_mkCode`. Always check the return value.

| Code | Meaning |
|------|---------|
| `K_MK_OK` | Success |
| `K_MK_ERROR_PARAM` | Invalid parameter |
| `K_MK_ERROR_ISR` | Called from an interrupt handler (not allowed) |
| `K_MK_ERROR_RIGHT` | Insufficient privilege level |
| `K_MK_ERROR_TIMEOUT` | Operation timed out |
| `K_MK_ERROR_MALLOC` | Memory allocation failed |
| `K_MK_ERROR_COMM` | Communication error |
| `K_MK_ERROR_CORRUPTED` | Corrupted resource (e.g. FAT cluster table) |
| `K_MK_ERROR_FULL` | Disk full |
| `K_MK_ERROR_NOT_FOUND` | File or resource not found |
| `K_MK_ERROR_WRITE_PROTECT` | Disk is write-protected |
| `K_MK_ERROR_UNEXPECTED` | Unexpected internal error |
