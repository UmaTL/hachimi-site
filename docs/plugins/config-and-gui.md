# Config and GUI

Store plugin settings safely with Hachimi's host path functions and build floating settings windows that clean up heap state on close. Each section below is a self-contained Rust module that you can call from `hachimi_init_v3` (see [Next steps](development#next-steps)).

## Persisting plugin config with host paths

Hardcoding paths like `C:\...` or `/sdcard/...` breaks across different PC install folders and Android devices. Ask Hachimi for the active directories instead.

### Host paths

| Function | Windows location | Android location | Use it for |
| :--- | :--- | :--- | :--- |
| [`hachimi_get_base_dir`](api-reference#hachimigetbasedir) | `<game folder>\hachimi` (where `config.json` and translation repos live) | `/sdcard/Android/media/<package>/hachimi` (or internal `files` when the APK sets `hachimi_internal_files`) | Saving your plugin's config file, cache, or logs |
| [`hachimi_get_data_path`](api-reference#hachimigetdatapath) | `<game folder>\<exe>_Data\Persistent` when `master/master.mdb` is there, otherwise Unity's `Application.persistentDataPath` | `/data/data/<package>/files` | Reading game files such as `master/master.mdb` |

Both functions return a host-owned C string (`*const c_char`) that stays valid until the game exits. Do not free or modify the returned pointer.

### Loading and saving config

1. Check the returned C string pointer for `null`, decode it with `CStr::from_ptr`, and build subpaths with `PathBuf::join`. Rust picks `\` on Windows and `/` on Android automatically.
1. Save settings under a filename tied to your plugin, such as `<base_dir>/myplugin.cfg`, so it never collides with Hachimi's `config.json`.
1. Read the config file during `hachimi_init_v3` if it exists. On first launch, fall back to `PluginConfig::default()` and write that file to disk so users can edit it by hand.
1. Parse each line independently, skip blank lines and `#` comments, ignore unknown keys, and clamp numbers to valid ranges instead of calling `.unwrap()`.
1. Keep the loaded config in a `Mutex` and the resolved path in a `OnceLock`. Inside your UI callback, write to disk only when a widget returns `true` for a change.

### Config file format

The example below writes a plain text file at `<base_dir>/myplugin.cfg` without requiring any extra crates:

```ini
# MyPlugin settings
enabled=true
opacity=0.850
```

### Example: plain-text config

This module resolves the host path and GUI symbols, then loads or creates `myplugin.cfg` during startup. It also checks for `master/master.mdb` and saves updates when the user changes a menu setting.

```rust
use std::{
    ffi::{c_char, c_void, CStr, CString},
    fs,
    path::{Path, PathBuf},
    ptr,
    sync::{Mutex, OnceLock},
};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
type GuiMenuSectionCallback = extern "C" fn(ui: *mut c_void, userdata: *mut c_void);

struct PathApi {
    get_base_dir: unsafe extern "C" fn() -> *const c_char,
    get_data_path: unsafe extern "C" fn() -> *const c_char,
    register_menu_section: unsafe extern "C" fn(
        callback: Option<GuiMenuSectionCallback>,
        userdata: *mut c_void,
    ) -> bool,
    ui_heading: unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool,
    ui_checkbox: unsafe extern "C" fn(ui: *mut c_void, text: *const c_char, value: *mut bool) -> bool,
    ui_slider_f32: unsafe extern "C" fn(
        ui: *mut c_void,
        text: *const c_char,
        value: *mut f32,
        minimum: f32,
        maximum: f32,
    ) -> bool,
    log: unsafe extern "C" fn(level: i32, target: *const c_char, message: *const c_char),
}

static API: OnceLock<PathApi> = OnceLock::new();
static CONFIG: OnceLock<Mutex<PluginConfig>> = OnceLock::new();
static CONFIG_PATH: OnceLock<PathBuf> = OnceLock::new();

#[derive(Debug, Clone)]
struct PluginConfig {
    enabled: bool,
    opacity: f32,
}

impl Default for PluginConfig {
    fn default() -> Self {
        Self {
            enabled: true,
            opacity: 0.85,
        }
    }
}

unsafe fn lookup<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(std::mem::transmute_copy(&ptr))
}

unsafe fn resolve_path_api(get_api: HachimiGetApiFn) -> Option<PathApi> {
    Some(PathApi {
        get_base_dir: lookup(get_api, c"hachimi_get_base_dir")?,
        get_data_path: lookup(get_api, c"hachimi_get_data_path")?,
        register_menu_section: lookup(get_api, c"gui_register_menu_section")?,
        ui_heading: lookup(get_api, c"gui_ui_heading")?,
        ui_checkbox: lookup(get_api, c"gui_ui_checkbox")?,
        ui_slider_f32: lookup(get_api, c"gui_ui_slider_f32")?,
        log: lookup(get_api, c"log")?,
    })
}

unsafe fn host_dir(get_dir: unsafe extern "C" fn() -> *const c_char) -> Option<PathBuf> {
    let ptr = get_dir();
    if ptr.is_null() {
        return None;
    }
    let dir = CStr::from_ptr(ptr).to_str().ok()?;
    Some(PathBuf::from(dir))
}

unsafe fn plugin_config_path(api: &PathApi) -> Option<PathBuf> {
    Some(host_dir(api.get_base_dir)?.join("myplugin.cfg"))
}

unsafe fn game_master_mdb_path(api: &PathApi) -> Option<PathBuf> {
    Some(host_dir(api.get_data_path)?.join("master").join("master.mdb"))
}

fn log_info(api: &PathApi, msg: &str) {
    if let Ok(cmsg) = CString::new(msg) {
        unsafe {
            (api.log)(3, c"myplugin".as_ptr(), cmsg.as_ptr());
        }
    }
}

fn load_config(path: &Path) -> PluginConfig {
    let Ok(contents) = fs::read_to_string(path) else {
        return PluginConfig::default();
    };

    let mut cfg = PluginConfig::default();
    for raw_line in contents.lines() {
        let line = raw_line.trim();
        if line.is_empty() || line.starts_with('#') {
            continue;
        }
        if let Some((key, val)) = line.split_once('=') {
            match key.trim() {
                "enabled" => {
                    if let Ok(parsed) = val.trim().parse::<bool>() {
                        cfg.enabled = parsed;
                    }
                }
                "opacity" => {
                    if let Ok(parsed) = val.trim().parse::<f32>() {
                        if parsed.is_finite() {
                            cfg.opacity = parsed.clamp(0.0, 1.0);
                        }
                    }
                }
                _ => {}
            }
        }
    }
    cfg
}

fn save_config(path: &Path, cfg: &PluginConfig) -> bool {
    if let Some(parent) = path.parent() {
        if fs::create_dir_all(parent).is_err() {
            return false;
        }
    }
    let text = format!(
        "# MyPlugin settings\nenabled={}\nopacity={:.3}\n",
        cfg.enabled, cfg.opacity
    );
    fs::write(path, text).is_ok()
}

extern "C" fn render_config_section(ui: *mut c_void, _userdata: *mut c_void) {
    let (Some(api), Some(cfg_lock)) = (API.get(), CONFIG.get()) else {
        return;
    };

    unsafe {
        (api.ui_heading)(ui, c"MyPlugin Settings".as_ptr());
    }

    let snapshot_to_save = {
        let mut cfg = cfg_lock.lock().unwrap_or_else(|e| e.into_inner());
        let mut changed = unsafe {
            (api.ui_checkbox)(ui, c"Enable plugin".as_ptr(), &mut cfg.enabled)
        };
        changed |= unsafe {
            (api.ui_slider_f32)(ui, c"Opacity".as_ptr(), &mut cfg.opacity, 0.0, 1.0)
        };
        if changed {
            Some(cfg.clone())
        } else {
            None
        }
    };

    // Release the lock before writing to disk, and write only when a value changed.
    if let (Some(snapshot), Some(path)) = (snapshot_to_save, CONFIG_PATH.get()) {
        if !save_config(path, &snapshot) {
            log_info(api, "Failed to save myplugin.cfg");
        }
    }
}

// Call this inside your exported `hachimi_init_v3` function.
unsafe fn init_plugin_config(get_api: HachimiGetApiFn) -> bool {
    let Some(api) = resolve_path_api(get_api) else {
        return false;
    };

    let cfg = match plugin_config_path(&api) {
        Some(cfg_path) => {
            let loaded = load_config(&cfg_path);
            if !cfg_path.exists() {
                save_config(&cfg_path, &loaded);
            }
            log_info(&api, &format!("Using config at {}", cfg_path.display()));
            let _ = CONFIG_PATH.set(cfg_path);
            loaded
        }
        None => PluginConfig::default(),
    };

    if let Some(mdb_path) = game_master_mdb_path(&api) {
        if mdb_path.exists() {
            log_info(&api, &format!("Found game database at {}", mdb_path.display()));
        }
    }

    let _ = CONFIG.set(Mutex::new(cfg));
    let _ = API.set(api);

    if let Some(api) = API.get() {
        (api.register_menu_section)(Some(render_config_section), ptr::null_mut());
    }
    true
}
```

### Example: JSON config with `serde_json`

When your plugin stores arrays, nested structs, or string lists, JSON is easier to maintain than manual `key=value` parsing. Add `serde` and `serde_json` to `Cargo.toml`:

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

With `serde`, your config file at `<base_dir>/myplugin.json` looks like this:

```json
{
  "enabled": true,
  "opacity": 0.85,
  "tint": [255, 192, 64, 255],
  "hidden_banners": [
    "promo_banner",
    "news_popup"
  ]
}
```

Put `#[serde(default)]` on the struct so older config files keep working whenever you add a new field in a later update. Missing keys fill in from `Default::default()` instead of failing to parse the whole file.

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    fs,
    path::{Path, PathBuf},
    sync::{Mutex, OnceLock},
};

use serde::{Deserialize, Serialize};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
type GetBaseDirFn = unsafe extern "C" fn() -> *const c_char;

static JSON_CONFIG: OnceLock<Mutex<JsonPluginConfig>> = OnceLock::new();
static JSON_CONFIG_PATH: OnceLock<PathBuf> = OnceLock::new();

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(default)]
struct JsonPluginConfig {
    enabled: bool,
    opacity: f32,
    tint: [u8; 4],
    hidden_banners: Vec<String>,
}

