# Plugin development

**API Version:** `3` | **Game Version:** Umamusume JP only | **Targets:** Windows (`x86_64` `.dll`), Android (`aarch64` `.so`)

A Hachimi Edge plugin is a compiled shared library (`.dll` on Windows, `.so` on Android) that Hachimi loads into the game at startup. Plugins extend Hachimi without rebuilding it.

Using Hachimi's plugin API, your plugin can:

- Intercept and change game functions (**hooking**).
- Read or modify Unity classes, methods, fields, and objects at runtime (**IL2CPP**).
- Add buttons, settings panels, floating windows, and toast notifications to Hachimi's overlay (**GUI**).
- Write messages to Hachimi's log and look up Hachimi or game folder paths.
- Run Java or Kotlin code on Android (**DEX**).

::: info JP version only
This plugin development documentation is for the **Japanese (JP) version of Umamusume** only. Examples, Unity `2022.3.62f2` references, IL2CPP assemblies, and Hachimi Edge plugin API v3 builds target the JP client. Global and other regional clients are not covered here.
:::

::: warning API v2 and older
Only **Plugin API v3** (`hachimi_init_v3` and `hachimi_get_api`) is documented here. Documentation for API v2 (`hachimi_init` and `Vtable`) and older versions is no longer supported. See [Migrating from API v2 to v3](api-reference#migrating-from-api-v2-to-v3) to update existing plugins.
:::

::: danger Security
Plugins run inside the game process with the game's OS permissions, including Administrator permissions on Windows. Do not ship code that reads credentials, tampers with other players, or leaves hooks attached to freed memory.
:::

## Supported languages

Rust is recommended and used in all examples below because Hachimi itself is written in Rust. C, C++, Zig, or any other language that compiles to a shared library with a C-ABI `hachimi_init_v3` export also works. Interpreted languages (such as Python, Lua, or JavaScript) cannot be loaded directly unless you embed their runtime inside a compiled shared library.

## Prerequisites

Before writing a plugin, have these ready:

- **Rust stable toolchain** (Rust 1.77 or newer for `c"..."` literals, edition 2021):
  - Follow the official [Install Rust guide](https://www.rust-lang.org/tools/install) (covers both Windows and Linux via `rustup`).
  - On Windows, also install the MSVC C++ Build Tools listed in the [Rustup Windows MSVC prerequisites](https://rust-lang.github.io/rustup/installation/windows-msvc.html).
  - Verify with `rustc --version` and keep up to date with `rustup update stable`.
- A target toolchain installed for Windows (`x86_64`), Android (`aarch64`), or both.
- If you plan to hook game methods (such as `umamusume.dll` / `Gallop.*`), a game dump produced by Il2CppDumper (`dump.cs`). For Unity engine hooks (`UnityEngine.*`), you can also read [UnityCsReference (`2022.3.62f2`)](https://github.com/Unity-Technologies/UnityCsReference/tree/2022.3.62f2) and [libil2cpp-archive (`2022.3.62`)](https://github.com/js6pak/libil2cpp-archive/tree/2022.3.62) (see [Reading Unity `2022.3.62f2` and `libil2cpp` source](il2cpp-and-hooking#unity-2022362f2-and-libil2cpp-source-references)).

## Plugin lifecycle

### API v3 initialization

When Hachimi loads your plugin, it looks for one exported C function named `hachimi_init_v3` and calls it with two arguments:

- `get_api`: a lookup function. Pass a host function's name (such as `"log"`) to receive its pointer, or `null` if that host build does not support it.
- `version`: the host API version (`3`).

Because you ask for functions by name, your plugin only needs to declare the functions it calls. If an optional function returns `null` on an older host build, your plugin can skip that feature instead of crashing.

### Startup order

Hachimi opens your plugin file early during launch, then waits until IL2CPP and the GUI subsystem are ready before calling `hachimi_init_v3`.

| Stage | When it runs | What happens |
| :--- | :--- | :--- |
| 1. Plugin load | `DllMain` (`DLL_PROCESS_ATTACH`) on Windows, or `JNI_OnLoad` on Android | Hachimi loads config and opens each plugin with `LoadLibraryW` or `dlopen`. If no init symbol (`hachimi_init_v3`) is found, Android calls `dlclose` and Windows logs a warning and skips it. |
| 2. Runtime hookup | After `GameAssembly.dll` or `libil2cpp.so` and Criware load | Hachimi runs `il2cpp::symbols::init()`, installs its own IL2CPP hooks, runs `GameSystem::on_game_initialized()`, and starts the GUI (unless `disable_gui` is `true`). |
| 3. Plugin init | End of `Hachimi::on_hooking_finished()` | Hachimi calls `hachimi_init_v3`. IL2CPP and GUI registration are both ready here. Returning `InitResult::Error` logs `Plugin init failed` and leaves the plugin loaded. |
| 4. Runtime loop | Every frame and game event | Menu, section, and window callbacks run on the graphics thread. Hooked IL2CPP methods run on Unity's calling thread. Present callbacks run on Windows DXGI `Present`. |

::: info `hachimi_register_on_game_initialized` timing
`GameSystem::on_game_initialized()` already runs during Stage 2 before `hachimi_init_v3`. Callbacks registered with [`hachimi_register_on_game_initialized`](api-reference#hachimiregisterongameinitialized) run only if `GameSystem::InitializeGame` finishes again later (such as after a soft restart when `ui_scale != 1.0`). Install your initial IL2CPP hooks directly inside `hachimi_init_v3`.
:::

## Create your first plugin

Build a working plugin from scratch that logs a startup message, adds a **Say Hello** button to Hachimi's menu, and shows a toast notification when clicked.

### 1. Create the Rust project

Run `cargo new --lib hachimi_myplugin`, then edit `Cargo.toml` and set `crate-type = ["cdylib", "rlib"]`. `cdylib` compiles the native `.dll` (Windows) or `.so` (Android) that Hachimi loads, while `rlib` lets Cargo run Rust integration tests and doctests.

```toml
[package]
name = "hachimi_myplugin"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib", "rlib"]

[profile.release]
opt-level = 3
strip = true
lto = "fat"
codegen-units = 1
```

::: tip Why start the name with `hachimi_`?
On Android, Cargo automatically adds `lib` to the front of your crate name, so `hachimi_myplugin` builds as `libhachimi_myplugin.so`. By default (when `load_libraries` in `config.json` is empty), Hachimi automatically loads every `.so` file in the game's native folder whose name starts with `libhachimi_`. On Windows, the same crate builds as `hachimi_myplugin.dll`.
:::

### 2. Declare the C-compatible types

Open `src/lib.rs`, delete the starter `add` test function that Cargo generated, and paste Steps 2, 3, and 4 in order into that same file.

If you are new to Rust, these six patterns appear throughout the examples below:

- **`*const T` and `*mut T` (raw pointers):** memory addresses passed across C boundaries. `*const` is read-only, `*mut` is writable, and `*mut c_void` points to any C or C# object.
- **`c"text".as_ptr()`:** creates a null-terminated C string at compile time and returns its `*const c_char` address.
- **`unsafe { ... }`:** Rust requires an `unsafe` block whenever you call a C/Hachimi function pointer or read a raw pointer, because the Rust compiler cannot verify external code.
- **`Option<T>` and `let Some(x) = ... else { ... };`:** represents a value that may be present (`Some(x)`) or missing (`None`), returning early if missing instead of crashing.
- **`OnceLock<T>`:** a write-once global variable. You store your resolved `Api` struct in it once during startup, then any thread can read it safely with `.get()`.
- **`Mutex<T>` and `AtomicBool`:** thread-safe globals for values shared between Hachimi's GUI thread and Unity's game threads.

Start `src/lib.rs` with the shared types Hachimi expects. `#[repr(i32)]` forces Rust to store `InitResult` as a standard 32-bit C integer (`0` for error, `1` for success), and `extern "C"` selects the C calling convention.

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    mem, ptr,
    sync::OnceLock,
};

#[repr(i32)]
#[derive(Debug, Clone, Copy, Eq, PartialEq)]
pub enum InitResult {
    Error = 0,
    Ok = 1,
}

pub type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;
pub type GuiMenuCallback = extern "C" fn(userdata: *mut c_void);
```

### 3. Look up and store host functions

Define an `Api` struct holding only the three host functions you need, and store it in a `OnceLock`. Because `get_api` returns an untyped `*mut c_void`, `resolve_api` checks for `null` and uses `mem::transmute_copy` to convert that raw address into the matching Rust function pointer type.

```rust
struct Api {
    log: unsafe extern "C" fn(level: i32, target: *const c_char, message: *const c_char),
    gui_register_menu_item: unsafe extern "C" fn(
        label: *const c_char,
        callback: Option<GuiMenuCallback>,
        userdata: *mut c_void,
    ) -> bool,
    gui_show_notification: unsafe extern "C" fn(message: *const c_char) -> bool,
}

static API: OnceLock<Api> = OnceLock::new();

unsafe fn resolve_api<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}
```

### 4. Export `hachimi_init_v3` and add a button

Add `#[no_mangle]` so the compiler keeps the exact export name `hachimi_init_v3` in the compiled plugin. Check `version < 3`, resolve the symbols, save them in `API`, and register the button.

```rust
extern "C" fn on_ping_clicked(_userdata: *mut c_void) {
    if let Some(api) = API.get() {
        unsafe {
            (api.gui_show_notification)(c"Hello from hachimi_myplugin".as_ptr());
            (api.log)(3, c"MyPlugin".as_ptr(), c"Menu button clicked".as_ptr());
        }
    }
}

#[no_mangle]
pub extern "C" fn hachimi_init_v3(get_api: HachimiGetApiFn, version: i32) -> InitResult {
    if version < 3 {
        return InitResult::Error;
    }

    let api = unsafe {
        let Some(log) = resolve_api(get_api, c"log") else {
            return InitResult::Error;
        };
        let Some(gui_register_menu_item) = resolve_api(get_api, c"gui_register_menu_item") else {
            return InitResult::Error;
        };
        let Some(gui_show_notification) = resolve_api(get_api, c"gui_show_notification") else {
            return InitResult::Error;
        };
        Api {
            log,
            gui_register_menu_item,
            gui_show_notification,
        }
    };

    if API.set(api).is_err() {
        return InitResult::Error;
    }

    if let Some(api) = API.get() {
        unsafe {
            (api.log)(3, c"MyPlugin".as_ptr(), c"Initialized".as_ptr());
            (api.gui_register_menu_item)(
                c"Say Hello".as_ptr(),
                Some(on_ping_clicked),
                ptr::null_mut(),
            );
        }
    }

    InitResult::Ok
}
```

::: tip What `c"..."` strings do
Prefixing a string with `c` (such as `c"Say Hello"`) creates a null-terminated C string at compile time. Passing `.as_ptr()` hands Hachimi a valid pointer with zero runtime allocation.
:::

### 5. Build and install

Compile your plugin for Windows, Android, or both.

#### Windows (`x86_64`)

**Building on Windows (PowerShell):**

With the MSVC C++ Build Tools from [Prerequisites](#prerequisites) installed, add the Windows target once and build in release mode:

```powershell
rustup target add x86_64-pc-windows-msvc
cargo build --release --target x86_64-pc-windows-msvc
# Output: target\x86_64-pc-windows-msvc\release\hachimi_myplugin.dll
```

**Building on Linux (cross-compiling with `cargo-xwin`):**

On Linux, [`cargo-xwin`](https://github.com/rust-cross/cargo-xwin) downloads the Microsoft CRT and Windows SDK headers automatically and links the `.dll` using Clang and LLD.

1. Install Clang, LLD, and LLVM once:
   - **Ubuntu / Debian:** `sudo apt update && sudo apt install clang lld llvm`
   - **Arch Linux:** `sudo pacman -S clang lld llvm`
   - **Fedora:** `sudo dnf install clang lld llvm`

1. Install `cargo-xwin` and add the Windows target once:

   ```bash
   cargo install cargo-xwin
   rustup target add x86_64-pc-windows-msvc
   ```

1. Build the `.dll`, or save a reusable `build-windows.sh` script in your plugin root:

   ```bash
   #!/usr/bin/env bash
   set -e

   cargo xwin build --release --target x86_64-pc-windows-msvc
   ```

   Make the script executable once and run it. The first run downloads and caches the Windows SDK files before compiling:

   ```bash
   chmod +x build-windows.sh
   ./build-windows.sh
   # Output: target/x86_64-pc-windows-msvc/release/hachimi_myplugin.dll
   ```

#### Android (`aarch64`)

Rust compiles your code to ARM64 instructions, then calls a native linker to assemble the `.so` file. Because your PC's default linker targets desktop apps, Android builds use the **Android NDK** (`clang` and `llvm-ar`) instead.

1. Open Android Studio's SDK Manager using [Install the Android SDK with Android Studio](android-dex#install-the-android-sdk-with-android-studio). In the **SDK Tools** tab, check **NDK (Side by side)** and click **Apply**.
1. Add Rust's Android target once:

   ```bash
   rustup target add aarch64-linux-android
   ```

1. Find your NDK version folder and set `ANDROID_NDK_ROOT` permanently. Android Studio does not set `ANDROID_NDK_ROOT` for you. List the `ndk` folder first, then replace `<version>` below with the exact folder name (such as `27.2.12479018`):

   **Linux (bash):**

   ```bash
   ls ~/Android/Sdk/ndk
   echo 'export ANDROID_NDK_ROOT="$HOME/Android/Sdk/ndk/<version>"' >> ~/.bashrc
   source ~/.bashrc
   echo "$ANDROID_NDK_ROOT"
   ```

   If you use Zsh instead of Bash, append the line to `~/.zshrc` and run `source ~/.zshrc`.

   **Windows (PowerShell):**

   ```powershell
   Get-ChildItem "$env:LOCALAPPDATA\Android\Sdk\ndk"
   [Environment]::SetEnvironmentVariable(
       "ANDROID_NDK_ROOT",
       "$env:LOCALAPPDATA\Android\Sdk\ndk\<version>",
       "User"
   )
   ```

   Close and reopen PowerShell so the new variable loads, then verify with `echo $env:ANDROID_NDK_ROOT`.

1. Save a reusable build script in your plugin root so you do not have to retype the compiler variables every time you rebuild.

**Linux (`build-android.sh`):**

```bash
#!/usr/bin/env bash
set -e

if [[ -z "$ANDROID_NDK_ROOT" ]]; then
    echo "Error: ANDROID_NDK_ROOT is not set (e.g., export ANDROID_NDK_ROOT=\"$HOME/Android/Sdk/ndk/<version>\")"
    exit 1
fi

API_LEVEL="24"
TARGET="aarch64-linux-android"
TOOLCHAIN_DIR="$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64"
CLANG="$TOOLCHAIN_DIR/bin/${TARGET}${API_LEVEL}-clang"

if [[ ! -x "$CLANG" ]]; then
    echo "Error: NDK clang not found at $CLANG. Check ANDROID_NDK_ROOT."
    exit 1
fi

export CC_aarch64_linux_android="$CLANG"
export CXX_aarch64_linux_android="$TOOLCHAIN_DIR/bin/${TARGET}${API_LEVEL}-clang++"
export AR_aarch64_linux_android="$TOOLCHAIN_DIR/bin/llvm-ar"
export CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER="$CLANG"
export BINDGEN_EXTRA_CLANG_ARGS="--sysroot=$TOOLCHAIN_DIR/sysroot"
export RUSTFLAGS="-C link-arg=-static-libstdc++"

cargo build --target="$TARGET" --release
```

Make the script executable once and run it:

```bash
chmod +x build-android.sh
./build-android.sh
# Output: target/aarch64-linux-android/release/libhachimi_myplugin.so
```

**Windows (`build-android.ps1`):**

```powershell
$ErrorActionPreference = "Stop"

if (-not $env:ANDROID_NDK_ROOT) {
    Write-Error 'ANDROID_NDK_ROOT is not set. Set it in Step 3 and reopen PowerShell.'
    exit 1
}

$ApiLevel = "24"
$Target = "aarch64-linux-android"
$Toolchain = "$env:ANDROID_NDK_ROOT\toolchains\llvm\prebuilt\windows-x86_64"
$Clang = "$Toolchain\bin\${Target}${ApiLevel}-clang.cmd"

if (-not (Test-Path $Clang)) {
    Write-Error "NDK clang not found at $Clang. Check ANDROID_NDK_ROOT."
    exit 1
}

$env:CC_aarch64_linux_android = $Clang
$env:CXX_aarch64_linux_android = "$Toolchain\bin\${Target}${ApiLevel}-clang++.cmd"
$env:AR_aarch64_linux_android = "$Toolchain\bin\llvm-ar.exe"
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER = $Clang
$env:BINDGEN_EXTRA_CLANG_ARGS = "--sysroot=$Toolchain\sysroot"
$env:RUSTFLAGS = "-C link-arg=-static-libstdc++"

cargo build --target=$Target --release
```

Run the script in PowerShell (using `-ExecutionPolicy Bypass` avoids the default Windows script block):

```powershell
powershell -ExecutionPolicy Bypass -File .\build-android.ps1
# Output: target\aarch64-linux-android\release\libhachimi_myplugin.so
```

##### Build script variables

| Variable | What it configures |
| :--- | :--- |
| `ANDROID_NDK_ROOT` | Path to your installed NDK version folder |
| `CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER` | Uses the NDK's ARM64 `clang` (targeting Android API 24 / Android 7.0+) to link the final `.so` |
| `CC_aarch64_linux_android` / `CXX_aarch64_linux_android` | C and C++ compilers for crates that compile native C/C++ code |
| `AR_aarch64_linux_android` | Archiver (`llvm-ar`) used when packing native static archives |
| `BINDGEN_EXTRA_CLANG_ARGS` | Points `bindgen` to the NDK's Android system headers (`sysroot`) |
| `RUSTFLAGS` | Links the C++ standard library statically (`-static-libstdc++`) so the plugin does not depend on a separate `libc++_shared.so` |

::: tip Stripping debug symbols
Setting `strip = true` under `[profile.release]` in `Cargo.toml` strips debug symbols automatically. If you ever build without `strip = true`, shrink the `.so` manually with `"$TOOLCHAIN_DIR/bin/llvm-strip" target/aarch64-linux-android/release/libhachimi_myplugin.so`.
:::

#### Install in Hachimi

Follow [Installing plugins](installation) to add the `.dll` to `load_libraries` in `config.json` on Windows, or bundle the `.so` through UmaPatcher Edge on Android. Opening Hachimi's in-game menu displays a **Plugins** heading with your **Say Hello** button.

## Safety rules

Before building larger features, learn these seven rules. Because plugins share memory with the game, violating any of them can crash or freeze the process.

### 1. Keep formatted strings alive until the call finishes

Fixed strings written with `c"text"` live for the entire run of the game and allocate zero memory. Dynamic strings made with `CString::new(...)` are freed when dropped, so store the `CString` in a variable before calling `.as_ptr()`.

```rust
use std::ffi::{c_char, CString};

type LogFn = unsafe extern "C" fn(level: i32, target: *const c_char, message: *const c_char);

unsafe fn log_score(log: LogFn, score: i32) {
    // Fixed string: zero allocation, always valid.
    log(3, c"MyPlugin".as_ptr(), c"Updating score".as_ptr());

    // Dynamic string: keep `msg` in a variable until `log` returns.
    if let Ok(msg) = CString::new(format!("Score: {score}")) {
        log(3, c"MyPlugin".as_ptr(), msg.as_ptr());
    }
}
```

### 2. Handle errors instead of calling `.unwrap()` in callbacks

If a Rust panic escapes an `extern "C"` callback, the entire game exits immediately. Check `Option` and `Result` values with `if let`, `let ... else`, or `match` and return early instead of calling `.unwrap()`.

### 3. Check pointers for `null` before passing them on

Most `gui_ui_*` functions return `false` if a pointer is `null`. By contrast, [`log`](api-reference#log), `android_dex_call_static_*`, and most `il2cpp_*` lookups crash on a `null` pointer, so check `.is_null()` after every lookup before passing the pointer to the next call.

### 4. Store text-input buffers outside local variables

[`gui_ui_text_edit_singleline`](api-reference#guiuitexteditsingleline) identifies each input box by the memory address of `buffer` (`buffer as usize`). A local `[u8; 64]` on the stack moves every frame, so keep the buffer in a `static Mutex` or a `Box` state struct.

```rust
use std::{
    ffi::{c_char, c_void},
    sync::Mutex,
};

type TextEditFn = unsafe extern "C" fn(*mut c_void, *mut c_char, usize) -> bool;
static FILTER_BUF: Mutex<[u8; 64]> = Mutex::new([0; 64]);

unsafe fn draw_filter_input(ui: *mut c_void, text_edit: TextEditFn) -> bool {
    let mut buf = FILTER_BUF.lock().unwrap_or_else(|e| e.into_inner());
    text_edit(ui, buf.as_mut_ptr().cast::<c_char>(), buf.len())
}
```

### 5. Share data across threads with atomics or poison-safe locks

UI callbacks run on the graphics thread while hooked methods run on Unity threads. Use `AtomicBool` or `AtomicI32` for single flags or numbers, and a `Mutex` (which lets one thread access a struct at a time) for multi-field settings. If another thread ever panicked while holding a `Mutex`, Rust marks it poisoned, so call `unwrap_or_else(|e| e.into_inner())` instead of `.lock().unwrap()` to avoid crashing the game.

```rust
use std::sync::{
    atomic::{AtomicBool, Ordering},
    Mutex,
};

static ENABLED: AtomicBool = AtomicBool::new(true);
static LAST_TAG: Mutex<String> = Mutex::new(String::new());

fn set_enabled(value: bool) {
    ENABLED.store(value, Ordering::Relaxed);
}

fn is_enabled() -> bool {
    ENABLED.load(Ordering::Relaxed)
}

fn set_last_tag(tag: &str) {
    let mut guard = LAST_TAG.lock().unwrap_or_else(|e| e.into_inner());
    guard.clear();
    guard.push_str(tag);
}
```

### 6. Register lifecycle callbacks once during `hachimi_init_v3`

Hachimi holds an internal lock while calling [`hachimi_register_present_callback`](api-reference#hachimiregisterpresentcallback) and [`hachimi_register_on_game_initialized`](api-reference#hachimiregisterongameinitialized) callbacks. Calling the registration function again from inside its own callback freezes the game (deadlock). Register once during startup (guarded by `#[cfg(target_os = "windows")]` for present callbacks) and toggle behavior at runtime with an `AtomicBool`.

### 7. Avoid heap allocations inside per-frame callbacks and hooks

Menu sections, window callbacks, present callbacks, and hot IL2CPP hooks run dozens of times per second. Creating `String`, `Vec`, `Box`, or `CString::new` every frame adds allocator contention and frame stutter. Prefer `c"..."` literals, `Atomic*` flags, and cached trampoline pointers.

## Troubleshooting

**Plugin `.so` is ignored on Android**

1. If `load_libraries` in `config.json` is empty, rename the file to match `libhachimi_*.so` (for example `libhachimi_myplugin.so`).
1. Export `hachimi_init_v3` with `#[no_mangle] pub extern "C"`. If no init symbol is found, Hachimi logs `Library loaded but missing hachimi_init` and calls `dlclose`.

**`get_api(c"gui_ui_slider_f32".as_ptr())` returns `null`**
Either the host build predates that symbol, or the symbol name has a typo. Wrap optional symbols in `Option` (see [Migrating from API v2 to v3](api-reference#before-and-after)) instead of failing `hachimi_init_v3`.

**Second [`interceptor_hook`](api-reference#interceptorhook) call does not hook the second game method**
Hachimi identifies hooks by your function's address (`hook_addr`), so reusing one skips the second method. Write a separate `extern "C"` hook function for each target (see [Hooking an IL2CPP method](il2cpp-and-hooking#example-hooking-a-method-and-an-icall)).

**[`gui_ui_text_edit_singleline`](api-reference#guiuitexteditsingleline) loses focus or ignores external buffer edits**
Store the buffer in a `static` or heap `userdata` struct so `buffer as usize` stays fixed. See [Store text-input buffers outside local variables](#4-store-text-input-buffers-outside-local-variables). Avoid editing `buffer` externally after frame 1.

**[`gui_ui_combo_menu`](api-reference#guiuicombomenu) search box clears after every keypress**
Pass a persistent writable UTF-8 byte buffer as `search_term` with `search_term_len > 0` instead of `null` (see [`gui_ui_combo_menu`](api-reference#guiuicombomenu)).

**[`hachimi_register_on_game_initialized`](api-reference#hachimiregisterongameinitialized) callback never runs**
`GameSystem::on_game_initialized()` already ran before `hachimi_init_v3`. Install your initial IL2CPP hooks directly inside `hachimi_init_v3` (see [Startup order](#startup-order)).

**Random crashes after formatting strings for [`log`](api-reference#log) or [`gui_show_notification`](api-reference#guishownotification)**
Do not pass `CString::new(...).unwrap().as_ptr()` as a temporary expression. Bind the `CString` to a local variable first (see [Keep formatted strings alive until the call finishes](#1-keep-formatted-strings-alive-until-the-call-finishes)).

**[`hachimi_register_present_callback`](api-reference#hachimiregisterpresentcallback) returns `false` on Android**
Present callbacks hook Windows DirectX 11 `IDXGISwapChain::Present` and are compiled out on Android. Guard Windows code with `#[cfg(target_os = "windows")]` (see [Register lifecycle callbacks once](#6-register-lifecycle-callbacks-once-during-hachimiinitv3)).

## Next steps

Continue with the hands-on guides and reference pages below:

- [Config and GUI](config-and-gui): persist plugin settings using host paths and build standalone windows with cleanup on close.
- [IL2CPP and hooking](il2cpp-and-hooking): read C# fields and strings, hook IL2CPP methods and Unity icalls, and write `#[repr(C)]` structs.
- [Android DEX bridge](android-dex): compile and invoke Java or Kotlin bytecode in memory on Android.
- [API reference](api-reference): Hachimi Edge version compatibility, migrating from API v2 to v3, callback lifetimes, and the full `get_api` symbol reference.

Each guide is written as a self-contained Rust module with an `init_*` function. Save it as a file such as `src/config.rs`, declare `mod config;` in `src/lib.rs`, mark its `init_*` function `pub`, and call it from `hachimi_init_v3`:

```text
// src/lib.rs
mod config;

#[no_mangle]
pub extern "C" fn hachimi_init_v3(get_api: HachimiGetApiFn, version: i32) -> InitResult {
    if version < 3 {
        return InitResult::Error;
    }
    unsafe { config::init_plugin_config(get_api); }
    InitResult::Ok
}
```
