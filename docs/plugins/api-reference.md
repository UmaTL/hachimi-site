# API reference

Every symbol below is resolved by exact name through `get_api` in `hachimi_init_v3` (Plugin API v3, introduced in Hachimi Edge `v0.26.0`). Passing an unknown name returns `null`. Each badge shows the minimum Hachimi Edge release that provides that symbol, and all symbols work on Windows and Android unless marked with a platform badge.

**How to read these entries:** In every example, `api` is a `'static` reference to your `Api` struct stored in `OnceLock` (from [Create your first plugin](development#create-your-first-plugin)). `ui` is the pointer Hachimi passes to your GUI callback, and `state` is your plugin's own settings struct.

## Plugin API compatibility

Hachimi Edge introduced Plugin API v3 (`hachimi_init_v3` and `get_api`) in **`v0.26.0`**. Later releases added more functions to `get_api` without raising the `version` number past `3`.

Checking `version >= 3` only confirms that `get_api` and the baseline symbols from `v0.26.0` exist. Calling `get_api` for a symbol added in `v0.33.0` or `v0.34.0` returns `null` on older API v3 builds.

### Hachimi Edge release history

Plugin API v3 requires Hachimi Edge `v0.26.0` or newer on both Windows and Android. Older releases (`v0.25.4` and earlier) only supported legacy API v1 and v2 plugins and are not covered here. On those older builds, plugins were Windows only through `v0.21.6` and gained Android support in `v0.22.0`.

Expand a release below to see which symbols were added in that version:

::: details v0.26.0

- [`android_dex_call_static_noargs`](#androiddexcallstaticnoargs)
- [`android_dex_call_static_string`](#androiddexcallstaticstring)
- [`android_dex_load`](#androiddexload)
- [`android_dex_unload`](#androiddexunload)
- [`gui_close_window`](#guiclosewindow)
- [`gui_get_menu_width`](#guigetmenuwidth)
- [`gui_new_window_id`](#guinewwindowid)
- [`gui_register_menu_item`](#guiregistermenuitem)
- [`gui_register_menu_item_icon`](#guiregistermenuitemicon)
- [`gui_register_menu_section`](#guiregistermenusection)
- [`gui_register_menu_section_with_icon`](#guiregistermenusectionwithicon)
- [`gui_set_menu_width`](#guisetmenuwidth)
- [`gui_show_notification`](#guishownotification)
- [`gui_show_window`](#guishowwindow)
- [`gui_ui_button`](#guiuibutton)
- [`gui_ui_checkbox`](#guiuicheckbox)
- [`gui_ui_colored_label`](#guiuicoloredlabel)
- [`gui_ui_combo_menu`](#guiuicombomenu)
- [`gui_ui_end_row`](#guiuiendrow)
- [`gui_ui_grid`](#guiuigrid)
- [`gui_ui_heading`](#guiuiheading)
- [`gui_ui_horizontal`](#guiuihorizontal)
- [`gui_ui_label`](#guiuilabel)
- [`gui_ui_separator`](#guiuiseparator)
- [`gui_ui_small`](#guiuismall)
- [`gui_ui_small_button`](#guiuismallbutton)
- [`gui_ui_text_edit_singleline`](#guiuitexteditsingleline)
- [`hachimi_get_base_dir`](#hachimigetbasedir)
- [`hachimi_get_data_path`](#hachimigetdatapath)
- [`hachimi_get_interceptor`](#hachimigetinterceptor)
- [`hachimi_instance`](#hachimiinstance)
- [`hachimi_register_on_game_initialized`](#hachimiregisterongameinitialized)
- [`hachimi_register_present_callback`](#hachimiregisterpresentcallback)
- [`il2cpp_class_get_methods`](#il2cppclassgetmethods)
- [`il2cpp_create_array`](#il2cppcreatearray)
- [`il2cpp_find_nested_class`](#il2cppfindnestedclass)
- [`il2cpp_get_assembly_image`](#il2cppgetassemblyimage)
- [`il2cpp_get_attached_threads`](#il2cppgetattachedthreads)
- [`il2cpp_get_class`](#il2cppgetclass)
- [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname)
- [`il2cpp_get_field_value`](#il2cppgetfieldvalue)
- [`il2cpp_get_main_thread`](#il2cppgetmainthread)
- [`il2cpp_get_method`](#il2cppgetmethod)
- [`il2cpp_get_method_addr`](#il2cppgetmethodaddr)
- [`il2cpp_get_method_addr_cached`](#il2cppgetmethodaddrcached)
- [`il2cpp_get_method_cached`](#il2cppgetmethodcached)
- [`il2cpp_get_method_overload`](#il2cppgetmethodoverload)
- [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr)
- [`il2cpp_get_singleton_like_instance`](#il2cppgetsingletonlikeinstance)
- [`il2cpp_get_static_field_value`](#il2cppgetstaticfieldvalue)
- [`il2cpp_object_new`](#il2cppobjectnew)
- [`il2cpp_resolve_icall`](#il2cppresolveicall)
- [`il2cpp_resolve_symbol`](#il2cppresolvesymbol)
- [`il2cpp_runtime_object_init`](#il2cppruntimeobjectinit)
- [`il2cpp_schedule_on_thread`](#il2cppscheduleonthread)
- [`il2cpp_set_field_value`](#il2cppsetfieldvalue)
- [`il2cpp_set_static_field_value`](#il2cppsetstaticfieldvalue)
- [`il2cpp_string_chars`](#il2cppstringchars)
- [`il2cpp_string_length`](#il2cppstringlength)
- [`il2cpp_string_new`](#il2cppstringnew)
- [`il2cpp_unbox`](#il2cppunbox)
- [`interceptor_get_trampoline_addr`](#interceptorgettrampolineaddr)
- [`interceptor_hook`](#interceptorhook)
- [`interceptor_hook_vtable`](#interceptorhookvtable)
- [`interceptor_unhook`](#interceptorunhook)
- [`log`](#log)

:::

::: details v0.33.0

- [`gui_ui_add_space`](#guiuiaddspace)
- [`gui_ui_collapsing_header`](#guiuicollapsingheader)
- [`gui_ui_color_edit`](#guiuicoloredit)
- [`gui_ui_drag_value_f32`](#guiuidragvaluef32)
- [`gui_ui_drag_value_i32`](#guiuidragvaluei32)
- [`gui_ui_enabled`](#guiuienabled)
- [`gui_ui_group`](#guiuigroup)
- [`gui_ui_horizontal_wrapped`](#guiuihorizontalwrapped)
- [`gui_ui_image`](#guiuiimage)
- [`gui_ui_progress_bar`](#guiuiprogressbar)
- [`gui_ui_scroll_area`](#guiuiscrollarea)
- [`gui_ui_slider_f32`](#guiuisliderf32)
- [`gui_ui_slider_i32`](#guiuislideri32)
- [`gui_ui_slider_u32`](#guiuislideru32)
- [`gui_ui_tabs`](#guiuitabs)
- [`gui_ui_vertical`](#guiuivertical)
- [`gui_ui_with_layout`](#guiuiwithlayout)

:::

::: details v0.34.0

- [`gui_window_on_close`](#guiwindowonclose)

:::

### Runtime symbol checks

Resolve required baseline functions from `v0.26.0` first, and store any `v0.33.0+` or `v0.34.0+` functions in `Option<...>`. When a newer symbol returns `null`, log a warning, notify the user with [`gui_show_notification`](#guishownotification), and fall back or disable that feature instead of crashing.

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    mem,
};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
type GuiWindowCloseCallback = extern "C" fn(userdata: *mut c_void);

struct CompatApi {
    // Baseline API v3 (v0.26.0+): required for startup and user alerts.
    log: unsafe extern "C" fn(i32, *const c_char, *const c_char),
    gui_show_notification: unsafe extern "C" fn(*const c_char) -> bool,
    // Added in v0.33.0: may be `None` on v0.26.0 to v0.32.0.
    gui_ui_slider_f32:
        Option<unsafe extern "C" fn(*mut c_void, *const c_char, *mut f32, f32, f32) -> bool>,
    // Added in v0.34.0: returns `None` on v0.33.1 and older.
    gui_window_on_close: Option<unsafe extern "C" fn(i32, Option<GuiWindowCloseCallback>) -> bool>,
}

unsafe fn lookup<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}

unsafe fn resolve_with_compat_checks(get_api: HachimiGetApiFn) -> Option<CompatApi> {
    let log: unsafe extern "C" fn(i32, *const c_char, *const c_char) = lookup(get_api, c"log")?;
    let gui_show_notification: unsafe extern "C" fn(*const c_char) -> bool =
        lookup(get_api, c"gui_show_notification")?;
    let gui_ui_slider_f32 = lookup(get_api, c"gui_ui_slider_f32");
    let gui_window_on_close = lookup(get_api, c"gui_window_on_close");

    if gui_window_on_close.is_none() {
        log(
            2,
            c"MyPlugin".as_ptr(),
            c"gui_window_on_close requires Hachimi Edge v0.34.0+; using fallback".as_ptr(),
        );
        gui_show_notification(c"MyPlugin: update Hachimi Edge for full window support".as_ptr());
    }

    if gui_ui_slider_f32.is_none() {
        log(
            2,
            c"MyPlugin".as_ptr(),
            c"gui_ui_slider_f32 requires Hachimi Edge v0.33.0+; hiding slider".as_ptr(),
        );
    }

    Some(CompatApi {
        log,
        gui_show_notification,
        gui_ui_slider_f32,
        gui_window_on_close,
    })
}
```

## Migrating from API v2 to v3

Every v2 `Vtable` field name maps 1:1 to a `get_api` symbol string with the same C-ABI signature. Existing function call sites stay unchanged after updating initialization.

### Migration steps

1. Replace `hachimi_init(vtable: *const Vtable, version: i32)` with `hachimi_init_v3(get_api: HachimiGetApiFn, version: i32)` and check `version < 3`. If both exports exist in the same plugin, Hachimi calls `hachimi_init_v3` and ignores `hachimi_init`.
1. Remove the legacy `#[repr(C)] struct Vtable` and define a private struct holding only the function pointers your plugin calls.
1. Resolve each old `Vtable` field name as a C string through `get_api` (for example `c"interceptor_hook"`, `c"il2cpp_get_class"`, and `c"gui_register_menu_item"`).
1. Replace `static mut` storage with `OnceLock<Api>` to prevent data races between the render thread and Unity threads.
1. Wrap optional v3 symbols in `Option<fn(...)>` because `get_api` returns `null` for unknown names, and skip them if `None`.

### Before and after

Before (API v2):

```text
#[no_mangle]
pub extern "C" fn hachimi_init(vtable: *const Vtable, version: i32) -> InitResult {
    if vtable.is_null() || version < 2 {
        return InitResult::Error;
    }
    unsafe { VTABLE = Some(&*vtable); }
    unsafe {
        let vt = VTABLE.unwrap();
        (vt.log)(3, c"MyPlugin".as_ptr(), c"Loaded".as_ptr());
    }
    InitResult::Ok
}
```

After (API v3):

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    mem,
    sync::OnceLock,
};

#[repr(i32)]
#[derive(Debug, Clone, Copy, Eq, PartialEq)]
pub enum InitResult {
    Error = 0,
    Ok = 1,
}

pub type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
pub type GuiWindowCloseCallback = extern "C" fn(userdata: *mut c_void);

struct MigratedApi {
    log: unsafe extern "C" fn(i32, *const c_char, *const c_char),
    gui_window_on_close: Option<unsafe extern "C" fn(i32, Option<GuiWindowCloseCallback>) -> bool>,
}

static MIGRATED_API: OnceLock<MigratedApi> = OnceLock::new();

unsafe fn resolve<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}

#[no_mangle]
pub extern "C" fn hachimi_init_v3(get_api: HachimiGetApiFn, version: i32) -> InitResult {
    if version < 3 {
        return InitResult::Error;
    }

    let api = unsafe {
        let Some(log) = resolve(get_api, c"log") else {
            return InitResult::Error;
        };
        let gui_window_on_close = resolve(get_api, c"gui_window_on_close");
        MigratedApi {
            log,
            gui_window_on_close,
        }
    };

    if MIGRATED_API.set(api).is_err() {
        return InitResult::Error;
    }

    if let Some(api) = MIGRATED_API.get() {
        unsafe {
            (api.log)(3, c"MyPlugin".as_ptr(), c"Loaded via v3".as_ptr());
            if api.gui_window_on_close.is_none() {
                (api.log)(2, c"MyPlugin".as_ptr(), c"gui_window_on_close unavailable".as_ptr());
            }
        }
    }

    InitResult::Ok
}
```

## Callback types

Hachimi's overlay uses an immediate-mode GUI (`egui`), so registering a menu section or window does not build a widget tree once at startup. Instead, Hachimi calls your draw callbacks from scratch on every rendered frame while visible, and layout functions invoke their callback synchronously before returning.

Define the callback type aliases below when calling host functions that accept C callbacks:

```rust
pub type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
pub type GuiMenuCallback = extern "C" fn(userdata: *mut c_void);
pub type GuiMenuSectionCallback = extern "C" fn(ui: *mut c_void, userdata: *mut c_void);
pub type GuiUiCallback = extern "C" fn(ui: *mut c_void, userdata: *mut c_void);
pub type GuiWindowCallback = extern "C" fn(ui: *mut c_void, userdata: *mut c_void);
pub type GuiWindowCloseCallback = extern "C" fn(userdata: *mut c_void);
pub type GameInitializedCallback = unsafe extern "C" fn(userdata: *mut c_void);
pub type PresentCallback = unsafe extern "C" fn(swapchain: *mut c_void, userdata: *mut c_void);
```

| Callback type | Used by | Execution frequency | Thread and `userdata` lifetime |
| :--- | :--- | :--- | :--- |
| `HachimiGetApiFn` | Passed into `hachimi_init_v3` | Host lookup helper (call as needed) | Any thread |
| `GuiMenuCallback` | [`gui_register_menu_item`](#guiregistermenuitem) | **Run-many (on click):** once each time the user clicks the button | Graphics thread. Stored until exit (`'static` or heap `userdata`). |
| `GuiMenuSectionCallback` | [`gui_register_menu_section`](#guiregistermenusection), [`gui_register_menu_section_with_icon`](#guiregistermenusectionwithicon) | **Run-many (every frame):** every rendered frame while the main menu is open | Graphics thread. Stored until exit (`'static` or heap `userdata`). |
| `GuiWindowCallback` | [`gui_show_window`](#guishowwindow) (`contents_callback`, `bottom_callback`) | **Run-many (every frame):** every rendered frame while the window stays open | Graphics thread. Stored until window closes (`'static` or heap `userdata`). |
| `GuiWindowCloseCallback` | [`gui_window_on_close`](#guiwindowonclose) | **Run-once (on close):** once when the window closes or is replaced | Graphics thread. Stored until window closes. |
| `GuiUiCallback` | [`gui_ui_horizontal`](#guiuihorizontal), [`gui_ui_horizontal_wrapped`](#guiuihorizontalwrapped), [`gui_ui_vertical`](#guiuivertical), [`gui_ui_grid`](#guiuigrid), [`gui_ui_group`](#guiuigroup), [`gui_ui_scroll_area`](#guiuiscrollarea), [`gui_ui_tabs`](#guiuitabs), [`gui_ui_enabled`](#guiuienabled), [`gui_ui_with_layout`](#guiuiwithlayout), [`gui_ui_collapsing_header`](#guiuicollapsingheader) | **Immediate (once per call):** runs synchronously before returning ([`gui_ui_collapsing_header`](#guiuicollapsingheader) runs only while expanded) | Graphics thread. Not stored across frames, so local stack `userdata` is safe. |
| `GameInitializedCallback` | [`hachimi_register_on_game_initialized`](#hachimiregisterongameinitialized) | **Run-many (per game init):** once each time `GameSystem::InitializeGame` completes after registration | Unity main thread. Stored until exit (`'static` or heap `userdata`). |
| `PresentCallback` | [`hachimi_register_present_callback`](#hachimiregisterpresentcallback) | **Run-many (every frame):** once on every Windows DirectX `Present` frame | Windows render thread. Stored until exit (`'static` or heap `userdata`). |
| `unsafe extern "C" fn()` | [`il2cpp_schedule_on_thread`](#il2cppscheduleonthread) | **Run-once (queued):** runs once on the target thread's `SynchronizationContext` | Target Unity thread. Not repeated. |

## Core and instance

### `hachimi_instance` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets a pointer to Hachimi's main instance inside the running game. You pass this pointer to [`hachimi_get_interceptor`](#hachimigetinterceptor) before installing function hooks.

**Signature:**

```rust
unsafe extern "C" fn() -> *const c_void
```

**Returns:** A pointer (`*const c_void`) to Hachimi's active host instance. Treat it as a handle and do not dereference it directly.

**Example:**

```rust
// Step 1: get Hachimi's main instance.
let hachimi = unsafe { (api.hachimi_instance)() };
// Step 2: get the hook manager from it.
let _interceptor = unsafe { (api.hachimi_get_interceptor)(hachimi) };
```

### `hachimi_get_interceptor` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets Hachimi's hook manager (`Interceptor`) from the main Hachimi instance. Pass this handle to [`interceptor_hook`](#interceptorhook), [`interceptor_hook_vtable`](#interceptorhookvtable), [`interceptor_get_trampoline_addr`](#interceptorgettrampolineaddr), and [`interceptor_unhook`](#interceptorunhook).

**Signature:**

```rust
unsafe extern "C" fn(this: *const c_void) -> *const c_void
```

**Parameters:**

- `this`: the Hachimi pointer returned by [`hachimi_instance`](#hachimiinstance).

**Returns:** A pointer (`*const c_void`) to Hachimi's hook manager.

**Safety:** `this` must be the non-null pointer returned by [`hachimi_instance`](#hachimiinstance).

**Example:**

```rust
let hachimi = unsafe { (api.hachimi_instance)() };
let interceptor = unsafe { (api.hachimi_get_interceptor)(hachimi) };

if !target_addr.is_null() {
    let _trampoline = unsafe {
        (api.interceptor_hook)(interceptor, target_addr, my_hook as *mut c_void)
    };
}
```

## Lifecycle and paths

### `hachimi_register_on_game_initialized` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Registers a function that Hachimi calls whenever the game finishes `GameSystem::InitializeGame`. Use this if you need to re-apply settings after a soft restart.

**Signature:**

```rust
unsafe extern "C" fn(
    callback: Option<GameInitializedCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `callback`: your `unsafe extern "C" fn(userdata: *mut c_void)` function, wrapped in `Some(...)`.
- `userdata`: a custom pointer passed back to `callback` when it runs (pass `std::ptr::null_mut()` if you do not need one).

**Returns:** `true` when registered, or `false` if `callback` is `None`.

**Callback execution:** **Run-many (per game init).** Stored until process exit and called on Unity's main thread each time `GameSystem::InitializeGame` completes after registration.

`GameSystem::on_game_initialized()` already runs once before `hachimi_init_v3`, so install your initial hooks inside `hachimi_init_v3`. Never call `hachimi_register_on_game_initialized` from inside its own callback, or the game will freeze (deadlock).

**Example:**

```rust
unsafe extern "C" fn on_game_ready(userdata: *mut c_void) {
    let api = &*(userdata as *const Api);
    (api.log)(3, c"MyPlugin".as_ptr(), c"Game finished initializing".as_ptr());
}

// Pass a `'static` `api` pointer (from `OnceLock::get`), never a stack-local variable.
let registered = unsafe {
    (api.hachimi_register_on_game_initialized)(
        Some(on_game_ready),
        (api as *const Api) as *mut c_void,
    )
};
if !registered {
    unsafe { (api.log)(2, c"MyPlugin".as_ptr(), c"Failed to register init callback".as_ptr()); }
}
```

### `hachimi_register_present_callback` <Badge type="info" text="Windows only" /> <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Registers a function that runs once per rendered frame on Windows, right when DirectX 11 calls `IDXGISwapChain::Present`. Use this for low-level DirectX work that must run every frame.

**Signature:**

```rust
unsafe extern "C" fn(
    callback: Option<PresentCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `callback`: your `unsafe extern "C" fn(swapchain: *mut c_void, userdata: *mut c_void)` function, wrapped in `Some(...)`. `swapchain` is the raw DirectX `IDXGISwapChain*` pointer.
- `userdata`: a custom pointer passed back to `callback` on every frame (pass `std::ptr::null_mut()` if unused).

**Returns:** `true` on Windows when registered. Always returns `false` on Android or when `callback` is `None`.

**Callback execution:** **Run-many (every frame).** Stored until process exit and called on every Windows DirectX `Present` frame.

Keep this callback fast because it runs every frame. Never call `hachimi_register_present_callback` from inside its own callback, or the game will freeze (deadlock).

**Example:**

```rust
use std::sync::atomic::{AtomicU64, Ordering};

static PRESENT_FRAMES: AtomicU64 = AtomicU64::new(0);

unsafe extern "C" fn on_present(_swapchain: *mut c_void, _userdata: *mut c_void) {
    PRESENT_FRAMES.fetch_add(1, Ordering::Relaxed);
}

#[cfg(target_os = "windows")]
let _registered = unsafe {
    (api.hachimi_register_present_callback)(Some(on_present), std::ptr::null_mut())
};
```

### `hachimi_get_base_dir` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets the folder where Hachimi stores `config.json` and translation files. Save your own plugin's config file, cache, and logs inside this folder so paths work on any PC or Android device.

**Signature:**

```rust
unsafe extern "C" fn() -> *const c_char
```

**Returns:** A null-terminated UTF-8 folder path (`*const c_char`) owned by Hachimi. It stays valid until the game exits.

**Safety:** Do not free or modify the returned pointer.

**Example:**

```rust
let ptr = unsafe { (api.hachimi_get_base_dir)() };
if !ptr.is_null() {
    let base_dir = unsafe { CStr::from_ptr(ptr).to_string_lossy() };
    let config_file = std::path::PathBuf::from(base_dir.as_ref()).join("myplugin.cfg");
    let _exists = config_file.exists();
}
```

### `hachimi_get_data_path` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets the folder where the game stores its own persistent files, such as `master/master.mdb`. Use this path for reading game files without hardcoding drive letters or Android package paths.

**Signature:**

```rust
unsafe extern "C" fn() -> *const c_char
```

**Returns:** A null-terminated UTF-8 folder path (`*const c_char`) owned by Hachimi. On Android, this is `/data/data/<package>/files`. On Windows, this is `<game_dir>/<exe>_Data/Persistent` when `master/master.mdb` is there, or Unity's `Application.persistentDataPath` otherwise.

**Safety:** Treat this folder as read-only for plugins, and do not free or modify the returned pointer.

**Example:**

```rust
let ptr = unsafe { (api.hachimi_get_data_path)() };
if !ptr.is_null() {
    let data_dir = unsafe { CStr::from_ptr(ptr).to_string_lossy() };
    let master_mdb = std::path::PathBuf::from(data_dir.as_ref())
        .join("master")
        .join("master.mdb");
    if master_mdb.exists() {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Found master.mdb".as_ptr()); }
    }
}
```

## Logging

### `log` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Prints a message to Hachimi's log output (Android `logcat`, or Hachimi's console and log file on Windows). Use this to confirm your plugin loaded and to diagnose errors.

**Signature:**

```rust
unsafe extern "C" fn(
    level: i32,
    target: *const c_char,
    message: *const c_char,
)
```

**Parameters:**

- `level`: message severity number: `1` = Error, `2` = Warn, `3` = Info, `4` = Debug, `5` = Trace. Any other number defaults to Info (`3`).
- `target`: short label identifying your plugin (for example `c"MyPlugin"`).
- `message`: the text you want to print.

**Returns:** Nothing (`()`).

**Safety:** Both `target` and `message` must be valid, non-null, null-terminated C strings.

**Example:**

```rust
// Log fixed messages with zero heap allocation using c"..." literals.
unsafe {
    (api.log)(3, c"MyPlugin".as_ptr(), c"Plugin started".as_ptr());
    (api.log)(2, c"MyPlugin".as_ptr(), c"Config file missing, using defaults".as_ptr());
}

// For dynamic text, store the CString in a variable until `log` returns.
if let Ok(msg) = std::ffi::CString::new(format!("Loaded {} items", 42)) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

## Interceptor (function hooking)

Hooking redirects a game function so your Rust function runs whenever the game calls it. Hachimi tracks each active hook by the address of your Rust hook function (**`hook_addr`**), not by `orig_addr`. Always write a separate Rust hook function for each game method you hook at the same time.

### `interceptor_hook` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Redirects a game function (`orig_addr`) to your own Rust function (`hook_addr`). Hachimi saves the original instructions in a small stub called a trampoline so your hook can still call the original game code.

**Signature:**

```rust
unsafe extern "C" fn(
    this: *const c_void,
    orig_addr: *mut c_void,
    hook_addr: *mut c_void,
) -> *mut c_void
```

**Parameters:**

- `this`: the hook manager pointer from [`hachimi_get_interceptor`](#hachimigetinterceptor).
- `orig_addr`: memory address of the game method you want to hook (from [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) or [`il2cpp_resolve_icall`](#il2cppresolveicall)).
- `hook_addr`: your `unsafe extern "C" fn` hook function cast to `*mut c_void`. Its parameters and return type must match the game method.

**Returns:** The trampoline pointer (`*mut c_void`) used to call the original game function, or `null` if hooking failed. If `hook_addr` is already hooked, returns its existing trampoline.

**Example:**

```rust
use std::sync::atomic::{AtomicPtr, Ordering};

static ORIG_GET_WIDTH: AtomicPtr<c_void> = AtomicPtr::new(std::ptr::null_mut());

unsafe extern "C" fn get_width_hook() -> i32 {
    let tramp = ORIG_GET_WIDTH.load(Ordering::Acquire);
    if tramp.is_null() {
        return 0;
    }
    let orig: unsafe extern "C" fn() -> i32 = std::mem::transmute(tramp);
    orig()
}

let target = unsafe { (api.il2cpp_resolve_icall)(c"UnityEngine.Screen::get_width()".as_ptr()) };
if !target.is_null() {
    let tramp = unsafe {
        (api.interceptor_hook)(interceptor, target, get_width_hook as *mut c_void)
    };
    if !tramp.is_null() {
        ORIG_GET_WIDTH.store(tramp, Ordering::Release);
    }
}
```

### `interceptor_hook_vtable` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Replaces one virtual function pointer inside a C++ or Windows COM object's virtual method table (vtable). Use this for native interfaces like DirectX `IDXGISwapChain` where functions live in a vtable array instead of IL2CPP.

**Signature:**

```rust
unsafe extern "C" fn(
    this: *const c_void,
    vtable: *mut *mut c_void,
    vtable_index: usize,
    hook_addr: *mut c_void,
) -> *mut c_void
```

**Parameters:**

- `this`: the hook manager pointer from [`hachimi_get_interceptor`](#hachimigetinterceptor).
- `vtable`: pointer to the first entry of the object's vtable array.
- `vtable_index`: zero-based slot number in the vtable (for example slot `8` is `IDXGISwapChain::Present`).
- `hook_addr`: your `unsafe extern "C" fn` hook function cast to `*mut c_void`.

**Returns:** The previous function pointer from that vtable slot (call it to run the original method), or `null` on failure. If `hook_addr` is already hooked, returns its existing trampoline.

**Example:**

```rust
use std::sync::atomic::{AtomicPtr, Ordering};

static ORIG_VTABLE_FN: AtomicPtr<c_void> = AtomicPtr::new(std::ptr::null_mut());

if !vtable_ptr.is_null() {
    let prev = unsafe {
        (api.interceptor_hook_vtable)(interceptor, vtable_ptr, 8, my_vtable_hook as *mut c_void)
    };
    if !prev.is_null() {
        ORIG_VTABLE_FN.store(prev, Ordering::Release);
    }
}
```

### `interceptor_get_trampoline_addr` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Finds the trampoline pointer that Hachimi created when you installed `hook_addr`. Storing the trampoline in an `AtomicPtr` is faster, while this function fetches it later without a separate static variable.

**Signature:**

```rust
unsafe extern "C" fn(
    this: *const c_void,
    hook_addr: *mut c_void,
) -> *mut c_void
```

**Parameters:**

- `this`: the hook manager pointer from [`hachimi_get_interceptor`](#hachimigetinterceptor).
- `hook_addr`: your Rust hook function pointer (the exact same function passed to [`interceptor_hook`](#interceptorhook)).

**Returns:** The saved trampoline pointer (`*mut c_void`), or `null` if `hook_addr` is not hooked.

**Example:**

```rust
let tramp = unsafe {
    (api.interceptor_get_trampoline_addr)(interceptor, my_hook as *mut c_void)
};
if !tramp.is_null() {
    let orig: unsafe extern "C" fn() = unsafe { std::mem::transmute(tramp) };
    unsafe { orig(); }
}
```

### `interceptor_unhook` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Removes an active hook and restores the game function back to its original code or vtable entry. Prefer keeping hooks installed and toggling behavior with an `AtomicBool`, and only unhook when tearing down.

**Signature:**

```rust
unsafe extern "C" fn(
    this: *const c_void,
    hook_addr: *mut c_void,
) -> *mut c_void
```

**Parameters:**

- `this`: the hook manager pointer from [`hachimi_get_interceptor`](#hachimigetinterceptor).
- `hook_addr`: your Rust hook function pointer (the exact same function passed to [`interceptor_hook`](#interceptorhook)).

**Returns:** The original game function address (`orig_addr`), or `null` if `hook_addr` was not hooked.

**Example:**

```rust
let restored_addr = unsafe {
    (api.interceptor_unhook)(interceptor, my_hook as *mut c_void)
};
if !restored_addr.is_null() {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Hook removed".as_ptr()); }
}
```

## IL2CPP runtime

Unity converts C# code into native code using **IL2CPP**, while keeping runtime lookup tables for assemblies (DLLs), classes, methods, and fields. Always check returned pointers for `null` before using them, and pass non-null `c"..."` strings for all name parameters.

### Symbols, assemblies, and classes

#### `il2cpp_resolve_symbol` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Finds any exported C function inside Unity's IL2CPP library (`GameAssembly.dll` on Windows, `libil2cpp.so` on Android). Use this when you need a low-level IL2CPP C function from `il2cpp-api-functions.h` that Hachimi does not wrap directly.

**Signature:**

```rust
unsafe extern "C" fn(name: *const c_char) -> *mut c_void
```

**Parameters:**

- `name`: exact C function name from `il2cpp-api-functions.h` (for example `c"il2cpp_domain_get"` or `c"il2cpp_field_get_offset"`).

**Returns:** A raw function pointer (`*mut c_void`), or `null` if the export does not exist or `name` is not valid UTF-8.

**Example:**

```rust
let ptr = unsafe { (api.il2cpp_resolve_symbol)(c"il2cpp_field_get_offset".as_ptr()) };
if !ptr.is_null() && !field.is_null() {
    let get_offset: unsafe extern "C" fn(*mut c_void) -> usize = unsafe {
        std::mem::transmute(ptr)
    };
    let offset = unsafe { get_offset(field) };
    if let Ok(msg) = std::ffi::CString::new(format!("Field offset: 0x{offset:X}")) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
    }
}
```

#### `il2cpp_get_assembly_image` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Opens one loaded C# DLL (called an assembly image in IL2CPP) so you can look up classes inside it. This is always Step 1 before calling [`il2cpp_get_class`](#il2cppgetclass).

**Signature:**

```rust
unsafe extern "C" fn(assembly_name: *const c_char) -> *const c_void
```

**Parameters:**

- `assembly_name`: the `// Dll : ...` name from `dump.cs`, such as `c"umamusume.dll"` for game classes or `c"UnityEngine.CoreModule.dll"` for Unity classes.

**Returns:** A pointer to the assembly image (`*const c_void`), or `null` if that DLL is not loaded.

**Example:**

```rust
let img = unsafe { (api.il2cpp_get_assembly_image)(c"UnityEngine.CoreModule.dll".as_ptr()) };
if !img.is_null() {
    let tex_class = unsafe {
        (api.il2cpp_get_class)(img, c"UnityEngine".as_ptr(), c"Texture2D".as_ptr())
    };
    if !tex_class.is_null() {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Found UnityEngine.Texture2D".as_ptr()); }
    }
}
```

#### `il2cpp_get_class` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Finds a C# class or struct inside an assembly image by its namespace and class name. This is Step 2 before looking up methods, fields, or singletons on that class.

**Signature:**

```rust
unsafe extern "C" fn(
    image: *const c_void,
    namespace: *const c_char,
    class_name: *const c_char,
) -> *mut c_void
```

**Parameters:**

- `image`: the assembly image pointer returned by [`il2cpp_get_assembly_image`](#il2cppgetassemblyimage).
- `namespace`: the C# `namespace` from `dump.cs` (for example `c"UnityEngine"` or `c"Gallop"`). Pass `c""` if the class has no namespace.
- `class_name`: the exact C# class or struct name (for example `c"Texture2D"`).

**Returns:** A pointer to the class (`*mut c_void`), or `null` if the namespace or class name does not match.

**Example:**

```rust
let tex_class = unsafe {
    (api.il2cpp_get_class)(image, c"UnityEngine".as_ptr(), c"Texture2D".as_ptr())
};
if !tex_class.is_null() {
    let read_pixels = unsafe {
        (api.il2cpp_get_method_addr)(tex_class, c"ReadPixels".as_ptr(), 3)
    };
    if !read_pixels.is_null() {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Found Texture2D.ReadPixels".as_ptr()); }
    }
}
```

#### `il2cpp_find_nested_class` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Finds a nested class or enum declared inside another C# class (written as `OuterClass.InnerClass` in C#). Look up the outer class with [`il2cpp_get_class`](#il2cppgetclass) first, then pass it here.

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
) -> *mut c_void
```

**Parameters:**

- `class`: the outer class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: the inner class name by itself (for example `c"InnerState"`, without the outer class name).

**Returns:** A pointer to the nested class (`*mut c_void`), or `null` if no nested type has that name.

**Example:**

```rust
let nested = unsafe { (api.il2cpp_find_nested_class)(parent_class, c"InnerState".as_ptr()) };
if !nested.is_null() {
    let ready_field = unsafe { (api.il2cpp_get_field_from_name)(nested, c"_ready".as_ptr()) };
    if !ready_field.is_null() {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Found InnerState._ready".as_ptr()); }
    }
}
```

### Methods and overloads

#### `il2cpp_get_method` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets a C# method's metadata handle (`MethodInfo*`) by name and parameter count. Use this if you need metadata for `il2cpp_runtime_invoke`, or use [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) when hooking.

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
    args_count: i32,
) -> *const c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact method name from `dump.cs`. For C# properties like `width`, use `c"get_width"` or `c"set_width"`.
- `args_count`: how many C# parameters the method takes (do not count the hidden `this` pointer). Pass `-1` to match any count.

**Returns:** A pointer to the method's `MethodInfo` (`*const c_void`), or `null` if not found.

**Example:**

```rust
// Matches `public void ReadPixels(Rect source, int destX, int destY)` (3 C# parameters).
let method = unsafe { (api.il2cpp_get_method)(klass, c"ReadPixels".as_ptr(), 3) };
if !method.is_null() {
    // The first pointer-sized field of MethodInfo is its native code address.
    let _native_addr = unsafe { *(method as *const *mut c_void) };
}
```

#### `il2cpp_get_method_addr` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets the native machine-code address of a normal C# method so you can hook it with [`interceptor_hook`](#interceptorhook). For Unity engine icalls (`extern` engine methods), use [`il2cpp_resolve_icall`](#il2cppresolveicall) instead.

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
    args_count: i32,
) -> *mut c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact method name from `dump.cs`.
- `args_count`: number of C# parameters (excluding the hidden `this` pointer). Pass `-1` to match any parameter count.

**Returns:** The method's native address (`*mut c_void`), or `null` if the method was not found.

**Example:**

```rust
let addr = unsafe { (api.il2cpp_get_method_addr)(klass, c"ReadPixels".as_ptr(), 3) };
if !addr.is_null() {
    let tramp = unsafe { (api.interceptor_hook)(interceptor, addr, my_hook as *mut c_void) };
    if !tramp.is_null() {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Hooked ReadPixels".as_ptr()); }
    }
}
```

#### `il2cpp_get_method_cached` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Works like [`il2cpp_get_method`](#il2cppgetmethod), except Hachimi remembers the result in a cache. Use this when looking up the same method repeatedly so IL2CPP does not scan the class every time.

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
    args_count: i32,
) -> *const c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact method name from `dump.cs`.
- `args_count`: number of C# parameters (excluding `this`), or `-1` for any count.

**Returns:** The cached `MethodInfo*` pointer, or `null` if not found (missing methods are also cached).

**Example:**

```rust
let method = unsafe { (api.il2cpp_get_method_cached)(klass, c"MoveNext".as_ptr(), 0) };
if !method.is_null() {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Found MoveNext".as_ptr()); }
}
```

#### `il2cpp_get_method_addr_cached` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Works like [`il2cpp_get_method_addr`](#il2cppgetmethodaddr), except Hachimi caches the resolved address. Use this when calling or looking up a C# method repeatedly.

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
    args_count: i32,
) -> *mut c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact method name from `dump.cs`.
- `args_count`: number of C# parameters (excluding `this`), or `-1` for any count.

**Returns:** The method's native address (`*mut c_void`), or `null` if not found.

**Example:**

```rust
let addr = unsafe { (api.il2cpp_get_method_addr_cached)(klass, c"get_name".as_ptr(), 0) };
if !addr.is_null() && !obj.is_null() {
    // Call C# `string Object.get_name()` directly on `obj`.
    let get_name: unsafe extern "C" fn(*mut c_void) -> *mut c_void = unsafe {
        std::mem::transmute(addr)
    };
    let _name_str = unsafe { get_name(obj) };
}
```

#### `il2cpp_get_method_overload` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Picks one exact method when a class defines multiple overloads with the same name and the same parameter count (such as `Load(string, int)` vs `Load(int, int)`).

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
    params: *const u32,
    param_count: usize,
) -> *const c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact method name.
- `params`: pointer to an array of `u32` type codes from `il2cpp-blob.h` matching each C# parameter in order. Common codes: `0x02` (`bool`), `0x08` (`int`), `0x09` (`uint`), `0x0a` (`long`), `0x0c` (`float`), `0x0d` (`double`), `0x0e` (`string`), `0x11` (`struct`/`enum`), `0x12` (`class`).
- `param_count`: number of type codes in `params`.

**Returns:** The matching `MethodInfo*` pointer (`*const c_void`), or `null` if no overload matches those types.

**Example:**

```rust
const IL2CPP_TYPE_STRING: u32 = 0x0e;
const IL2CPP_TYPE_I4: u32 = 0x08;

// Select `Load(string, int)` instead of `Load(int, int)`.
let params = [IL2CPP_TYPE_STRING, IL2CPP_TYPE_I4];
let method = unsafe {
    (api.il2cpp_get_method_overload)(klass, c"Load".as_ptr(), params.as_ptr(), params.len())
};
if !method.is_null() {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Matched Load(string, int)".as_ptr()); }
}
```

#### `il2cpp_get_method_overload_addr` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Same as [`il2cpp_get_method_overload`](#il2cppgetmethodoverload), except it returns the native function address directly so you can hook it with [`interceptor_hook`](#interceptorhook).

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
    params: *const u32,
    param_count: usize,
) -> *mut c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact method name.
- `params`: pointer to an array of `u32` type codes (see [`il2cpp_get_method_overload`](#il2cppgetmethodoverload) for common codes).
- `param_count`: number of type codes in `params`.

**Returns:** The matching method's native address (`*mut c_void`), or `null` if no overload matches.

**Example:**

```rust
const IL2CPP_TYPE_R4: u32 = 0x0c; // C# float

// Hook `SetScale(float, float)` without matching `SetScale(int, int)`.
let params = [IL2CPP_TYPE_R4, IL2CPP_TYPE_R4];
let addr = unsafe {
    (api.il2cpp_get_method_overload_addr)(klass, c"SetScale".as_ptr(), params.as_ptr(), params.len())
};
if !addr.is_null() {
    let _tramp = unsafe { (api.interceptor_hook)(interceptor, addr, my_hook as *mut c_void) };
}
```

#### `il2cpp_class_get_methods` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Loops through every method declared on a class, returning one `MethodInfo*` per call. Useful for debugging or counting methods when you do not know a method's exact parameter count.

**Signature:**

```rust
unsafe extern "C" fn(
    klass: *mut c_void,
    iter: *mut *mut c_void,
) -> *const c_void
```

**Parameters:**

- `klass`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `iter`: pointer to a local `*mut c_void` variable that starts at `std::ptr::null_mut()`. IL2CPP updates it on each step.

**Returns:** The next `MethodInfo*` pointer on `klass`, or `null` when there are no more methods.

**Example:**

```rust
let mut iter: *mut c_void = std::ptr::null_mut();
let mut count = 0usize;
loop {
    let method = unsafe { (api.il2cpp_class_get_methods)(klass, &mut iter) };
    if method.is_null() {
        break;
    }
    count += 1;
}
if let Ok(msg) = std::ffi::CString::new(format!("Class has {count} methods")) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

#### `il2cpp_resolve_icall` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Finds the native C++ address of a Unity engine internal call (icall), such as `Screen.get_width` or `Time.set_timeScale`. Use this instead of [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) when hooking `UnityEngine.*` engine bindings.

**Signature:**

```rust
unsafe extern "C" fn(name: *const c_char) -> *mut c_void
```

**Parameters:**

- `name`: icall signature formatted as `"<Namespace>.<Class>::<Method>(<FullParamTypes>)"` with no spaces and full .NET parameter names (like `System.Single` for `float` or `System.Int32` for `int`).

**Returns:** The C++ function address (`*mut c_void`), or `null` if that icall does not exist.

**Example:**

```rust
let addr = unsafe {
    (api.il2cpp_resolve_icall)(c"UnityEngine.Time::set_timeScale(System.Single)".as_ptr())
};
if !addr.is_null() {
    // Call Unity's `Time.timeScale = 1.0f` directly.
    let set_time_scale: unsafe extern "C" fn(f32) = unsafe { std::mem::transmute(addr) };
    unsafe { set_time_scale(1.0); }
}
```

### Fields

#### `il2cpp_get_field_from_name` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Looks up a C# field on a class by name so you can read or change its value. Works for both instance fields and `static` fields.

**Signature:**

```rust
unsafe extern "C" fn(
    class: *mut c_void,
    name: *const c_char,
) -> *mut c_void
```

**Parameters:**

- `class`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).
- `name`: exact C# field name from `dump.cs` (including any leading `_`, such as `c"_speed"`).

**Returns:** A field handle (`*mut c_void`) to pass to the field getter and setter functions, or `null` if the field does not exist.

**Example:**

```rust
let speed_field = unsafe { (api.il2cpp_get_field_from_name)(klass, c"_speed".as_ptr()) };
if !speed_field.is_null() && !obj.is_null() {
    let mut speed: f32 = 0.0;
    unsafe { (api.il2cpp_get_field_value)(obj, speed_field, (&mut speed as *mut f32).cast()); }
}
```

#### `il2cpp_get_field_value` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Reads the current value of an instance (non-`static`) C# field from a live game object and copies it into your local Rust variable.

**Signature:**

```rust
unsafe extern "C" fn(
    obj: *mut c_void,
    field: *mut c_void,
    out_value: *mut c_void,
)
```

**Parameters:**

- `obj`: the live C# object pointer (for example a hook's `this` pointer or a singleton).
- `field`: the field handle from [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname).
- `out_value`: pointer to a local Rust variable whose type matches the C# field (`&mut i32` for `int`, `&mut f32` for `float`, `&mut *mut c_void` for `string` or `class`).

**Returns:** Nothing (`()`). The field's value is written into your local variable.

**Safety:** `obj` and `field` must be non-null, and your local variable's size must match the C# field's type.

**Example:**

```rust
let mut speed: f32 = 0.0;
unsafe {
    (api.il2cpp_get_field_value)(obj, field, (&mut speed as *mut f32).cast());
}
if let Ok(msg) = std::ffi::CString::new(format!("Current speed: {speed:.2}")) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

#### `il2cpp_set_field_value` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Changes the value of an instance (non-`static`) C# field on a live game object.

**Signature:**

```rust
unsafe extern "C" fn(
    obj: *mut c_void,
    field: *mut c_void,
    value: *const c_void,
)
```

**Parameters:**

- `obj`: the live C# object pointer.
- `field`: the field handle from [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname).
- `value`: for numbers, booleans, and structs (`int`, `float`, `bool`, `struct`), pass a pointer to your local Rust variable (`&new_speed`). For `string`, `class`, or array fields, pass the object pointer directly (not `&ptr`).

**Returns:** Nothing (`()`).

**Safety:** `obj` and `field` must be non-null. Passing `&new_tag` instead of `new_tag` for a `string` or `class` field will corrupt memory.

**Example:**

```rust
// 1. Writing a value-type field (`float`): pass `&new_speed`.
let new_speed: f32 = 1.5;
unsafe {
    (api.il2cpp_set_field_value)(obj, field, (&new_speed as *const f32).cast());
}

// 2. Writing a `string` or `class` field: pass the managed pointer directly (not `&new_tag`).
let new_tag = unsafe { (api.il2cpp_string_new)(c"FastMode".as_ptr()) };
if !new_tag.is_null() {
    unsafe { (api.il2cpp_set_field_value)(obj, field, new_tag.cast_const()); }
}
```

#### `il2cpp_get_static_field_value` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Reads a `static` C# field (a field shared by the whole class, so no object pointer is needed) into your local Rust variable.

**Signature:**

```rust
unsafe extern "C" fn(field: *mut c_void, out_value: *mut c_void)
```

**Parameters:**

- `field`: the `static` field handle from [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname).
- `out_value`: pointer to a local Rust variable matching the C# field's type (`&mut bool` for `bool`, `&mut i32` for `int`, etc.).

**Returns:** Nothing (`()`). The static field's value is written into your local variable.

**Safety:** `field` must be a non-null `static` field handle.

**Example:**

```rust
let mut debug_enabled = false;
unsafe {
    (api.il2cpp_get_static_field_value)(static_field, (&mut debug_enabled as *mut bool).cast());
}
if debug_enabled {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Debug flag is ON".as_ptr()); }
}
```

#### `il2cpp_set_static_field_value` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Changes the value of a `static` C# field on a class.

**Signature:**

```rust
unsafe extern "C" fn(field: *mut c_void, value: *const c_void)
```

**Parameters:**

- `field`: the `static` field handle from [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname).
- `value`: for value types (`int`, `bool`, `struct`), pass a pointer to your local variable (`&enabled`). For reference types (`string`, `class`, arrays), pass the managed object pointer directly (not `&ptr`).

**Returns:** Nothing (`()`).

**Safety:** `field` must be a non-null `static` field handle.

**Example:**

```rust
// Toggle a `static bool` field to true.
let enabled = true;
unsafe {
    (api.il2cpp_set_static_field_value)(static_field, (&enabled as *const bool).cast());
}
```

### Objects, arrays, and singletons

#### `il2cpp_object_new` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Allocates a brand-new, zero-filled C# object in Unity's managed memory. This does not run the C# constructor yet, so call [`il2cpp_runtime_object_init`](#il2cppruntimeobjectinit) right after.

**Signature:**

```rust
unsafe extern "C" fn(klass: *const c_void) -> *mut c_void
```

**Parameters:**

- `klass`: the class pointer from [`il2cpp_get_class`](#il2cppgetclass).

**Returns:** A pointer to the new C# object (`*mut c_void`), or `null` if allocation failed.

**Example:**

```rust
let new_obj = unsafe { (api.il2cpp_object_new)(klass) };
if !new_obj.is_null() {
    // Run the class's default constructor before using `new_obj`.
    unsafe { (api.il2cpp_runtime_object_init)(new_obj); }
}
```

#### `il2cpp_runtime_object_init` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Runs the default parameterless C# constructor (`.ctor()`) on an object you created with [`il2cpp_object_new`](#il2cppobjectnew).

**Signature:**

```rust
unsafe extern "C" fn(object: *mut c_void)
```

**Parameters:**

- `object`: the non-null object pointer returned by [`il2cpp_object_new`](#il2cppobjectnew).

**Returns:** Nothing (`()`).

**Example:**

```rust
let new_obj = unsafe { (api.il2cpp_object_new)(klass) };
if !new_obj.is_null() {
    unsafe { (api.il2cpp_runtime_object_init)(new_obj); }
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Created and initialized object".as_ptr()); }
}
```

#### `il2cpp_unbox` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Extracts the raw value (like an `i32`, `bool`, or `struct`) from a C# value that was wrapped inside an object (boxing). Use this when a C# method returns a `System.Object` holding a number or struct.

**Signature:**

```rust
unsafe extern "C" fn(obj: *mut c_void) -> *mut c_void
```

**Parameters:**

- `obj`: non-null pointer to the boxed C# value object.

**Returns:** A raw pointer (`*mut c_void`) to the unboxed bytes inside `obj`.

**Example:**

```rust
if !boxed_int.is_null() {
    let raw = unsafe { (api.il2cpp_unbox)(boxed_int) };
    if !raw.is_null() {
        let value: i32 = unsafe { *(raw as *const i32) };
        if let Ok(msg) = std::ffi::CString::new(format!("Unboxed value: {value}")) {
            unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
        }
    }
}
```

#### `il2cpp_create_array` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Creates a new zero-filled C# 1D array (`T[]`) of a given length in managed memory. Use this when you need to pass a `byte[]` or `int[]` into a C# method.

**Signature:**

```rust
unsafe extern "C" fn(
    element_type: *mut c_void,
    length: usize,
) -> *mut c_void
```

**Parameters:**

- `element_type`: the class pointer of one element (for example `System.Byte` for a `byte[]` array).
- `length`: how many elements the array should hold.

**Returns:** A pointer to the new C# array (`*mut c_void`), or `null` if allocation failed.

**Example:**

```rust
let byte_array = unsafe { (api.il2cpp_create_array)(byte_class, 256) };
if !byte_array.is_null() {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Allocated 256-byte C# array".as_ptr()); }
}
```

#### `il2cpp_get_singleton_like_instance` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets the active instance of a game manager class (a singleton) by automatically finding and calling its 0-argument `get_Instance()` method.

**Signature:**

```rust
unsafe extern "C" fn(class: *mut c_void) -> *mut c_void
```

**Parameters:**

- `class`: the manager class pointer from [`il2cpp_get_class`](#il2cppgetclass).

**Returns:** The active manager object pointer (`*mut c_void`), or `null` if the class has no `get_Instance()` method or has not been created yet.

**Example:**

```rust
let manager = unsafe { (api.il2cpp_get_singleton_like_instance)(manager_class) };
if !manager.is_null() {
    let mut speed: f32 = 0.0;
    unsafe { (api.il2cpp_get_field_value)(manager, field, (&mut speed as *mut f32).cast()); }
}
```

### Strings

#### `il2cpp_string_new` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Creates a new C# `string` (`System.String`) from a Rust UTF-8 C string. Use this whenever you need to pass text to a C# method or write a C# `string` field.

**Signature:**

```rust
unsafe extern "C" fn(text: *const c_char) -> *mut c_void
```

**Parameters:**

- `text`: a valid, null-terminated UTF-8 C string (such as `c"Umamusume"`).

**Returns:** A pointer to the new C# string (`*mut c_void`), or `null` if allocation failed.

**Example:**

```rust
let label = unsafe { (api.il2cpp_string_new)(c"Umamusume".as_ptr()) };
if !label.is_null() {
    // Store the new C# string into a `string` field on `obj`.
    unsafe { (api.il2cpp_set_field_value)(obj, field, label.cast_const()); }
}
```

#### `il2cpp_string_chars` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets a pointer to the UTF-16 characters (`u16`) inside a C# `string`. Pair this with [`il2cpp_string_length`](#il2cppstringlength) to convert a C# string into a Rust `String`.

**Signature:**

```rust
unsafe extern "C" fn(s: *mut c_void) -> *mut u16
```

**Parameters:**

- `s`: the C# string pointer (may be `null`).

**Returns:** A pointer to the first UTF-16 character (`*mut u16`), or `null` if `s` is `null`.

**Example:**

```rust
let len = unsafe { (api.il2cpp_string_length)(managed) };
let chars = unsafe { (api.il2cpp_string_chars)(managed) };
if len > 0 && !chars.is_null() {
    let utf16 = unsafe { std::slice::from_raw_parts(chars, len as usize) };
    let text = String::from_utf16_lossy(utf16);
    if let Ok(cmsg) = std::ffi::CString::new(text) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), cmsg.as_ptr()); }
    }
}
```

#### `il2cpp_string_length` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets the number of UTF-16 characters inside a C# `string`. Always check that this is greater than `0` before reading characters with [`il2cpp_string_chars`](#il2cppstringchars).

**Signature:**

```rust
unsafe extern "C" fn(s: *mut c_void) -> i32
```

**Parameters:**

- `s`: the C# string pointer (may be `null`).

**Returns:** The character count (`i32`), or `0` if `s` is `null`.

**Example:**

```rust
let len = unsafe { (api.il2cpp_string_length)(managed) };
if let Ok(msg) = std::ffi::CString::new(format!("C# string has {len} UTF-16 units")) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

### Threads

#### `il2cpp_get_main_thread` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets the handle for Unity's main game thread. Pass this to [`il2cpp_schedule_on_thread`](#il2cppscheduleonthread) when a GUI button needs to run Unity APIs safely.

**Signature:**

```rust
unsafe extern "C" fn() -> *mut c_void
```

**Returns:** A pointer (`*mut c_void`) to Unity's main `Il2CppThread`.

**Example:**

```rust
unsafe extern "C" fn on_main_thread() {
    // Runs on Unity's main thread.
}

let main_thread = unsafe { (api.il2cpp_get_main_thread)() };
if !main_thread.is_null() {
    unsafe { (api.il2cpp_schedule_on_thread)(main_thread, on_main_thread); }
}
```

#### `il2cpp_get_attached_threads` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Gets a list of all threads currently registered with the IL2CPP runtime. Useful for diagnostics when inspecting which background threads are attached to Unity.

**Signature:**

```rust
unsafe extern "C" fn(out_size: *mut usize) -> *mut *mut c_void
```

**Parameters:**

- `out_size`: pointer to a `usize` where IL2CPP writes how many threads are in the returned array.

**Returns:** A pointer to an array of `Il2CppThread*` pointers (`*mut *mut c_void`), or `null` if none.

**Example:**

```rust
let mut count: usize = 0;
let threads_ptr = unsafe { (api.il2cpp_get_attached_threads)(&mut count) };
let threads = if threads_ptr.is_null() {
    &[]
} else {
    unsafe { std::slice::from_raw_parts(threads_ptr, count) }
};
if let Ok(msg) = std::ffi::CString::new(format!("Attached IL2CPP threads: {}", threads.len())) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

#### `il2cpp_schedule_on_thread` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Queues a Rust function to run on a specific Unity thread (using that thread's `SynchronizationContext`). Use this with [`il2cpp_get_main_thread`](#il2cppgetmainthread) because menu buttons run on the graphics thread, where calling Unity scene APIs can crash.

**Signature:**

```rust
unsafe extern "C" fn(
    thread: *mut c_void,
    callback: unsafe extern "C" fn(),
)
```

**Parameters:**

- `thread`: the target thread pointer (usually from [`il2cpp_get_main_thread`](#il2cppgetmainthread)).
- `callback`: your 0-argument `unsafe extern "C" fn()` function to run on that thread.

**Returns:** Nothing (`()`). If `thread` has no `SynchronizationContext` (`_syncContext`), Hachimi logs an error and drops `callback`.

**Callback execution:** **Run-once (queued).** Posts one `SendOrPostCallback` to the target thread and does not repeat.

**Example:**

```rust
unsafe extern "C" fn refresh_scene() {
    // Safe to touch Unity GameObjects, Cameras, and singletons here.
}

// Call from a GUI button click to move work onto Unity's main thread.
let main_thread = unsafe { (api.il2cpp_get_main_thread)() };
if !main_thread.is_null() {
    unsafe { (api.il2cpp_schedule_on_thread)(main_thread, refresh_scene); }
}
```

## GUI: Menu registration, notifications, and dimensions

### `gui_register_menu_item` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Adds a button under the **Plugins** heading in Hachimi's main menu. Call this once inside `hachimi_init_v3` to give users a quick action or a button that opens your plugin's window.

**Signature:**

```rust
unsafe extern "C" fn(
    label: *const c_char,
    callback: Option<GuiMenuCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `label`: text displayed on the menu button.
- `callback`: function called when the user clicks the button (`Some(my_fn)`). Passing `None` adds a button that does nothing.
- `userdata`: optional pointer passed to `callback` on every click (pass `std::ptr::null_mut()` if unused).

**Returns:** `true` when added, or `false` if `label` is `null` or not valid UTF-8.

**Callback execution:** **Run-many (on click).** Stored until process exit and called on the graphics thread each time the user clicks the button.

**Example:**

```rust
extern "C" fn on_open_tool(userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe { (api.gui_show_notification)(c"Tool button clicked".as_ptr()); }
}

// Pass a `'static` `api` pointer (from `OnceLock::get`), never a stack-local variable.
let _ok = unsafe {
    (api.gui_register_menu_item)(
        c"Open Tool".as_ptr(),
        Some(on_open_tool),
        (api as *const Api) as *mut c_void,
    )
};
```

### `gui_register_menu_item_icon` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Adds a small `18 x 18` PNG icon next to a menu button registered with [`gui_register_menu_item`](#guiregistermenuitem). You can call this before or after registering the button, or call it again to swap the icon.

**Signature:**

```rust
unsafe extern "C" fn(
    label: *const c_char,
    icon_uri: *const c_char,
    icon_ptr: *const u8,
    icon_len: usize,
) -> bool
```

**Parameters:**

- `label`: exact button text matching [`gui_register_menu_item`](#guiregistermenuitem).
- `icon_uri`: optional custom image cache key, or `std::ptr::null()` to let Hachimi generate `bytes://plugin-icon/<label>.png`.
- `icon_ptr`: pointer to the raw PNG file bytes (usually embedded with `include_bytes!`).
- `icon_len`: byte length of the PNG buffer.

**Returns:** `true` when registered. Returns `false` if `label` is `null` or empty, if `icon_uri` is empty or invalid UTF-8, or if `icon_ptr` is `null` or `icon_len == 0`.

**Example:**

```rust
// In a real plugin, load your PNG at compile time with `include_bytes!("../icon.png")`.
let icon_png: &[u8] = &[0x89, b'P', b'N', b'G'];
let _ok = unsafe {
    (api.gui_register_menu_item_icon)(
        c"Open Tool".as_ptr(),
        std::ptr::null(),
        icon_png.as_ptr(),
        icon_png.len(),
    )
};
```

### `gui_register_menu_section` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Adds your own panel of widgets directly inside Hachimi's main side menu. Hachimi calls your callback every frame while the menu is open. Best for one to three quick controls.

**Signature:**

```rust
unsafe extern "C" fn(
    callback: Option<GuiMenuSectionCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `callback`: your render function (`Some(draw_section)`) that receives the `ui` pointer and draws controls with `gui_ui_*`.
- `userdata`: optional pointer passed to `callback` on every frame.

**Returns:** `true` when registered, or `false` if `callback` is `None`.

**Callback execution:** **Run-many (every frame).** Stored until process exit and called every frame while Hachimi's main menu is visible, not once at startup.

**Example:**

```rust
extern "C" fn draw_section(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_heading)(ui, c"My Plugin".as_ptr());
        if (api.gui_ui_button)(ui, c"Ping".as_ptr()) {
            (api.gui_show_notification)(c"Pong".as_ptr());
        }
    }
}

// Pass a `'static` `api` pointer (from `OnceLock::get`), never a stack-local variable.
let _ok = unsafe {
    (api.gui_register_menu_section)(Some(draw_section), (api as *const Api) as *mut c_void)
};
```

### `gui_register_menu_section_with_icon` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Same as [`gui_register_menu_section`](#guiregistermenusection), except Hachimi automatically draws an `18 x 18` PNG icon and title row above your widgets.

**Signature:**

```rust
unsafe extern "C" fn(
    title: *const c_char,
    icon_uri: *const c_char,
    icon_ptr: *const u8,
    icon_len: usize,
    callback: Option<GuiMenuSectionCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `title`: non-empty heading text displayed next to the icon.
- `icon_uri`: optional custom cache key, or `std::ptr::null()` to auto-generate `bytes://plugin-section/<title>.png`.
- `icon_ptr`: pointer to raw PNG file bytes.
- `icon_len`: byte length of the PNG buffer.
- `callback`: your per-frame render function (`Some(draw_section)`).
- `userdata`: optional pointer passed to `callback` on every frame.

**Returns:** `true` when registered. Returns `false` if `callback` is `None`, `title` is `null` or empty, `icon_uri` is empty or invalid UTF-8, or `icon_ptr` is `null` or `icon_len == 0`.

**Callback execution:** **Run-many (every frame).** Stored until process exit and called every frame while Hachimi's main menu is visible, not once at startup.

**Example:**

```rust
extern "C" fn draw_section(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe { (api.gui_ui_label)(ui, c"Plugin active".as_ptr()); }
}

let icon_png: &[u8] = &[0x89, b'P', b'N', b'G'];
// Pass a `'static` `api` pointer (from `OnceLock::get`), never a stack-local variable.
let _ok = unsafe {
    (api.gui_register_menu_section_with_icon)(
        c"My Plugin".as_ptr(),
        std::ptr::null(),
        icon_png.as_ptr(),
        icon_png.len(),
        Some(draw_section),
        (api as *const Api) as *mut c_void,
    )
};
```

### `gui_show_notification` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Pops up a temporary toast message in Hachimi's overlay (for example to confirm that settings were saved).

**Signature:**

```rust
unsafe extern "C" fn(message: *const c_char) -> bool
```

**Parameters:**

- `message`: non-null UTF-8 text to display.

**Returns:** `true` when queued, or `false` if `message` is `null` or invalid UTF-8.

**Example:**

```rust
let shown = unsafe { (api.gui_show_notification)(c"Settings saved".as_ptr()) };
if !shown {
    unsafe { (api.log)(2, c"MyPlugin".as_ptr(), c"Notification rejected".as_ptr()); }
}
```

### `gui_get_menu_width` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Checks how wide Hachimi's main side menu was on the previous frame (in logical screen points). Useful if you want to adjust layout spacing to match the menu width.

**Signature:**

```rust
unsafe extern "C" fn() -> f32
```

**Returns:** The menu width (`f32`). Returns `200.0` before the menu has rendered its first frame.

**Example:**

```rust
let width = unsafe { (api.gui_get_menu_width)() };
if let Ok(msg) = std::ffi::CString::new(format!("Menu width: {width:.0} pt")) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

### `gui_set_menu_width` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Sets an exact width for Hachimi's main menu on the next frame. The width resets back to automatic sizing after one frame unless you call this again.

**Signature:**

```rust
unsafe extern "C" fn(width: f32)
```

**Parameters:**

- `width`: target width in logical points (for example `260.0`).

**Returns:** Nothing (`()`).

::: warning Global menu width
`gui_set_menu_width` resizes the main menu for **every** plugin section, not only yours. Prefer [`gui_ui_horizontal_wrapped`](#guiuihorizontalwrapped) or [`gui_ui_grid`](#guiuigrid) to fit wide controls inside the default width.
:::

**Example:**

```rust
// Widen the main menu to 260 points for the next frame.
unsafe { (api.gui_set_menu_width)(260.0); }
```

## GUI: Standalone windows

### `gui_new_window_id` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Generates a unique ID number (`0`, `1`, `2`, ...) for a floating window so your plugin's windows never clash with another plugin's windows.

**Signature:**

```rust
unsafe extern "C" fn() -> i32
```

**Returns:** A unique window ID (`i32`). Save it in an `AtomicI32` and reuse it so clicking your menu button replaces the open window instead of opening duplicates.

**Example:**

```rust
use std::sync::atomic::{AtomicI32, Ordering};

static MY_WIN_ID: AtomicI32 = AtomicI32::new(-1);

let mut id = MY_WIN_ID.load(Ordering::Acquire);
if id < 0 {
    id = unsafe { (api.gui_new_window_id)() };
    MY_WIN_ID.store(id, Ordering::Release);
}
```

### `gui_show_window` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Opens a floating window with a scrollable main area and an optional pinned footer bar (for buttons like **Apply** and **Close**). Calling this again with the same `id` replaces the existing window.

**Signature:**

```rust
unsafe extern "C" fn(
    id: i32,
    title: *const c_char,
    contents_callback: Option<GuiWindowCallback>,
    bottom_callback: Option<GuiWindowCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `id`: window ID from [`gui_new_window_id`](#guinewwindowid).
- `title`: text shown in the window's title bar.
- `contents_callback`: optional function that draws the scrollable main body every frame.
- `bottom_callback`: optional function that draws a pinned footer below the scroll area every frame.
- `userdata`: optional pointer passed to `contents_callback`, `bottom_callback`, and [`gui_window_on_close`](#guiwindowonclose).

**Returns:** `true` when the window was queued to open, or `false` if `title` is `null` or invalid UTF-8.

**Callback execution:** **Run-many (every frame).** Both `contents_callback` and `bottom_callback` run on every frame while the window stays open.

**Example:**

```rust
extern "C" fn draw_body(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_heading)(ui, c"Inspector".as_ptr());
        (api.gui_ui_label)(ui, c"Window body scrolls automatically.".as_ptr());
    }
}

// Pass a `'static` `api` pointer (or heap `Box::into_raw`), never a stack-local variable.
let opened = unsafe {
    (api.gui_show_window)(
        win_id,
        c"Inspector".as_ptr(),
        Some(draw_body),
        None,
        (api as *const Api) as *mut c_void,
    )
};
if !opened {
    unsafe { (api.log)(2, c"MyPlugin".as_ptr(), c"Failed to open window".as_ptr()); }
}
```

### `gui_window_on_close` <Badge type="tip" text="Added in Hachimi Edge v0.34.0+" />

Registers a cleanup function that runs once when window `id` closes (whether the user clicks `[X]`, you call [`gui_close_window`](#guiclosewindow), you replace the window, or the GUI shuts down). Use this to free heap `userdata` with `Box::from_raw`.

**Signature:**

```rust
unsafe extern "C" fn(
    id: i32,
    callback: Option<GuiWindowCloseCallback>,
) -> bool
```

**Parameters:**

- `id`: window ID from [`gui_new_window_id`](#guinewwindowid).
- `callback`: your cleanup function (`Some(cleanup)`), or `None` to remove a previously set close callback.

**Returns:** `true`. Call this before [`gui_show_window`](#guishowwindow) so cleanup is active from frame 1.

**Callback execution:** **Run-once (on close).** Called once when the window closes (`[X]`, [`gui_close_window`](#guiclosewindow), or replacement with the same `id`).

**Example:**

```rust
struct Draft {
    opacity: f32,
}

extern "C" fn free_draft(userdata: *mut c_void) {
    if !userdata.is_null() {
        unsafe { drop(Box::from_raw(userdata as *mut Draft)); }
    }
}

let raw_draft = Box::into_raw(Box::new(Draft { opacity: 0.85 })).cast::<c_void>();
unsafe { (api.gui_window_on_close)(win_id, Some(free_draft)); }
let opened = unsafe {
    (api.gui_show_window)(win_id, c"Settings".as_ptr(), None, None, raw_draft)
};
if !opened {
    unsafe { drop(Box::from_raw(raw_draft as *mut Draft)); }
}
```

### `gui_close_window` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Closes the floating window with matching `id` on the next GUI frame. Hachimi automatically calls that window's [`gui_window_on_close`](#guiwindowonclose) callback after closing it.

**Signature:**

```rust
unsafe extern "C" fn(id: i32)
```

**Parameters:**

- `id`: window ID to close.

**Returns:** Nothing (`()`).

**Example:**

```rust
// Inside your window's footer callback, close the window when the user clicks "Close".
if unsafe { (api.gui_ui_button)(ui, c"Close".as_ptr()) } {
    unsafe { (api.gui_close_window)(win_id); }
}
```

## GUI: Text and display widgets

Every `gui_ui_*` function draws one widget inside a menu section, window, or layout callback using the `ui` pointer Hachimi passes to that callback. If `ui` is `null`, these functions return `false` safely.

The snippet below combines the text, color, separator, and spacing widgets in one draw callback:

```rust
unsafe {
    (api.gui_ui_heading)(ui, c"Overlay Settings".as_ptr());
    (api.gui_ui_label)(ui, c"Auto-save enabled".as_ptr());
    (api.gui_ui_small)(ui, c"Saved 1 second ago".as_ptr());
    if state.is_ready {
        (api.gui_ui_colored_label)(ui, 80, 220, 120, 255, c"Hook active".as_ptr());
    } else {
        (api.gui_ui_colored_label)(ui, 230, 90, 90, 255, c"Hook paused".as_ptr());
    }
    (api.gui_ui_separator)(ui);
    (api.gui_ui_add_space)(ui, 8.0);
}
```

### `gui_ui_heading` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws a large bold title to separate sections inside your menu or window.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: title text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

### `gui_ui_label` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws normal body text inside your menu or window.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

### `gui_ui_small` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws smaller secondary text, such as hints, footnotes, or timestamps under a control.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

### `gui_ui_colored_label` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws colored text using red, green, blue, and transparency numbers from `0` to `255` (for example green for active status or red for errors).

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    r: u8,
    g: u8,
    b: u8,
    a: u8,
    text: *const c_char,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `r`: red amount from `0` to `255`.
- `g`: green amount from `0` to `255`.
- `b`: blue amount from `0` to `255`.
- `a`: opacity from `0` (invisible) to `255` (solid).
- `text`: text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

### `gui_ui_separator` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws a thin dividing line between groups of widgets (horizontal in vertical menus, vertical inside horizontal rows).

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

### `gui_ui_progress_bar` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a thin Hachimi-styled progress bar (`4.0 * scale` points tall) to show download, loading, or task progress.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    progress: f32,
    width: f32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `progress`: progress fraction from `0.0` (0%) to `1.0` (100%).
- `width`: bar width in logical points, or `0.0` to stretch across the full panel width.

**Returns:** `true` when drawn. Returns `false` if `ui` is `null`, if `progress` or `width` is `NaN`/`inf`, or if `width < 0.0`.

**Example:**

```rust
let completed_steps = 13.0f32;
let total_steps = 20.0f32;
let ratio = (completed_steps / total_steps).clamp(0.0, 1.0);
unsafe {
    (api.gui_ui_label)(ui, c"Loading assets...".as_ptr());
    (api.gui_ui_progress_bar)(ui, ratio, 0.0);
}
```

### `gui_ui_image` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Displays a PNG image at an exact size inside your menu or window, caching the decoded texture under `id`.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    id: *const c_char,
    bytes: *const u8,
    bytes_len: usize,
    width: f32,
    height: f32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `id`: unique name for this image (for example `c"preview_thumb"`) so Hachimi caches it without clashing with other images.
- `bytes`: pointer to raw PNG file bytes (usually from `include_bytes!`).
- `bytes_len`: byte length of the PNG buffer.
- `width`: display width in logical points (must be greater than `0.0`).
- `height`: display height in logical points (must be greater than `0.0`).

**Returns:** `true` when drawn. Returns `false` if `ui` or `bytes` is `null`, `bytes_len == 0`, or `width`/`height` is `<= 0.0` or non-finite.

**Example:**

```rust
// In a real plugin, use `include_bytes!("../thumb.png")`.
let png_bytes: &[u8] = &[0x89, b'P', b'N', b'G'];
unsafe {
    (api.gui_ui_image)(
        ui,
        c"preview_thumb".as_ptr(),
        png_bytes.as_ptr(),
        png_bytes.len(),
        64.0,
        64.0,
    );
}
```

## GUI: Input and control widgets

### `gui_ui_button` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws a standard clickable button. Put your action inside an `if` block because this returns `true` only on the single frame the user clicks it.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: text shown on the button.

**Returns:** `true` on the frame the button is clicked, otherwise `false`.

**Example:**

```rust
if unsafe { (api.gui_ui_button)(ui, c"Reload config".as_ptr()) } {
    unsafe { (api.gui_show_notification)(c"Config reloaded".as_ptr()); }
}
```

### `gui_ui_small_button` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws a smaller button with tighter padding. Handy for placing compact actions like **Reset** or **Copy** next to another control.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: text shown on the button.

**Returns:** `true` on the frame the button is clicked, otherwise `false`.

**Example:**

```rust
if unsafe { (api.gui_ui_small_button)(ui, c"Reset FOV".as_ptr()) } {
    state.fov = 60.0;
    unsafe { (api.gui_show_notification)(c"FOV reset to 60".as_ptr()); }
}
```

### `gui_ui_checkbox` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws an on/off checkbox linked to a `bool` in your plugin's state. When the user clicks it, Hachimi flips your `bool` and returns `true` so you know to save or apply the change.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    text: *const c_char,
    value: *mut bool,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: label shown next to the checkbox.
- `value`: mutable pointer (`&mut my_bool`) that Hachimi reads and updates.

**Returns:** `true` on the frame the checkbox is toggled, otherwise `false` (or `false` if `ui` or `value` is `null`).

**Example:**

```rust
if unsafe { (api.gui_ui_checkbox)(ui, c"Auto-hide HUD".as_ptr(), &mut state.auto_hide) } {
    let msg = if state.auto_hide {
        c"Auto-hide enabled"
    } else {
        c"Auto-hide disabled"
    };
    unsafe { (api.gui_show_notification)(msg.as_ptr()); }
}
```

### `gui_ui_text_edit_singleline` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws a single-line text input box (`80.0` points wide, with Android keyboard support) backed by a fixed-size byte buffer containing null-terminated UTF-8 text.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    buffer: *mut c_char,
    buffer_len: usize,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `buffer`: persistent byte array holding null-terminated UTF-8 text. Whenever the user types, Hachimi writes up to `buffer_len - 1` bytes and zeroes the rest.
- `buffer_len`: total size of `buffer` in bytes (including room for the trailing `0` byte).

**Returns:** `true` on frames when the user edits the text. Returns `false` if unchanged, or if `ui` or `buffer` is `null`, or `buffer_len == 0`.

::: warning Persistent ID and external writes
Hachimi tracks this widget's egui state by the memory address of `buffer` (`buffer as usize`). Store `buffer` in a `static` or heap `userdata` struct, not on the stack. Because egui caches the `String` in temporary memory under that ID, external writes to `buffer` from plugin code are ignored after the first frame.
:::

**Example:**

```rust
let changed = unsafe {
    (api.gui_ui_text_edit_singleline)(
        ui,
        state.name_buf.as_mut_ptr() as *mut c_char,
        state.name_buf.len(),
    )
};
if changed {
    let typed = unsafe { CStr::from_ptr(state.name_buf.as_ptr() as *const c_char) };
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), typed.as_ptr()); }
}
```

### `gui_ui_combo_menu` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Draws a dropdown list with a built-in search box (`145.0 * scale` wide, `24.0 * scale` row height, `250.0 * scale` max popup height). Ideal for letting users pick one option from a list of presets.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    id: *const c_char,
    selected_index: *mut i32,
    items: *const *const c_char,
    item_count: usize,
    search_term: *mut c_char,
    search_term_len: usize,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `id`: unique name for this dropdown (such as `c"quality_combo"`) so its popup does not conflict with other dropdowns.
- `selected_index`: pointer to your `i32` index (`0`, `1`, `2`, ...), updated when the user picks a new item. Invalid indices display `"Unknown"`.
- `items`: pointer to an array of C string labels (`*const c_char`).
- `item_count`: how many items are in `items`.
- `search_term`: persistent byte buffer storing what the user typed in the search box. Passing `null` clears the search text every frame.
- `search_term_len`: byte length of `search_term` (pass `0` if `search_term` is `null`).

**Returns:** `true` on the frame the user picks a different item. Returns `false` if unchanged, if `ui`, `selected_index`, or `items` is `null`, or if `item_count == 0`.

**Example:**

```rust
let labels = [c"Low".as_ptr(), c"Medium".as_ptr(), c"High".as_ptr()];
let changed = unsafe {
    (api.gui_ui_combo_menu)(
        ui,
        c"quality_combo".as_ptr(),
        &mut state.quality_idx,
        labels.as_ptr(),
        labels.len(),
        state.search_buf.as_mut_ptr() as *mut c_char,
        state.search_buf.len(),
    )
};
if changed {
    if let Some(&picked) = labels.get(state.quality_idx as usize) {
        unsafe { (api.gui_show_notification)(picked); }
    }
}
```

### `gui_ui_slider_u32` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a whole-number slider for positive integers (`u32`) stepping by `1`, such as a frame-rate cap.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    text: *const c_char,
    value: *mut u32,
    minimum: u32,
    maximum: u32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: label shown next to the slider.
- `value`: mutable pointer (`&mut u32`) updated when the user drags or types a number.
- `minimum`: lowest allowed value.
- `maximum`: highest allowed value (must be `>= minimum`).

**Returns:** `true` on frames where `*value` changes. Returns `false` if unchanged, if `ui` or `value` is `null`, or if `minimum > maximum`.

**Example:**

```rust
if unsafe { (api.gui_ui_slider_u32)(ui, c"Max FPS".as_ptr(), &mut state.max_fps, 30, 240) } {
    if let Ok(msg) = std::ffi::CString::new(format!("Max FPS set to {}", state.max_fps)) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
    }
}
```

### `gui_ui_slider_i32` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a whole-number slider for signed integers (`i32`, allowing negative numbers) stepping by `1`, such as screen offsets.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    text: *const c_char,
    value: *mut i32,
    minimum: i32,
    maximum: i32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: label shown next to the slider.
- `value`: mutable pointer (`&mut i32`) updated when the user drags or types a number.
- `minimum`: lowest allowed value.
- `maximum`: highest allowed value (must be `>= minimum`).

**Returns:** `true` on frames where `*value` changes. Returns `false` if unchanged, if `ui` or `value` is `null`, or if `minimum > maximum`.

**Example:**

```rust
if unsafe { (api.gui_ui_slider_i32)(ui, c"Offset X".as_ptr(), &mut state.offset_x, -100, 100) } {
    if let Ok(msg) = std::ffi::CString::new(format!("Offset X: {}", state.offset_x)) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
    }
}
```

### `gui_ui_slider_f32` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a smooth decimal slider (`f32`) for continuous settings like opacity, scale, or camera FOV.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    text: *const c_char,
    value: *mut f32,
    minimum: f32,
    maximum: f32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: label shown next to the slider.
- `value`: mutable pointer (`&mut f32`, must be a normal finite number).
- `minimum`: lowest allowed value (must be finite).
- `maximum`: highest allowed value (must be finite and `>= minimum`).

**Returns:** `true` on frames where `*value` changes. Returns `false` if unchanged, if `ui` or `value` is `null`, if any number is `NaN`/`inf`, or if `minimum > maximum`.

**Example:**

```rust
if unsafe { (api.gui_ui_slider_f32)(ui, c"FOV".as_ptr(), &mut state.fov, 20.0, 120.0) } {
    if let Ok(msg) = std::ffi::CString::new(format!("FOV updated to {:.1}", state.fov)) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
    }
}
```

### `gui_ui_drag_value_i32` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a compact number box for whole numbers (`i32`) that users can drag left/right or tap to type (with Android keyboard support). Takes up less horizontal space than a slider.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    value: *mut i32,
    minimum: i32,
    maximum: i32,
    speed: f32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `value`: mutable pointer (`&mut i32`) clamped to `minimum..=maximum`.
- `minimum`: lowest allowed value.
- `maximum`: highest allowed value (must be `>= minimum`).
- `speed`: how fast the value changes while dragging (must be `> 0.0` and finite, such as `0.25`).

**Returns:** `true` when `*value` changes. Returns `false` if unchanged, if `ui` or `value` is `null`, if `minimum > maximum`, or if `speed <= 0.0` or non-finite.

**Example:**

```rust
unsafe { (api.gui_ui_label)(ui, c"Render layer".as_ptr()); }
if unsafe { (api.gui_ui_drag_value_i32)(ui, &mut state.layer, 0, 31, 0.25) } {
    if let Ok(msg) = std::ffi::CString::new(format!("Layer set to {}", state.layer)) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
    }
}
```

### `gui_ui_drag_value_f32` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a compact number box for decimals (`f32`) that users can drag left/right or tap to type (with Android keyboard support). Ideal for fine coordinates like camera position.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    value: *mut f32,
    minimum: f32,
    maximum: f32,
    speed: f32,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `value`: mutable pointer (`&mut f32`, must be finite) clamped to `minimum..=maximum`.
- `minimum`: lowest allowed value (must be finite).
- `maximum`: highest allowed value (must be finite and `>= minimum`).
- `speed`: how fast the value changes while dragging (must be `> 0.0` and finite, such as `0.05`).

**Returns:** `true` when `*value` changes. Returns `false` if unchanged, if `ui` or `value` is `null`, if any float is non-finite, if `minimum > maximum`, or if `speed <= 0.0`.

**Example:**

```rust
unsafe { (api.gui_ui_label)(ui, c"Camera Z".as_ptr()); }
if unsafe { (api.gui_ui_drag_value_f32)(ui, &mut state.camera_z, -50.0, 50.0, 0.05) } {
    if let Ok(msg) = std::ffi::CString::new(format!("Camera Z: {:.2}", state.camera_z)) {
        unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
    }
}
```

### `gui_ui_color_edit` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a full-width two-column row with a label on the left and a clickable color picker swatch on the right. Do not put this inside [`gui_ui_horizontal`](#guiuihorizontal) because it manages its own row.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    text: *const c_char,
    rgba: *mut u8,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: label shown on the left side of the row.
- `rgba`: pointer to a 4-byte `[u8; 4]` array `[red, green, blue, alpha]` with values from `0` to `255`.

**Returns:** `true` on frames where the user changes the color. Returns `false` if unchanged or if `ui` or `rgba` is `null`.

**Example:**

```rust
if unsafe { (api.gui_ui_color_edit)(ui, c"Accent color".as_ptr(), state.rgba.as_mut_ptr()) } {
    let [r, g, b, a] = state.rgba;
    unsafe { (api.gui_ui_colored_label)(ui, r, g, b, a, c"Preview tint".as_ptr()); }
}
```

### `gui_ui_tabs` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a row of clickable tabs at the top and then calls your callback to draw the currently selected tab's content underneath. Useful for splitting a large settings window into pages like **General** and **Advanced**.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    id: *const c_char,
    selected_index: *mut i32,
    items: *const *const c_char,
    item_count: usize,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `id`: unique name for this tab bar (such as `c"my_tabs"`) so its state stays separate from other tab bars.
- `selected_index`: pointer to your `i32` active tab index (`0` for the first tab, `1` for the second, etc.).
- `items`: pointer to an array of C string tab names.
- `item_count`: how many tabs are in `items` (at least `1`).
- `callback`: your function (`Some(draw_tab_body)`) that renders the active tab's widgets.
- `userdata`: optional pointer passed to `callback` so it knows which tab is selected.

**Returns:** `true` on the frame the user switches to a different tab. Returns `false` if unchanged, if `callback` is `None`, if `ui`/`selected_index`/`items` is `null`, or if `item_count` is `0` or `> i32::MAX`.

**Callback execution:** **Immediate (once per call).** Runs synchronously before `gui_ui_tabs` returns on every frame (not only on tab changes) and is not stored across frames.

**Example:**

```rust
// Holds both `api` and the active tab index so `draw_tab_body` can read them.
struct TabCtx<'a> {
    api: &'a Api,
    tab_idx: i32,
}

extern "C" fn draw_tab_body(ui: *mut c_void, userdata: *mut c_void) {
    let ctx = unsafe { &*(userdata as *const TabCtx<'_>) };
    unsafe {
        if ctx.tab_idx == 0 {
            (ctx.api.gui_ui_label)(ui, c"General settings go here".as_ptr());
        } else {
            (ctx.api.gui_ui_label)(ui, c"Advanced settings go here".as_ptr());
        }
    }
}

let tabs = [c"General".as_ptr(), c"Advanced".as_ptr()];
let ctx = TabCtx { api, tab_idx: state.tab_idx };
let _switched = unsafe {
    (api.gui_ui_tabs)(
        ui,
        c"my_tabs".as_ptr(),
        &mut state.tab_idx,
        tabs.as_ptr(),
        tabs.len(),
        Some(draw_tab_body),
        (&ctx as *const TabCtx<'_>) as *mut c_void,
    )
};
```

## GUI: Layouts and containers

Layout functions group child widgets inside a C callback (`GuiUiCallback`). Pass your `Api` or state struct through `userdata` so the child callback can draw widgets using the inner `ui` pointer. Unless noted otherwise, every layout callback runs immediately (synchronously once per call) before returning and is not stored across frames, so local stack `userdata` is safe.

### `gui_ui_horizontal` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Places widgets drawn inside `callback` side by side on one row instead of stacking them vertically (such as footer buttons like **Apply** and **Cancel**).

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `callback`: function (`Some(draw_row)`) that draws the widgets you want on the same line.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null` or `callback` is `None`.

**Example:**

```rust
extern "C" fn draw_row(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        if (api.gui_ui_button)(ui, c"Apply".as_ptr()) {
            (api.gui_show_notification)(c"Applied".as_ptr());
        }
        if (api.gui_ui_button)(ui, c"Cancel".as_ptr()) {
            (api.gui_show_notification)(c"Cancelled".as_ptr());
        }
    }
}

unsafe {
    (api.gui_ui_horizontal)(ui, Some(draw_row), (api as *const Api) as *mut c_void);
}
```

### `gui_ui_horizontal_wrapped` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Places widgets side by side and automatically wraps onto the next line when a row runs out of width. Use this for tag buttons or chips inside narrow menus.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `callback`: function (`Some(draw_chips)`) that draws the wrapped widgets.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null` or `callback` is `None`.

**Example:**

```rust
extern "C" fn draw_chips(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_small_button)(ui, c"Camera".as_ptr());
        (api.gui_ui_small_button)(ui, c"Lighting".as_ptr());
        (api.gui_ui_small_button)(ui, c"Audio".as_ptr());
        (api.gui_ui_small_button)(ui, c"HUD".as_ptr());
    }
}

unsafe {
    (api.gui_ui_horizontal_wrapped)(ui, Some(draw_chips), (api as *const Api) as *mut c_void);
}
```

### `gui_ui_vertical` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Stacks widgets drawn inside `callback` top to bottom in one column. Useful when you want a mini vertical stack inside a [`gui_ui_horizontal`](#guiuihorizontal) row.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `callback`: function (`Some(draw_col)`) that draws the stacked widgets.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null` or `callback` is `None`.

**Example:**

```rust
extern "C" fn draw_col(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_label)(ui, c"Title".as_ptr());
        (api.gui_ui_small)(ui, c"Subtitle underneath".as_ptr());
    }
}

unsafe {
    (api.gui_ui_vertical)(ui, Some(draw_col), (api as *const Api) as *mut c_void);
}
```

### `gui_ui_grid` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Lines up widgets in neat columns (like key/value stats or label/control pairs). Inside `callback`, draw the widgets for one row and then call [`gui_ui_end_row`](#guiuiendrow).

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    id: *const c_char,
    columns: usize,
    spacing_x: f32,
    spacing_y: f32,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `id`: unique name for this grid (such as `c"stats_grid"`) so it tracks its column widths independently.
- `columns`: number of columns per row (for example `2` for label + value).
- `spacing_x`: horizontal gap between columns in logical points.
- `spacing_y`: vertical gap between rows in logical points.
- `callback`: function (`Some(draw_grid)`) that draws cells and calls [`gui_ui_end_row`](#guiuiendrow) after each row.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null` or `callback` is `None`.

**Example:**

```rust
extern "C" fn draw_grid(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_label)(ui, c"Target FPS".as_ptr());
        (api.gui_ui_label)(ui, c"60".as_ptr());
        (api.gui_ui_end_row)(ui);

        (api.gui_ui_label)(ui, c"Status".as_ptr());
        (api.gui_ui_label)(ui, c"Active".as_ptr());
        (api.gui_ui_end_row)(ui);
    }
}

unsafe {
    (api.gui_ui_grid)(
        ui,
        c"stats_grid".as_ptr(),
        2,
        8.0,
        4.0,
        Some(draw_grid),
        (api as *const Api) as *mut c_void,
    );
}
```

### `gui_ui_end_row` <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Moves to the next row inside a [`gui_ui_grid`](#guiuigrid) callback so the next widget starts back in the first column.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void) -> bool
```

**Parameters:**

- `ui`: the grid `ui` pointer inside your [`gui_ui_grid`](#guiuigrid) callback.

**Returns:** `true` when applied, or `false` if `ui` is `null`.

### `gui_ui_group` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a bordered card box around related widgets so they stand out visually as one group.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `callback`: function (`Some(draw_card)`) that draws the widgets inside the bordered box.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null` or `callback` is `None`.

**Example:**

```rust
extern "C" fn draw_card(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_heading)(ui, c"Camera".as_ptr());
        (api.gui_ui_label)(ui, c"Grouped controls appear inside a frame.".as_ptr());
    }
}

unsafe {
    (api.gui_ui_group)(ui, Some(draw_card), (api as *const Api) as *mut c_void);
}
```

### `gui_ui_scroll_area` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Creates a fixed-size scrollable box so long lists or logs do not stretch your menu or window off the screen.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    id: *const c_char,
    horizontal: bool,
    vertical: bool,
    max_width: f32,
    max_height: f32,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `id`: unique name (such as `c"log_scroll"`) so Hachimi remembers this box's scroll position separately from other scroll boxes.
- `horizontal`: `true` to allow left/right scrolling.
- `vertical`: `true` to allow up/down scrolling.
- `max_width`: maximum box width in logical points (must be greater than `0.0`).
- `max_height`: maximum box height in logical points (must be greater than `0.0`).
- `callback`: function (`Some(draw_list)`) that draws the scrollable contents.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran. Returns `false` if `ui` is `null`, `callback` is `None`, both scroll flags are `false`, or `max_width`/`max_height` is `<= 0.0` or non-finite.

**Example:**

```rust
extern "C" fn draw_list(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_label)(ui, c"Log entry 1".as_ptr());
        (api.gui_ui_label)(ui, c"Log entry 2".as_ptr());
        (api.gui_ui_label)(ui, c"Log entry 3".as_ptr());
    }
}

unsafe {
    (api.gui_ui_scroll_area)(
        ui,
        c"log_scroll".as_ptr(),
        false,
        true,
        240.0,
        160.0,
        Some(draw_list),
        (api as *const Api) as *mut c_void,
    );
}
```

### `gui_ui_collapsing_header` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Draws a clickable fold-out section (with an arrow icon) so users can hide or reveal optional settings.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    id: *const c_char,
    text: *const c_char,
    default_open: bool,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `id`: unique name (such as `c"adv_section"`) so Hachimi remembers whether this section is open or closed.
- `text`: title shown on the clickable header.
- `default_open`: `true` to start expanded on first launch, `false` to start collapsed.
- `callback`: function (`Some(draw_advanced)`) that runs only while the section is expanded.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when drawn, or `false` if `ui` is `null` or `callback` is `None`.

**Callback execution:** **Immediate (0 or 1 times per call).** Runs synchronously before returning only while the header is expanded (skipped while collapsed), and is not stored across frames.

**Example:**

```rust
extern "C" fn draw_advanced(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_small)(ui, c"Only visible while expanded.".as_ptr());
        if (api.gui_ui_button)(ui, c"Dump diagnostics".as_ptr()) {
            (api.log)(3, c"MyPlugin".as_ptr(), c"Diagnostics dumped".as_ptr());
        }
    }
}

unsafe {
    (api.gui_ui_collapsing_header)(
        ui,
        c"adv_section".as_ptr(),
        c"Advanced".as_ptr(),
        false,
        Some(draw_advanced),
        (api as *const Api) as *mut c_void,
    );
}
```

### `gui_ui_enabled` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Enables or disables all controls drawn inside `callback`. When `enabled` is `false`, buttons and sliders appear greyed out and ignore clicks (great for settings that depend on a master toggle).

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    enabled: bool,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `enabled`: `true` to allow clicking and dragging, `false` to grey out controls.
- `callback`: function (`Some(draw_controls)`) that draws the dependent widgets.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null` or `callback` is `None`.

**Example:**

```rust
extern "C" fn draw_controls(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        if (api.gui_ui_button)(ui, c"Run action".as_ptr()) {
            (api.gui_show_notification)(c"Action triggered".as_ptr());
        }
    }
}

// Button stays greyed out whenever `state.is_ready` is false.
unsafe {
    (api.gui_ui_enabled)(
        ui,
        state.is_ready,
        Some(draw_controls),
        (api as *const Api) as *mut c_void,
    );
}
```

### `gui_ui_with_layout` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Controls the layout direction (vertical or horizontal) and alignment (left, center, or right) for widgets drawn inside `callback`.

**Signature:**

```rust
unsafe extern "C" fn(
    ui: *mut c_void,
    vertical: bool,
    alignment: i32,
    callback: Option<GuiUiCallback>,
    userdata: *mut c_void,
) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `vertical`: `true` to stack widgets top to bottom, `false` to place them left to right.
- `alignment`: `0` = start (left or top), `1` = center, `2` = end (right or bottom). Any other number fails and returns `false`.
- `callback`: function (`Some(draw_centered)`) that draws widgets with that alignment.
- `userdata`: optional pointer passed into `callback`.

**Returns:** `true` when `callback` ran, or `false` if `ui` is `null`, `callback` is `None`, or `alignment` is not `0`, `1`, or `2`.

**Example:**

```rust
extern "C" fn draw_centered(ui: *mut c_void, userdata: *mut c_void) {
    let api = unsafe { &*(userdata as *const Api) };
    unsafe {
        (api.gui_ui_heading)(ui, c"Centered Title".as_ptr());
        (api.gui_ui_small)(ui, c"Aligned to the horizontal center".as_ptr());
    }
}

// vertical = true, alignment = 1 (Center)
unsafe {
    (api.gui_ui_with_layout)(
        ui,
        true,
        1,
        Some(draw_centered),
        (api as *const Api) as *mut c_void,
    );
}
```

### `gui_ui_add_space` <Badge type="tip" text="Added in Hachimi Edge v0.33.0+" />

Adds empty spacing between widgets (vertical gap in a column, horizontal gap in a row).

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, amount: f32) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `amount`: gap size in logical points (must be `>= 0.0` and finite, such as `8.0`).

**Returns:** `true` when added, or `false` if `ui` is `null` or `amount` is negative or non-finite.

## Android DEX bridge

**Android only.** Use these functions when your Android plugin needs Java-only Android APIs (such as Android `Toast`, clipboard, or opening URLs). On Windows, [`android_dex_load`](#androiddexload) returns `0` and the other DEX functions return `false`.

### `android_dex_load` <Badge type="warning" text="Android only" /> <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Loads a compiled `.dex` byte buffer directly from memory (without writing temp files) and looks up one Java class so you can call its `public static` methods.

**Signature:**

```rust
unsafe extern "C" fn(
    dex_ptr: *const u8,
    dex_len: usize,
    class_name: *const c_char,
) -> u64
```

**Parameters:**

- `dex_ptr`: pointer to the raw `.dex` bytes (usually embedded with `include_bytes!`).
- `dex_len`: byte length of the `.dex` buffer.
- `class_name`: full Java class name using dots (for example `c"dev.hachimi.DexBridge"`).

**Returns:** A non-zero `u64` handle used for later DEX calls, or `0` on failure or on Windows.

**Example:**

```rust
let dex_handle = unsafe {
    (api.android_dex_load)(
        dex_bytes.as_ptr(),
        dex_bytes.len(),
        c"dev.hachimi.DexBridge".as_ptr(),
    )
};
if dex_handle != 0 {
    unsafe {
        (api.android_dex_call_static_string)(
            dex_handle,
            c"showToast".as_ptr(),
            c"(Ljava/lang/String;)V".as_ptr(),
            c"DEX bridge ready".as_ptr(),
        );
    }
}
```

### `android_dex_unload` <Badge type="warning" text="Android only" /> <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Unloads a previously loaded DEX handle and releases its Java class references so Android can garbage-collect it.

**Signature:**

```rust
unsafe extern "C" fn(handle: u64) -> bool
```

**Parameters:**

- `handle`: the non-zero handle returned by [`android_dex_load`](#androiddexload).

**Returns:** `true` if `handle` existed and was removed, or `false` if not found or on Windows.

**Example:**

```rust
if handle != 0 {
    unsafe {
        (api.android_dex_call_static_noargs)(handle, c"shutdown".as_ptr(), c"()V".as_ptr());
        (api.android_dex_unload)(handle);
    }
}
```

### `android_dex_call_static_noargs` <Badge type="warning" text="Android only" /> <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Calls a `public static` Java method that takes zero arguments on your loaded DEX class. Any uncaught Java exception is logged to `logcat` instead of crashing the game.

**Signature:**

```rust
unsafe extern "C" fn(
    handle: u64,
    method: *const c_char,
    sig: *const c_char,
) -> bool
```

**Parameters:**

- `handle`: the handle returned by [`android_dex_load`](#androiddexload).
- `method`: exact Java method name (for example `c"shutdown"`).
- `sig`: JNI descriptor starting with `()` plus the return type code (for example `c"()V"` for `void` or `c"()Z"` for `boolean`).

**Returns:** `true` if the Java method finished without throwing an exception, or `false` on error or on Windows.

**Safety:** `method` and `sig` must be valid non-null C strings on Android.

**Example:**

```rust
let ok = unsafe {
    (api.android_dex_call_static_noargs)(handle, c"shutdown".as_ptr(), c"()V".as_ptr())
};
if !ok {
    unsafe { (api.log)(2, c"MyPlugin".as_ptr(), c"DexBridge.shutdown failed".as_ptr()); }
}
```

### `android_dex_call_static_string` <Badge type="warning" text="Android only" /> <Badge type="tip" text="Added in Hachimi Edge v0.26.0+" />

Calls a `public static` Java method that takes one `String` parameter on your loaded DEX class. To pass several fields at once, pass a JSON string and parse it with `org.json.JSONObject` in Java.

**Signature:**

```rust
unsafe extern "C" fn(
    handle: u64,
    method: *const c_char,
    sig: *const c_char,
    arg: *const c_char,
) -> bool
```

**Parameters:**

- `handle`: the handle returned by [`android_dex_load`](#androiddexload).
- `method`: exact Java method name (for example `c"showToast"`).
- `sig`: JNI descriptor starting with `(Ljava/lang/String;)` plus the return type code (for example `c"(Ljava/lang/String;)V"` for `void`).
- `arg`: UTF-8 C string converted into the Java `String` argument.

**Returns:** `true` if the Java method finished without throwing an exception, or `false` on error or on Windows.

**Safety:** `method`, `sig`, and `arg` must be valid non-null C strings on Android.

**Example:**

```rust
let ok = unsafe {
    (api.android_dex_call_static_string)(
        handle,
        c"showToast".as_ptr(),
        c"(Ljava/lang/String;)V".as_ptr(),
        c"Saved settings".as_ptr(),
    )
};
if !ok {
    unsafe { (api.log)(2, c"MyPlugin".as_ptr(), c"DexBridge.showToast failed".as_ptr()); }
}
```