impl Default for JsonPluginConfig {
    fn default() -> Self {
        Self {
            enabled: true,
            opacity: 0.85,
            tint: [255, 192, 64, 255],
            hidden_banners: Vec::new(),
        }
    }
}

impl JsonPluginConfig {
    fn sanitize(&mut self) {
        if !self.opacity.is_finite() {
            self.opacity = Self::default().opacity;
        } else {
            self.opacity = self.opacity.clamp(0.0, 1.0);
        }
    }
}

unsafe fn resolve_json_config_path(get_api: HachimiGetApiFn) -> Option<PathBuf> {
    let fn_ptr = get_api(c"hachimi_get_base_dir".as_ptr());
    if fn_ptr.is_null() {
        return None;
    }
    let get_base_dir: GetBaseDirFn = std::mem::transmute_copy(&fn_ptr);
    let dir_ptr = get_base_dir();
    if dir_ptr.is_null() {
        return None;
    }
    let dir = CStr::from_ptr(dir_ptr).to_str().ok()?;
    Some(PathBuf::from(dir).join("myplugin.json"))
}

fn load_json_config(path: &Path) -> JsonPluginConfig {
    let Ok(contents) = fs::read_to_string(path) else {
        return JsonPluginConfig::default();
    };
    let mut cfg: JsonPluginConfig = serde_json::from_str(&contents).unwrap_or_default();
    cfg.sanitize();
    cfg
}

fn save_json_config(path: &Path, cfg: &JsonPluginConfig) -> bool {
    if let Some(parent) = path.parent() {
        if fs::create_dir_all(parent).is_err() {
            return false;
        }
    }
    let Ok(pretty) = serde_json::to_string_pretty(cfg) else {
        return false;
    };
    fs::write(path, pretty).is_ok()
}

// Call this inside `hachimi_init_v3`, then reuse `JSON_CONFIG` and `JSON_CONFIG_PATH` in your UI.
unsafe fn init_json_config(get_api: HachimiGetApiFn) {
    let cfg = match resolve_json_config_path(get_api) {
        Some(path) => {
            let loaded = load_json_config(&path);
            if !path.exists() {
                save_json_config(&path, &loaded);
            }
            let _ = JSON_CONFIG_PATH.set(path);
            loaded
        }
        None => JsonPluginConfig::default(),
    };
    let _ = JSON_CONFIG.set(Mutex::new(cfg));
}
```

### File I/O caveats

- **Never write to disk on every GUI frame.** Menu callbacks run 60 or more times per second. Only save when a widget returns `true` for a change or when the user clicks a **Save** button.
- **Do not write inside [`hachimi_get_data_path`](api-reference#hachimigetdatapath).** That directory belongs to the game. Read game files from [`hachimi_get_data_path`](api-reference#hachimigetdatapath), and store all plugin-owned files inside [`hachimi_get_base_dir`](api-reference#hachimigetbasedir).
- **Do not hardcode `/` or `\` path separators.** Combine path parts with `PathBuf::join` so the same code works on Windows and Android.
- **Do not call `.unwrap()` on file I/O or parsing.** Missing files, storage permission errors, or typos in a hand-edited config will crash the game if unwrapped. Fall back to safe defaults instead.

## Building a standalone window with cleanup on close

Hachimi provides two ways to draw plugin UI:

- **Menu sections** ([`gui_register_menu_section`](api-reference#guiregistermenusection)): render inside Hachimi's main side menu. Best for one to three quick controls.
- **Standalone windows** ([`gui_show_window`](api-reference#guishowwindow)): render in a separate floating window with a scrollable body and a pinned footer. Best for settings panels and tools.

### Window callbacks

A standalone window uses three C callbacks. Because C callbacks cannot capture Rust variables like closures do, Hachimi passes the same `userdata: *mut c_void` pointer to all three:

| Callback | Registered with | When it runs | What to do with `userdata` |
| :--- | :--- | :--- | :--- |
| `contents_callback` | [`gui_show_window`](api-reference#guishowwindow) | Every frame while open (inside a scrollable body) | Cast to `&mut SettingsDraft` to draw and edit fields |
| `bottom_callback` | [`gui_show_window`](api-reference#guishowwindow) | Every frame while open (pinned footer below scroll area) | Cast to `&mut SettingsDraft` for action buttons like **Apply** and **Close** |
| `on_close` | [`gui_window_on_close`](api-reference#guiwindowonclose) | Once when the window closes (`[X]`, [`gui_close_window`](api-reference#guiclosewindow), or replacement) | Free the allocation once with `drop(Box::from_raw(...))` |

### Managing window state (`userdata`)

Normally Rust frees a `Box` as soon as the function that created it returns. Calling `Box::into_raw` tells Rust to leave the struct alive on the heap and return its address as a raw pointer (`*mut c_void`). Later, `Box::from_raw` hands that address back to Rust so it is freed once when the window closes:

```rust
use std::ffi::c_void;

struct Draft {
    opacity: f32,
}

// 1. Allocate on the heap and pass this raw pointer to `gui_show_window`.
fn create_userdata() -> *mut c_void {
    Box::into_raw(Box::new(Draft { opacity: 0.85 })).cast::<c_void>()
}

// 2. Borrow it inside `render_contents` or `render_bottom` (do NOT free it here).
unsafe fn edit_userdata(userdata: *mut c_void) {
    if !userdata.is_null() {
        let draft = &mut *(userdata as *mut Draft);
        draft.opacity = 0.5;
    }
}

// 3. Free it ONCE inside `on_window_closed`.
unsafe fn free_userdata(userdata: *mut c_void) {
    if !userdata.is_null() {
        drop(Box::from_raw(userdata as *mut Draft));
    }
}
```

From startup to close, the window runs in this order:

1. During `hachimi_init_v3`, your plugin stores default settings in a global `LIVE_SETTINGS` mutex and adds a **My Plugin Settings** button to Hachimi's menu.
1. When the user clicks **My Plugin Settings**, `open_settings_window` copies `LIVE_SETTINGS` into a heap-allocated `SettingsDraft` (`Box::into_raw`), attaches `on_window_closed`, and opens the window.
1. Every frame while the window is open, Hachimi calls `render_contents` (the scrollable body) and `render_bottom` (the pinned footer) with the same `userdata` pointer.
1. Inside `render_bottom`, [`gui_ui_horizontal`](api-reference#guiuihorizontal) takes a separate C callback (`render_footer_buttons`) and forwards `userdata` to place **Apply**, **Reset**, and **Close** side-by-side in one row.
1. Clicking **Apply** copies the draft into `LIVE_SETTINGS`, where hooks or other plugin code can read it with `current_overlay_settings()`.
1. Clicking **Close** or `[X]` closes the window. Hachimi calls `on_window_closed` once, which runs `Box::from_raw` to free the draft and discard any unapplied edits.

### Example: settings window

This module resolves all window and widget symbols from `HachimiGetApiFn` and adds a **My Plugin Settings** menu button. Clicking it opens a draft editor with **Apply**, **Reset**, and **Close** footer buttons and frees the draft on close.

::: info Requires Hachimi Edge `v0.34.0+` for `gui_window_on_close`
[`gui_window_on_close`](api-reference#guiwindowonclose) was added in Hachimi Edge `v0.34.0`, and [`gui_ui_slider_f32`](api-reference#guiuisliderf32) was added in `v0.33.0`. To support older API v3 builds (`v0.26.0` to `v0.33.1`), resolve newer symbols as `Option` as shown in [Plugin API compatibility](api-reference#plugin-api-compatibility). Keep draft state in a `static Mutex` instead of `Box::into_raw` when [`gui_window_on_close`](api-reference#guiwindowonclose) is unavailable.
:::

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    mem, ptr,
    sync::{
        atomic::{AtomicI32, Ordering},
        Mutex, OnceLock,
    },
};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
type GuiMenuCallback = extern "C" fn(userdata: *mut c_void);
type GuiUiCallback = extern "C" fn(ui: *mut c_void, userdata: *mut c_void);
type GuiWindowCallback = extern "C" fn(ui: *mut c_void, userdata: *mut c_void);
type GuiWindowCloseCallback = extern "C" fn(userdata: *mut c_void);

struct WindowApi {
    gui_register_menu_item: unsafe extern "C" fn(
        *const c_char,
        Option<GuiMenuCallback>,
        *mut c_void,
    ) -> bool,
    gui_new_window_id: unsafe extern "C" fn() -> i32,
    gui_show_window: unsafe extern "C" fn(
        i32,
        *const c_char,
        Option<GuiWindowCallback>,
        Option<GuiWindowCallback>,
        *mut c_void,
    ) -> bool,
    gui_window_on_close:
        unsafe extern "C" fn(i32, Option<GuiWindowCloseCallback>) -> bool,
    gui_close_window: unsafe extern "C" fn(i32),
    gui_show_notification: unsafe extern "C" fn(*const c_char) -> bool,
    gui_ui_heading: unsafe extern "C" fn(*mut c_void, *const c_char) -> bool,
    gui_ui_small: unsafe extern "C" fn(*mut c_void, *const c_char) -> bool,
    gui_ui_checkbox: unsafe extern "C" fn(*mut c_void, *const c_char, *mut bool) -> bool,
    gui_ui_slider_f32:
        unsafe extern "C" fn(*mut c_void, *const c_char, *mut f32, f32, f32) -> bool,
    gui_ui_color_edit: unsafe extern "C" fn(*mut c_void, *const c_char, *mut u8) -> bool,
    gui_ui_separator: unsafe extern "C" fn(*mut c_void) -> bool,
    gui_ui_horizontal:
        unsafe extern "C" fn(*mut c_void, Option<GuiUiCallback>, *mut c_void) -> bool,
    gui_ui_button: unsafe extern "C" fn(*mut c_void, *const c_char) -> bool,
}

#[derive(Debug, Clone, Copy)]
struct OverlaySettings {
    enabled: bool,
    opacity: f32,
    tint: [u8; 4],
}

impl Default for OverlaySettings {
    fn default() -> Self {
        Self {
            enabled: true,
            opacity: 0.85,
            tint: [255, 192, 64, 255],
        }
    }
}

struct SettingsDraft {
    window_id: i32,
    settings: OverlaySettings,
    dirty: bool,
}

static WIN_API: OnceLock<WindowApi> = OnceLock::new();
// Live settings read by the rest of the plugin, updated only when the user clicks Apply.
static LIVE_SETTINGS: OnceLock<Mutex<OverlaySettings>> = OnceLock::new();
// Reuse one window ID so clicking the menu button replaces the open window instead of duplicating it.
static SETTINGS_WIN_ID: AtomicI32 = AtomicI32::new(-1);

unsafe fn lookup<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}

unsafe fn resolve_window_api(get_api: HachimiGetApiFn) -> Option<WindowApi> {
    Some(WindowApi {
        gui_register_menu_item: lookup(get_api, c"gui_register_menu_item")?,
        gui_new_window_id: lookup(get_api, c"gui_new_window_id")?,
        gui_show_window: lookup(get_api, c"gui_show_window")?,
        gui_window_on_close: lookup(get_api, c"gui_window_on_close")?,
        gui_close_window: lookup(get_api, c"gui_close_window")?,
        gui_show_notification: lookup(get_api, c"gui_show_notification")?,
        gui_ui_heading: lookup(get_api, c"gui_ui_heading")?,
        gui_ui_small: lookup(get_api, c"gui_ui_small")?,
        gui_ui_checkbox: lookup(get_api, c"gui_ui_checkbox")?,
        gui_ui_slider_f32: lookup(get_api, c"gui_ui_slider_f32")?,
        gui_ui_color_edit: lookup(get_api, c"gui_ui_color_edit")?,
        gui_ui_separator: lookup(get_api, c"gui_ui_separator")?,
        gui_ui_horizontal: lookup(get_api, c"gui_ui_horizontal")?,
        gui_ui_button: lookup(get_api, c"gui_ui_button")?,
    })
}

extern "C" fn render_contents(ui: *mut c_void, userdata: *mut c_void) {
    let Some(api) = WIN_API.get() else {
        return;
    };
    if userdata.is_null() {
        return;
    }
    unsafe {
        let draft = &mut *(userdata as *mut SettingsDraft);
        (api.gui_ui_heading)(ui, c"Overlay Settings".as_ptr());

        let mut changed = (api.gui_ui_checkbox)(
            ui,
            c"Enable overlay".as_ptr(),
            &mut draft.settings.enabled,
        );
        changed |= (api.gui_ui_slider_f32)(
            ui,
            c"Opacity".as_ptr(),
            &mut draft.settings.opacity,
            0.0,
            1.0,
        );
        changed |= (api.gui_ui_color_edit)(
            ui,
            c"Tint".as_ptr(),
            draft.settings.tint.as_mut_ptr(),
        );
        if changed {
            draft.dirty = true;
        }
    }
}

extern "C" fn render_footer_buttons(ui: *mut c_void, userdata: *mut c_void) {
    let Some(api) = WIN_API.get() else {
        return;
    };
    if userdata.is_null() {
        return;
    }
    unsafe {
        let draft = &mut *(userdata as *mut SettingsDraft);

        if (api.gui_ui_button)(ui, c"Apply".as_ptr()) {
            if let Some(live) = LIVE_SETTINGS.get() {
                *live.lock().unwrap_or_else(|e| e.into_inner()) = draft.settings;
            }
            draft.dirty = false;
            (api.gui_show_notification)(c"Overlay settings applied".as_ptr());
        }

        if (api.gui_ui_button)(ui, c"Reset".as_ptr()) {
            draft.settings = OverlaySettings::default();
            draft.dirty = true;
        }

        if (api.gui_ui_button)(ui, c"Close".as_ptr()) {
            // Do NOT free `draft` here. Hachimi calls `on_window_closed` when closing.
            (api.gui_close_window)(draft.window_id);
        }
    }
}

extern "C" fn render_bottom(ui: *mut c_void, userdata: *mut c_void) {
    let Some(api) = WIN_API.get() else {
        return;
    };
    if userdata.is_null() {
        return;
    }
    unsafe {
        let draft = &*(userdata as *const SettingsDraft);
        (api.gui_ui_separator)(ui);

        let status = if draft.dirty {
            c"Unsaved changes"
        } else {
            c"Up to date"
        };
        (api.gui_ui_small)(ui, status.as_ptr());
        (api.gui_ui_horizontal)(ui, Some(render_footer_buttons), userdata);
    }
}

extern "C" fn on_window_closed(userdata: *mut c_void) {
    if !userdata.is_null() {
        unsafe {
            // Free the heap draft once when the window closes or is replaced.
            drop(Box::from_raw(userdata as *mut SettingsDraft));
        }
    }
}

extern "C" fn on_open_settings_clicked(_userdata: *mut c_void) {
    let Some(api) = WIN_API.get() else {
        return;
    };
    unsafe {
        open_settings_window(api);
    }
}

unsafe fn open_settings_window(api: &WindowApi) {
    let mut id = SETTINGS_WIN_ID.load(Ordering::Acquire);
    if id < 0 {
        id = (api.gui_new_window_id)();
        SETTINGS_WIN_ID.store(id, Ordering::Release);
    }

    let current = LIVE_SETTINGS
        .get()
        .map(|lock| *lock.lock().unwrap_or_else(|e| e.into_inner()))
        .unwrap_or_default();

    let draft = Box::new(SettingsDraft {
        window_id: id,
        settings: current,
        dirty: false,
    });
    let raw_draft = Box::into_raw(draft).cast::<c_void>();

    // Register on_close before show_window so cleanup is active from the first frame.
    (api.gui_window_on_close)(id, Some(on_window_closed));
    if !(api.gui_show_window)(
        id,
        c"My Plugin Settings".as_ptr(),
        Some(render_contents),
        Some(render_bottom),
        raw_draft,
    ) {
        // Free immediately if Hachimi rejected the window request.
        drop(Box::from_raw(raw_draft as *mut SettingsDraft));
    }
}

// Call this from hooks or other plugin code to read the latest applied settings.
fn current_overlay_settings() -> OverlaySettings {
    LIVE_SETTINGS
        .get()
        .map(|lock| *lock.lock().unwrap_or_else(|e| e.into_inner()))
        .unwrap_or_default()
}

// Call `init_settings_ui(get_api)` inside your exported `hachimi_init_v3` function.
unsafe fn init_settings_ui(get_api: HachimiGetApiFn) -> bool {
    let Some(api) = resolve_window_api(get_api) else {
        return false;
    };
    let _ = LIVE_SETTINGS.set(Mutex::new(OverlaySettings::default()));
    if WIN_API.set(api).is_err() {
        return false;
    }
    let Some(api) = WIN_API.get() else {
        return false;
    };
    (api.gui_register_menu_item)(
        c"My Plugin Settings".as_ptr(),
        Some(on_open_settings_clicked),
        ptr::null_mut(),
    )
}
```

### Window caveats

- **Freeing `userdata` inside `render_bottom`:** Calling `Box::from_raw` when **Close** is clicked causes a double-free crash when Hachimi later runs `on_window_closed`. Call `gui_close_window(id)` in the button handler and free `userdata` only in `on_window_closed`:

  ```rust
  use std::ffi::{c_char, c_void};

  type ButtonFn = unsafe extern "C" fn(*mut c_void, *const c_char) -> bool;
  type CloseWindowFn = unsafe extern "C" fn(i32);

  unsafe fn handle_close_button(
      ui: *mut c_void,
      button: ButtonFn,
      close_window: CloseWindowFn,
      window_id: i32,
  ) {
      if button(ui, c"Close".as_ptr()) {
          // Right: request close and let `on_window_closed` free `userdata` once.
          close_window(window_id);
          // Avoid: drop(Box::from_raw(userdata as *mut SettingsDraft));
      }
  }
  ```

- **Skipping [`gui_window_on_close`](api-reference#guiwindowonclose) or calling it after [`gui_show_window`](api-reference#guishowwindow):** Without a close callback, every `Box::into_raw` leaks memory when the user closes the window. Attach [`gui_window_on_close`](api-reference#guiwindowonclose) before [`gui_show_window`](api-reference#guishowwindow), and free immediately if [`gui_show_window`](api-reference#guishowwindow) returns `false`:

  ```rust
  use std::ffi::{c_char, c_void};

  type WinCb = extern "C" fn(*mut c_void, *mut c_void);
  type CloseCb = extern "C" fn(*mut c_void);
  type OnCloseFn = unsafe extern "C" fn(i32, Option<CloseCb>) -> bool;
  type ShowWindowFn =
      unsafe extern "C" fn(i32, *const c_char, Option<WinCb>, Option<WinCb>, *mut c_void) -> bool;

  struct Draft {
      enabled: bool,
  }

  extern "C" fn draw_body(_ui: *mut c_void, _userdata: *mut c_void) {}
  extern "C" fn free_draft(userdata: *mut c_void) {
      if !userdata.is_null() {
          unsafe { drop(Box::from_raw(userdata as *mut Draft)) };
      }
  }

  unsafe fn show_with_cleanup(id: i32, on_close: OnCloseFn, show_window: ShowWindowFn) {
      let raw = Box::into_raw(Box::new(Draft { enabled: true })).cast::<c_void>();
      // Right: attach on_close BEFORE gui_show_window.
      on_close(id, Some(free_draft));
      if !show_window(id, c"Settings".as_ptr(), Some(draw_body), None, raw) {
          drop(Box::from_raw(raw as *mut Draft));
      }
  }
  ```

- **Allocating a new ID on every click:** Calling `gui_new_window_id()` every time the button is pressed opens stacked duplicate windows. Cache one ID in an `AtomicI32` so clicking again replaces the open window.
