# Plugin development

**API Version:** `3` · **Game Version:** Umamusume JP only · **Targets:** Windows (`x86_64` `.dll`), Android (`aarch64` `.so`)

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
Only **Plugin API v3** (`hachimi_init_v3` and `hachimi_get_api`) is documented here. Documentation for API v2 (`hachimi_init` and `Vtable`) and older versions is no longer supported. See [Migrating from API v2 to v3](#migrating-from-api-v2-to-v3) to update existing plugins.
:::

::: danger Security
Plugins run inside the game process with the game's OS permissions, including Administrator permissions on Windows. Do not ship code that reads credentials, tampers with other players, or leaves hooks attached to freed memory.
:::

## Supported languages

Any programming language that can compile to a shared library (`.dll` on Windows or `.so` on Android) and export a C-compatible `hachimi_init_v3` function works:

- **Rust** (recommended, used for all examples below because Hachimi itself is written in Rust)
- **C** and **C++**
- **Zig**
- **Go** (using cgo with `-buildmode=c-shared`)
- **C# / .NET** (using NativeAOT with `[UnmanagedCallersOnly]`)
- **D** (using `extern(C)`)
- **Nim** (using `{.exportc, dynlib.}`)
- **Odin** (using `@(export)` with the `"c"` calling convention)
- **V** (compiling with `-shared` and `@[export: 'hachimi_init_v3']`)
- **Free Pascal / Delphi** (`library` target with `cdecl` and `export`)
- **Swift** (using `@_cdecl("hachimi_init_v3")`)
- **Kotlin/Native** (building a shared library with `@CName`)
- **Assembly** (if you write the C calling convention by hand)
- **Any other language** with C FFI shared-library exports

Interpreted languages (such as Python, Lua, or JavaScript) cannot be loaded directly as plugins unless you embed their runtime inside a compiled shared library.

## Prerequisites

Before writing a plugin, have these ready:

- **Rust stable toolchain** (Rust 1.77 or newer for `c"..."` literals, edition 2021):
  - Follow the official [Install Rust guide](https://www.rust-lang.org/tools/install) (covers both Windows and Linux via `rustup`).
  - On Windows, also install the MSVC C++ Build Tools listed in the [Rustup Windows MSVC prerequisites](https://rust-lang.github.io/rustup/installation/windows-msvc.html).
  - Verify with `rustc --version` and keep up to date with `rustup update stable`.
- A target toolchain installed for Windows (`x86_64`), Android (`aarch64`), or both.
- If you plan to hook game methods (such as `umamusume.dll` / `Gallop.*`), a game dump produced by Il2CppDumper (`dump.cs`). For Unity engine hooks (`UnityEngine.*`), you can also read [UnityCsReference (`2022.3.62f2`)](https://github.com/Unity-Technologies/UnityCsReference/tree/2022.3.62f2) and [libil2cpp-archive (`2022.3.62`)](https://github.com/js6pak/libil2cpp-archive/tree/2022.3.62) (see [Reading Unity `2022.3.62f2` and `libil2cpp` source](#reading-unity-2022362f2-and-libil2cpp-source-for-unity-hooks)).

---

## How plugins start up

### The API v3 handshake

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
`GameSystem::on_game_initialized()` already runs during Stage 2 before `hachimi_init_v3`. Callbacks registered with [`hachimi_register_on_game_initialized`](#hachimiregisterongameinitialized) run only if `GameSystem::InitializeGame` finishes again later (such as after a soft restart when `ui_scale != 1.0`). Install your initial IL2CPP hooks directly inside `hachimi_init_v3`.
:::

---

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

1. **Install Clang, LLD, and LLVM (once):**
   - **Ubuntu / Debian:** `sudo apt update && sudo apt install clang lld llvm`
   - **Arch Linux:** `sudo pacman -S clang lld llvm`
   - **Fedora:** `sudo dnf install clang lld llvm`

1. **Install `cargo-xwin` and add the Windows target (once):**

   ```bash
   cargo install cargo-xwin
   rustup target add x86_64-pc-windows-msvc
   ```

1. **Build the `.dll` (or save a reusable `build-windows.sh` script in your plugin root):**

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

1. **Install the NDK (once).** Open Android Studio's SDK Manager using [Install the Android SDK with Android Studio](#install-the-android-sdk-with-android-studio). In the **SDK Tools** tab, check **NDK (Side by side)** and click **Apply**.
1. **Add Rust's Android target (once):**

   ```bash
   rustup target add aarch64-linux-android
   ```

1. **Find your NDK version folder and set `ANDROID_NDK_ROOT` permanently.** Android Studio does not set `ANDROID_NDK_ROOT` for you. List the `ndk` folder first, then replace `<version>` below with the exact folder name (such as `27.2.12479018`):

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

1. **Save a reusable build script** in your plugin root so you do not have to retype the compiler variables every time you rebuild.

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

##### What each build variable does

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

---

## Safety rules and common mistakes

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

If a Rust panic escapes an `extern "C"` callback, the entire game exits immediately. Check `Option` and `Result` values with `if let` or `match` instead of `.unwrap()`.

```rust
use std::{
    ffi::{c_char, c_void},
    sync::OnceLock,
};

type NotifyFn = unsafe extern "C" fn(message: *const c_char) -> bool;
static NOTIFY: OnceLock<NotifyFn> = OnceLock::new();

extern "C" fn on_button_click(_userdata: *mut c_void) {
    // Return early if the function pointer is missing instead of panicking.
    let Some(show_notification) = NOTIFY.get() else {
        return;
    };
    unsafe {
        show_notification(c"Button clicked".as_ptr());
    }
}
```

### 3. Check pointers for `null` before passing them on

Most `gui_ui_*` functions return `false` if a pointer is `null`. By contrast, `log`, `android_dex_call_static_*`, and most `il2cpp_*` lookups crash on a `null` pointer, so check `.is_null()` after every lookup.

```rust
use std::ffi::{c_char, c_void};

type GetImageFn = unsafe extern "C" fn(*const c_char) -> *const c_void;
type GetClassFn = unsafe extern "C" fn(*const c_void, *const c_char, *const c_char) -> *mut c_void;
type GetMethodAddrFn = unsafe extern "C" fn(*mut c_void, *const c_char, i32) -> *mut c_void;

unsafe fn find_read_pixels(
    get_image: GetImageFn,
    get_class: GetClassFn,
    get_method_addr: GetMethodAddrFn,
) -> Option<*mut c_void> {
    let image = get_image(c"UnityEngine.CoreModule.dll".as_ptr());
    if image.is_null() {
        return None;
    }

    let klass = get_class(image, c"UnityEngine".as_ptr(), c"Texture2D".as_ptr());
    if klass.is_null() {
        return None;
    }

    let addr = get_method_addr(klass, c"ReadPixels".as_ptr(), 3);
    if addr.is_null() {
        None
    } else {
        Some(addr)
    }
}
```

### 4. Store text-input buffers outside local variables

[`gui_ui_text_edit_singleline`](#guiuitexteditsingleline) identifies each input box by the memory address of `buffer` (`buffer as usize`). A local `[u8; 64]` on the stack moves every frame, so keep the buffer in a `static Mutex` or a `Box` state struct.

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

Hachimi holds an internal lock while calling `hachimi_register_present_callback` and `hachimi_register_on_game_initialized` callbacks. Calling the registration function again from inside its own callback freezes the game (deadlock). Register once during startup and toggle work with an `AtomicBool`.

```rust
use std::{
    ffi::c_void,
    sync::atomic::{AtomicBool, AtomicU64, Ordering},
};
#[cfg(target_os = "windows")]
use std::ptr;

type PresentCallback = unsafe extern "C" fn(*mut c_void, *mut c_void);
type RegisterPresentFn = unsafe extern "C" fn(Option<PresentCallback>, *mut c_void) -> bool;

static DRAW_OVERLAY: AtomicBool = AtomicBool::new(false);
static FRAME_COUNT: AtomicU64 = AtomicU64::new(0);

unsafe extern "C" fn on_present(_swapchain: *mut c_void, _userdata: *mut c_void) {
    if DRAW_OVERLAY.load(Ordering::Relaxed) {
        FRAME_COUNT.fetch_add(1, Ordering::Relaxed);
    }
}

#[cfg(target_os = "windows")]
unsafe fn init_present_hook(register_present: RegisterPresentFn) {
    register_present(Some(on_present), ptr::null_mut());
}
```

### 7. Avoid heap allocations inside per-frame callbacks and hooks

Menu sections, window callbacks, present callbacks, and hot IL2CPP hooks run dozens of times per second. Creating `String`, `Vec`, `Box`, or `CString::new` every frame adds allocator contention and frame stutter. Prefer `c"..."` literals, `Atomic*` flags, and cached trampoline pointers.

```rust
use std::{
    ffi::{c_char, c_void},
    sync::atomic::{AtomicBool, Ordering},
};

type LabelFn = unsafe extern "C" fn(*mut c_void, *const c_char) -> bool;
static HOOK_ACTIVE: AtomicBool = AtomicBool::new(true);

unsafe fn draw_status_zero_alloc(ui: *mut c_void, label: LabelFn) {
    // Picks between two static C strings with zero heap allocation per frame.
    let text = if HOOK_ACTIVE.load(Ordering::Relaxed) {
        c"Status: active"
    } else {
        c"Status: paused"
    };
    label(ui, text.as_ptr());
}
```

---

## Guides

These guides are ordered from beginner-friendly tasks to more advanced ones:

1. [Persisting plugin config with host paths](#persisting-plugin-config-with-host-paths)
1. [Building a standalone window with cleanup on close](#building-a-standalone-window-with-cleanup-on-close)
1. [Reading IL2CPP strings, fields, and singletons](#reading-il2cpp-strings-fields-and-singletons)
1. [Hooking an IL2CPP method](#hooking-an-il2cpp-method)
1. [Running Java/Kotlin DEX code on Android](#running-javakotlin-dex-code-on-android)

Each guide is written as a self-contained Rust module with an `init_*` function. To use a guide in your plugin, save it as a file such as `src/config.rs` and declare `mod config;` in `src/lib.rs`. Then mark its `init_*` function `pub` and call it from `hachimi_init_v3`:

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

### Persisting plugin config with host paths

Hardcoding paths like `C:\...` or `/sdcard/...` breaks across different PC install folders and Android devices. Ask Hachimi for the active directories instead.

#### Choosing the right path function

| Function | Windows location | Android location | Use it for |
| :--- | :--- | :--- | :--- |
| [`hachimi_get_base_dir`](#hachimigetbasedir) | `<game folder>\hachimi` (where `config.json` and translation repos live) | `/sdcard/Android/media/<package>/hachimi` (or internal `files` when the APK sets `hachimi_internal_files`) | Saving your plugin's config file, cache, or logs |
| [`hachimi_get_data_path`](#hachimigetdatapath) | `<game folder>\<exe>_Data\Persistent` when `master/master.mdb` is there, otherwise Unity's `Application.persistentDataPath` | `/data/data/<package>/files` | Reading game files such as `master/master.mdb` |

Both functions return a host-owned C string (`*const c_char`) that stays valid until the game exits. Do not free or modify the returned pointer.

#### How the config flow works

1. **Convert the C string to a `PathBuf`.** Check the returned pointer for `null`, decode it with `CStr::from_ptr`, and build subpaths with `.join(...)`. Rust picks `\` on Windows and `/` on Android automatically.
1. **Pick a unique filename.** Save settings under a name tied to your plugin, such as `<base_dir>/myplugin.cfg`, so it never collides with Hachimi's `config.json`.
1. **Load on startup with safe defaults.** During `hachimi_init_v3`, read the config file if it exists. On first launch, fall back to `PluginConfig::default()` and write that file to disk so users can also edit it by hand.
1. **Tolerate hand-edited files.** Parse each line independently, skip blank lines and `#` comments, ignore unknown keys, and clamp numbers to valid ranges instead of calling `.unwrap()`.
1. **Store live state globally and save only when changed.** Keep the loaded config in a `Mutex` and the resolved path in a `OnceLock`. Inside your UI callback, write to disk only when a widget returns `true` for a change.

#### Sample config file on disk

The example below writes a plain text file at `<base_dir>/myplugin.cfg` without requiring any extra crates:

```ini
# MyPlugin settings
enabled=true
opacity=0.850
```

#### Complete config persistence example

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

#### Alternative: storing structured config as JSON with `serde_json`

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

#### Things to avoid when reading and writing files

- **Never write to disk on every GUI frame.** Menu callbacks run 60 or more times per second. Only save when a widget returns `true` for a change or when the user clicks a **Save** button:

  ```rust
  use std::ffi::{c_char, c_void};

  type CheckboxFn = unsafe extern "C" fn(*mut c_void, *const c_char, *mut bool) -> bool;

  unsafe fn draw_toggle_and_save(
      ui: *mut c_void,
      checkbox: CheckboxFn,
      enabled: &mut bool,
      save: impl FnOnce(bool),
  ) {
      // Right: write to disk only on frames where the user changed the value.
      if checkbox(ui, c"Enable plugin".as_ptr(), enabled) {
          save(*enabled);
      }
      // Avoid: calling `save(*enabled)` outside the `if` block on every frame.
  }
  ```

- **Do not write inside `hachimi_get_data_path`.** That directory belongs to the game. Read game files from `hachimi_get_data_path`, and store all plugin-owned files inside `hachimi_get_base_dir`:

  ```rust
  use std::path::Path;

  fn build_paths(base_dir: &Path, data_path: &Path) -> (std::path::PathBuf, std::path::PathBuf) {
      let plugin_cfg = base_dir.join("myplugin.cfg"); // Right: write plugin config here.
      let master_mdb = data_path.join("master").join("master.mdb"); // Right: read-only game file.
      (plugin_cfg, master_mdb)
  }
  ```

- **Do not hardcode `/` or `\` path separators.** Combine path parts with `PathBuf::join` so the same code works on Windows and Android:

  ```rust
  use std::path::{Path, PathBuf};

  fn plugin_subdir_config(base_dir: &Path) -> PathBuf {
      // Right: produces `<base_dir>\myplugin\config.json` on Windows and `/myplugin/config.json` on Android.
      base_dir.join("myplugin").join("config.json")
      // Avoid: PathBuf::from(format!("{}\\myplugin\\config.json", base_dir.display()))
  }
  ```

- **Do not call `.unwrap()` on file I/O or parsing.** Missing files, storage permission errors, or typos in a hand-edited config will crash the game if unwrapped:

  ```rust
  use std::{fs, path::Path};

  fn read_opacity_or_default(path: &Path) -> f32 {
      // Right: fall back to a safe default if the file is missing or malformed.
      let Ok(raw) = fs::read_to_string(path) else {
          return 0.85;
      };
      raw.trim().parse::<f32>().ok().filter(|v| v.is_finite()).unwrap_or(0.85)
      // Avoid: fs::read_to_string(path).unwrap().parse::<f32>().unwrap()
  }
  ```

### Building a standalone window with cleanup on close

Hachimi supports two UI surfaces for plugins:

- **Menu sections** (`gui_register_menu_section`): render inside Hachimi's main side menu. Best for one to three quick controls.
- **Standalone windows** (`gui_show_window`): render in a separate floating window with a scrollable body and a pinned footer. Best for settings panels and tools.

#### Window layout and callback lifecycle

A standalone window uses three C callbacks. Because C callbacks cannot capture Rust variables like closures do, Hachimi passes the same `userdata: *mut c_void` pointer to all three:

| Callback | Registered with | When it runs | What to do with `userdata` |
| :--- | :--- | :--- | :--- |
| `contents_callback` | [`gui_show_window`](#guishowwindow) | Every frame while open (inside a scrollable body) | Cast to `&mut SettingsDraft` to draw and edit fields |
| `bottom_callback` | [`gui_show_window`](#guishowwindow) | Every frame while open (pinned footer below scroll area) | Cast to `&mut SettingsDraft` for action buttons like **Apply** and **Close** |
| `on_close` | [`gui_window_on_close`](#guiwindowonclose) | Once when the window closes (`[X]`, `gui_close_window`, or replacement) | Free the allocation once with `drop(Box::from_raw(...))` |

#### Draft state vs live plugin settings (`userdata`)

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

// 3. Reclaim and free it ONCE inside `on_window_closed`.
unsafe fn free_userdata(userdata: *mut c_void) {
    if !userdata.is_null() {
        drop(Box::from_raw(userdata as *mut Draft));
    }
}
```

Here is the full runtime sequence from startup to close:

1. During `hachimi_init_v3`, your plugin stores default settings in a global `LIVE_SETTINGS` mutex and adds a **My Plugin Settings** button to Hachimi's menu.
1. When the user clicks **My Plugin Settings**, `open_settings_window` copies `LIVE_SETTINGS` into a heap-allocated `SettingsDraft` (`Box::into_raw`), attaches `on_window_closed`, and opens the window.
1. Every frame while the window is open, Hachimi calls `render_contents` (the scrollable body) and `render_bottom` (the pinned footer) with the same `userdata` pointer.
1. Inside `render_bottom`, `gui_ui_horizontal` takes a separate C callback (`render_footer_buttons`) and forwards `userdata` to place **Apply**, **Reset**, and **Close** side-by-side in one row.
1. Clicking **Apply** copies the draft into `LIVE_SETTINGS`, where hooks or other plugin code can read it with `current_overlay_settings()`.
1. Clicking **Close** or `[X]` closes the window. Hachimi calls `on_window_closed` once, which runs `Box::from_raw` to free the draft and discard any unapplied edits.

Each step above maps directly to `init_settings_ui`, `open_settings_window`, `render_contents`, `render_bottom`, `render_footer_buttons`, and `on_window_closed` in the example below.

#### Complete wired settings window example

This module resolves all window and widget symbols from `HachimiGetApiFn` and adds a **My Plugin Settings** menu button. Clicking it opens a draft editor with **Apply**, **Reset**, and **Close** footer buttons and frees the draft on close.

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
            // Reclaim and drop the heap draft once when the window closes or is replaced.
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

#### Common standalone window mistakes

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

- **Skipping `gui_window_on_close` or calling it after `gui_show_window`:** Without a close callback, every `Box::into_raw` leaks memory when the user closes the window. Attach `gui_window_on_close` before `gui_show_window`, and free immediately if `gui_show_window` returns `false`:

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

- **Allocating a new ID on every click:** Calling `gui_new_window_id()` every time the button is pressed opens stacked duplicate windows. Cache one ID in an `AtomicI32` so clicking again replaces the open window:

  ```rust
  use std::sync::atomic::{AtomicI32, Ordering};

  static WIN_ID: AtomicI32 = AtomicI32::new(-1);

  unsafe fn get_or_alloc_window_id(new_window_id: unsafe extern "C" fn() -> i32) -> i32 {
      let mut id = WIN_ID.load(Ordering::Acquire);
      if id < 0 {
          // Right: allocate once, then reuse the same ID on later clicks.
          id = new_window_id();
          WIN_ID.store(id, Ordering::Release);
      }
      id
  }
  ```

### Reading IL2CPP strings, fields, and singletons

Unity compiles the game's C# scripts into native machine code through **IL2CPP**, while keeping runtime metadata for assemblies, classes, fields, and methods. To read or modify a C# field from Rust, walk down four levels:

1. **Assembly image** (`il2cpp_get_assembly_image`): the compiled C# module, such as `"umamusume.dll"` or `"UnityEngine.CoreModule.dll"`.
1. **Class** (`il2cpp_get_class`): the namespace and class name inside that assembly. Pass `c""` if the class has no namespace in `dump.cs`.
1. **Instance** (`il2cpp_get_singleton_like_instance` or a `this` pointer from a hook): the live C# object in memory. A **singleton** is a manager class with one active instance exposed through a `static` `get_Instance()` method.
1. **Field** (`il2cpp_get_field_from_name`): a descriptor for one C# field, passed to the field getter or setter functions.

#### Instance fields vs static fields in `dump.cs`

Open an Il2CppDumper `dump.cs` to read exact names and check whether each field is `static`:

```csharp
// Assembly: umamusume.dll
namespace Gallop {
    public class ExampleManager : Singleton<ExampleManager> {
        private int _counter;          // instance field (belongs to one object)
        private string _playerTag;     // instance string field (stored as a pointer)
        private static bool _debugFlag; // static field (shared by the whole class)
        public static ExampleManager get_Instance();
    }
}
```

Choose the field functions based on whether the field has the `static` keyword:

| Field kind in `dump.cs` | Functions to call | Object pointer needed? | Local Rust variable type |
| :--- | :--- | :---: | :--- |
| Instance primitive (`private int _counter`) | [`il2cpp_get_field_value`](#il2cppgetfieldvalue) / [`il2cpp_set_field_value`](#il2cppsetfieldvalue) | Yes (`instance`) | Matching Rust type (`i32`, `f32`, `bool`) |
| Instance string or object (`private string _playerTag`) | [`il2cpp_get_field_value`](#il2cppgetfieldvalue) / [`il2cpp_set_field_value`](#il2cppsetfieldvalue) | Yes (`instance`) | Pointer (`*mut c_void`) |
| Static field (`private static bool _debugFlag`) | [`il2cpp_get_static_field_value`](#il2cppgetstaticfieldvalue) / [`il2cpp_set_static_field_value`](#il2cppsetstaticfieldvalue) | No | Matching Rust type (`bool`, `i32`, `*mut c_void`) |

Because `il2cpp_get_field_value` works for any field type, it takes an untyped output pointer (`*mut c_void`) to a local Rust variable and copies raw bytes into it. Your local variable's type must match the C# field's exact type (for example `i32` for C# `int`, or `*mut c_void` for C# `string`).

#### Why IL2CPP strings need conversion

C# `System.String` stores UTF-16 code units (`u16`), while Rust `String` stores UTF-8 bytes (`u8`). To read a C# `string` field, first copy its `*mut c_void` pointer with `il2cpp_get_field_value`, then read the UTF-16 characters with [`il2cpp_string_chars`](#il2cppstringchars) and [`il2cpp_string_length`](#il2cppstringlength). To write a C# string back, allocate one from UTF-8 with [`il2cpp_string_new`](#il2cppstringnew) and pass the returned pointer to `il2cpp_set_field_value`.

#### Why Unity APIs need `il2cpp_schedule_on_thread`

Hachimi menu buttons and window callbacks run on the graphics render thread, not Unity's main thread. Calling Unity scene, object, or singleton APIs from the render thread can fail or crash. Call [`il2cpp_schedule_on_thread`](#il2cppscheduleonthread) with [`il2cpp_get_main_thread`](#il2cppgetmainthread) to queue a callback onto Unity's main thread safely.

#### Complete IL2CPP inspection example

This module resolves `Il2CppApi` during startup, then reads and updates instance `int`, instance `string`, and `static bool` fields. It also schedules the work onto Unity's main thread when triggered from the GUI.

```rust
use std::{
    ffi::{c_char, c_void, CStr, CString},
    mem, ptr, slice,
    sync::OnceLock,
};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;

struct Il2CppApi {
    get_assembly_image: unsafe extern "C" fn(*const c_char) -> *const c_void,
    get_class:
        unsafe extern "C" fn(*const c_void, *const c_char, *const c_char) -> *mut c_void,
    get_singleton: unsafe extern "C" fn(*mut c_void) -> *mut c_void,
    get_field_from_name: unsafe extern "C" fn(*mut c_void, *const c_char) -> *mut c_void,
    get_field_value: unsafe extern "C" fn(*mut c_void, *mut c_void, *mut c_void),
    set_field_value: unsafe extern "C" fn(*mut c_void, *mut c_void, *const c_void),
    get_static_field_value: unsafe extern "C" fn(*mut c_void, *mut c_void),
    set_static_field_value: unsafe extern "C" fn(*mut c_void, *const c_void),
    string_new: unsafe extern "C" fn(*const c_char) -> *mut c_void,
    string_chars: unsafe extern "C" fn(*mut c_void) -> *mut u16,
    string_length: unsafe extern "C" fn(*mut c_void) -> i32,
    get_main_thread: unsafe extern "C" fn() -> *mut c_void,
    schedule_on_thread: unsafe extern "C" fn(*mut c_void, unsafe extern "C" fn()),
    log: unsafe extern "C" fn(i32, *const c_char, *const c_char),
}

static IL2CPP_API: OnceLock<Il2CppApi> = OnceLock::new();

unsafe fn lookup<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}

unsafe fn resolve_il2cpp_api(get_api: HachimiGetApiFn) -> Option<Il2CppApi> {
    Some(Il2CppApi {
        get_assembly_image: lookup(get_api, c"il2cpp_get_assembly_image")?,
        get_class: lookup(get_api, c"il2cpp_get_class")?,
        get_singleton: lookup(get_api, c"il2cpp_get_singleton_like_instance")?,
        get_field_from_name: lookup(get_api, c"il2cpp_get_field_from_name")?,
        get_field_value: lookup(get_api, c"il2cpp_get_field_value")?,
        set_field_value: lookup(get_api, c"il2cpp_set_field_value")?,
        get_static_field_value: lookup(get_api, c"il2cpp_get_static_field_value")?,
        set_static_field_value: lookup(get_api, c"il2cpp_set_static_field_value")?,
        string_new: lookup(get_api, c"il2cpp_string_new")?,
        string_chars: lookup(get_api, c"il2cpp_string_chars")?,
        string_length: lookup(get_api, c"il2cpp_string_length")?,
        get_main_thread: lookup(get_api, c"il2cpp_get_main_thread")?,
        schedule_on_thread: lookup(get_api, c"il2cpp_schedule_on_thread")?,
        log: lookup(get_api, c"log")?,
    })
}

unsafe fn read_il2cpp_string(api: &Il2CppApi, s: *mut c_void) -> Option<String> {
    if s.is_null() {
        return None;
    }
    let len = (api.string_length)(s);
    if len <= 0 {
        return Some(String::new());
    }
    let chars = (api.string_chars)(s);
    if chars.is_null() {
        return None;
    }
    let utf16 = slice::from_raw_parts(chars, len as usize);
    Some(String::from_utf16_lossy(utf16))
}

unsafe fn inspect_and_update_manager(api: &Il2CppApi) -> Option<i32> {
    // 1. Walk assembly -> class -> live singleton instance.
    let image = (api.get_assembly_image)(c"umamusume.dll".as_ptr());
    if image.is_null() {
        return None;
    }
    let klass = (api.get_class)(image, c"Gallop".as_ptr(), c"ExampleManager".as_ptr());
    if klass.is_null() {
        return None;
    }
    let instance = (api.get_singleton)(klass);
    if instance.is_null() {
        // Singleton may not exist yet until the game loads that screen.
        return None;
    }

    // 2. Read and increment an instance `int` field.
    let counter_field = (api.get_field_from_name)(klass, c"_counter".as_ptr());
    if counter_field.is_null() {
        return None;
    }
    let mut current: i32 = 0;
    (api.get_field_value)(instance, counter_field, (&mut current as *mut i32).cast());

    let next = current + 1;
    (api.set_field_value)(instance, counter_field, (&next as *const i32).cast());

    // 3. Read an instance `string` field, then write a new managed string back.
    let tag_field = (api.get_field_from_name)(klass, c"_playerTag".as_ptr());
    if !tag_field.is_null() {
        let mut tag_ptr: *mut c_void = ptr::null_mut();
        (api.get_field_value)(instance, tag_field, (&mut tag_ptr as *mut *mut c_void).cast());
        if let Some(old_tag) = read_il2cpp_string(api, tag_ptr) {
            if let Ok(msg) = CString::new(format!("Previous tag: {old_tag}")) {
                (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr());
            }
        }

        if let Ok(new_tag) = CString::new(format!("count={next}")) {
            let managed = (api.string_new)(new_tag.as_ptr());
            if !managed.is_null() {
                // For reference fields (string/class), pass the object pointer directly, not `&managed`.
                (api.set_field_value)(instance, tag_field, managed.cast_const());
            }
        }
    }

    // 4. Read and toggle a `static bool` field (no `instance` pointer needed).
    let flag_field = (api.get_field_from_name)(klass, c"_debugFlag".as_ptr());
    if !flag_field.is_null() {
        let mut flag = false;
        (api.get_static_field_value)(flag_field, (&mut flag as *mut bool).cast());
        let toggled = !flag;
        (api.set_static_field_value)(flag_field, (&toggled as *const bool).cast());
    }

    Some(next)
}

unsafe extern "C" fn on_unity_main_thread() {
    if let Some(api) = IL2CPP_API.get() {
        let _updated = inspect_and_update_manager(api);
    }
}

// Call inside `hachimi_init_v3` to store `Il2CppApi`.
unsafe fn init_il2cpp_inspector(get_api: HachimiGetApiFn) -> bool {
    let Some(api) = resolve_il2cpp_api(get_api) else {
        return false;
    };
    IL2CPP_API.set(api).is_ok()
}

// Call from a GUI button click (render thread) to run the inspection on Unity's main thread.
unsafe fn request_manager_update() {
    let Some(api) = IL2CPP_API.get() else {
        return;
    };
    let main_thread = (api.get_main_thread)();
    if !main_thread.is_null() {
        (api.schedule_on_thread)(main_thread, on_unity_main_thread);
    }
}
```

#### Common IL2CPP inspection mistakes

- **Mismatched local variable size:** Passing `&mut u8` when the C# field is `int` (4 bytes) overwrites nearby stack memory. Match the Rust type to the C# field type from the [C# to Rust type mapping table](#complete-c-to-rust-type-mapping-table):

  ```rust
  use std::ffi::c_void;

  type GetFieldValueFn = unsafe extern "C" fn(*mut c_void, *mut c_void, *mut c_void);

  unsafe fn read_int_field(get_value: GetFieldValueFn, obj: *mut c_void, field: *mut c_void) -> i32 {
      // Right: C# `int` is 4 bytes -> use `i32` (not `u8` or `i16`).
      let mut value: i32 = 0;
      get_value(obj, field, (&mut value as *mut i32).cast());
      value
  }
  ```

- **Passing `&managed` instead of `managed` for `string` or `class` fields:** For value types (`int`, `bool`, `struct`), pass a pointer to your local variable (`&next`) to `il2cpp_set_field_value` or `il2cpp_set_static_field_value`. For reference types (`string`, `class`, arrays), pass the managed object pointer directly:

  ```rust
  use std::ffi::c_void;

  type SetFieldValueFn = unsafe extern "C" fn(*mut c_void, *mut c_void, *const c_void);

  unsafe fn write_value_and_string_fields(
      set_value: SetFieldValueFn,
      obj: *mut c_void,
      counter_field: *mut c_void,
      tag_field: *mut c_void,
      managed_string: *mut c_void,
  ) {
      let next: i32 = 5;
      // Right for value types (`int`, `bool`, `struct`): pass `&next`.
      set_value(obj, counter_field, (&next as *const i32).cast());

      // Right for reference types (`string`, `class`): pass the object pointer directly.
      set_value(obj, tag_field, managed_string.cast_const());
      // Avoid: set_value(obj, tag_field, (&managed_string as *const *mut c_void).cast());
  }
  ```

- **Mixing static and instance field helpers:** Use `il2cpp_get_static_field_value` for `static` fields and `il2cpp_get_field_value` for instance fields:

  ```rust
  use std::ffi::c_void;

  type GetInstanceFn = unsafe extern "C" fn(*mut c_void, *mut c_void, *mut c_void);
  type GetStaticFn = unsafe extern "C" fn(*mut c_void, *mut c_void);

  unsafe fn read_both_fields(
      get_instance: GetInstanceFn,
      get_static: GetStaticFn,
      obj: *mut c_void,
      counter_field: *mut c_void, // `private int _counter;`
      flag_field: *mut c_void,    // `private static bool _debugFlag;`
  ) -> (i32, bool) {
      let mut counter: i32 = 0;
      get_instance(obj, counter_field, (&mut counter as *mut i32).cast());

      let mut flag = false;
      get_static(flag_field, (&mut flag as *mut bool).cast());
      (counter, flag)
  }
  ```

- **Assuming a singleton is always non-null:** Many game singletons are created lazily when entering a scene. Always check `instance.is_null()` before reading fields:

  ```rust
  use std::ffi::c_void;

  type GetSingletonFn = unsafe extern "C" fn(*mut c_void) -> *mut c_void;

  unsafe fn try_get_singleton(get_singleton: GetSingletonFn, klass: *mut c_void) -> Option<*mut c_void> {
      let instance = get_singleton(klass);
      if instance.is_null() {
          return None; // Singleton has not been created yet.
      }
      Some(instance)
  }
  ```

- **Wrong namespace string:** If `dump.cs` shows no `namespace { ... }` around the class, pass `c""` (empty C string) as `namespace`, not `null`:

  ```rust
  use std::ffi::{c_char, c_void};

  type GetClassFn = unsafe extern "C" fn(*const c_void, *const c_char, *const c_char) -> *mut c_void;

  unsafe fn find_global_class(get_class: GetClassFn, image: *const c_void) -> *mut c_void {
      // Right: pass `c""` for classes in the global namespace.
      get_class(image, c"".as_ptr(), c"GlobalConfig".as_ptr())
      // Avoid: get_class(image, std::ptr::null(), c"GlobalConfig".as_ptr())
  }
  ```

### Hooking an IL2CPP method

Hooking redirects a game function so your Rust function runs whenever the game calls it.

#### How hooking and trampolines work step by step

1. During `hachimi_init_v3`, your plugin passes the game method's address (`target`) and your Rust function (`your_hook`) to [`interceptor_hook`](#interceptorhook).
1. Hachimi overwrites the start of `target` with a jump to `your_hook` and copies the original instructions into a small stub called a **trampoline**.
1. When the game calls `target`, the CPU jumps into `your_hook` with the game's exact arguments.
1. Inside `your_hook`, you inspect or modify arguments, then call the saved **trampoline** (never `target`) to run the original game code.
1. The trampoline returns to `your_hook`, where you can inspect or change the return value before returning to the game.

Because Hachimi does not know your hooked method's signature, `interceptor_hook` returns the trampoline as a raw `*mut c_void`. Store it in an `AtomicPtr` using `Ordering::Release` when writing and `Ordering::Acquire` when reading so other threads see the stored address. For standalone flags and counters like `AtomicBool` or `AtomicU64`, `Ordering::Relaxed` is enough. Before calling the trampoline, cast it back to your `extern "C" fn(...)` type with `mem::transmute`:

```rust
use std::{
    ffi::c_void,
    mem, ptr,
    sync::atomic::{AtomicPtr, Ordering},
};

type GetWidthFn = unsafe extern "C" fn() -> i32;
static ORIG_GET_WIDTH: AtomicPtr<c_void> = AtomicPtr::new(ptr::null_mut());

unsafe extern "C" fn get_width_hook() -> i32 {
    let trampoline = ORIG_GET_WIDTH.load(Ordering::Acquire);
    if trampoline.is_null() {
        return 0;
    }
    let orig: GetWidthFn = mem::transmute(trampoline);
    orig() // Calls the original game method without re-entering `get_width_hook`.
}
```

#### What a hook can do

Inside your Rust hook function, you control the call in four ways:

1. **Observe calls:** count invocations or log diagnostics, then forward arguments straight to the trampoline.
1. **Modify arguments:** change or clamp incoming parameters before passing them to the trampoline.
1. **Skip the original method:** return early (or return a fallback value) without calling the trampoline.
1. **Override the return value:** call the trampoline first, inspect its return value, and return a modified result.

All four actions appear with matching `// 1.` through `// 4.` comments in the [two-hook example](#complete-two-hook-example-modify-skip-override-return-unhook) below.

#### How to tell if a method in `dump.cs` is an icall

Before calling `interceptor_hook`, you need the target method's native address. Unity has two kinds of methods:

- **Normal IL2CPP methods:** C# methods compiled to native code (including all game code in `umamusume.dll`). Look these up with [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) or [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr).
- **Unity internal calls (icalls):** Native C++ engine functions exposed to C# inside `UnityEngine.*.dll` assemblies. Look these up with [`il2cpp_resolve_icall`](#il2cppresolveicall) so you hook the C++ engine binding directly instead of a lazy C# wrapper thunk.

::: warning `dump.cs` does not print `extern` or `[MethodImpl(InternalCall)]`
Il2CppDumper reads `global-metadata.dat`, which does not store the C# `extern` keyword. In real `dump.cs` files, both normal C# methods and Unity icalls look like `public static int get_width() { }` with an `// RVA:` comment.
:::

Compare how a normal C# method and three Unity icalls look in a real JP PC dump (`dump_pc.cs`):

```csharp
// Dll : UnityEngine.CoreModule.dll
// Namespace: UnityEngine

// Normal C# method: no native binding attribute -> use il2cpp_get_method_addr
[ExcludeFromDocs]
// RVA: 0x5D4AAF0 Offset: 0x5D496F0 VA: 0x7FFCA946AAF0
public void ReadPixels(Rect source, int destX, int destY) { }

// Unity icall 1: marked with [NativeMethod(...)] -> use il2cpp_resolve_icall
[NativeMethod(Name = "GetWidth", IsThreadSafe = True)]
// RVA: 0x5D37EE0 Offset: 0x5D36AE0 VA: 0x7FFCA9457EE0
public static int get_width() { }

// Unity icall 2: marked with [FreeFunction(...)] -> use il2cpp_resolve_icall
[FreeFunction("SetTargetFrameRate")]
// RVA: 0x5D192E0 Offset: 0x5D17EE0 VA: 0x7FFCA94392E0
public static void set_targetFrameRate(int value) { }

// Unity icall 3: private `*_Injected` method taking `out`/`ref` struct -> use il2cpp_resolve_icall
// RVA: 0x5D65200 Offset: 0x5D63E00 VA: 0x7FFCA9485200
private void get_position_Injected(out Vector3 ret) { }
```

Use these four checks to decide which lookup function to call:

1. **Check the assembly (`// Dll : ...`).** Game assemblies such as `umamusume.dll` or `_Cyan.dll` never contain Unity icalls. Always use `il2cpp_get_method_addr` (or `il2cpp_get_method_overload_addr`).
1. **Look for Unity binding attributes (PC dumps like `dump_pc.cs`).** Look for `[FreeFunction]`, `[NativeMethod]`, `[NativeProperty]`, `[NativeName]`, `[StaticAccessor]`, or `[NativeHeader]` above the class or method.
1. **Look for `_Injected` and `_Internal` names (Android dumps like `dump.cs`).** Android dumps strip attributes and print `Int32` or `Single` instead of `int` or `float`. Private `*_Injected` methods (like `get_position_Injected`) and `*_Internal` methods (like `LoadFromFile_Internal`) inside `UnityEngine.*.dll` are Unity icalls.
1. **Confirm at runtime with `il2cpp_resolve_icall`.** For a `UnityEngine.*` method, `il2cpp_resolve_icall` returns a non-null address only if that method is a registered icall. If it returns `null`, use `il2cpp_get_method_addr`:

   ```rust
   use std::ffi::{c_char, c_void};

   type ResolveIcallFn = unsafe extern "C" fn(*const c_char) -> *mut c_void;
   type GetMethodAddrFn = unsafe extern "C" fn(*mut c_void, *const c_char, i32) -> *mut c_void;

   unsafe fn resolve_unity_target(
       resolve_icall: ResolveIcallFn,
       get_method_addr: GetMethodAddrFn,
       klass: *mut c_void,
   ) -> *mut c_void {
       // Try the Unity icall first, and fall back to normal IL2CPP lookup if null.
       let icall = resolve_icall(c"UnityEngine.Screen::get_width()".as_ptr());
       if !icall.is_null() {
           return icall;
       }
       get_method_addr(klass, c"get_width".as_ptr(), 0)
   }
   ```

##### Picking the right lookup function

| What `dump.cs` shows | Lookup function | Example |
| :--- | :--- | :--- |
| Normal C# method with a unique parameter count | [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) | `Texture2D.ReadPixels(Rect, int, int)` (`args_count = 3`) |
| Multiple C# overloads with the same name and parameter count | [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr) | `SetValue(int)` vs `SetValue(float)` (pass `Il2CppTypeEnum` array) |
| Unity engine icall (`UnityEngine.*.dll` with native binding attributes, `*_Injected`, or `*_Internal`) | [`il2cpp_resolve_icall`](#il2cppresolveicall) | `"UnityEngine.Screen::get_width()"` |

##### Writing the `il2cpp_resolve_icall` string from `dump.cs`

An icall name uses the format `"<Namespace>.<Class>::<Method>(<FullParamTypes>)"` with no spaces and no return type. Replace C# type aliases with full .NET names, and add `&` for `ref` or `out` parameters:

| Parameter in `dump.cs` | Name inside `il2cpp_resolve_icall` | Real example from Hachimi |
| :--- | :--- | :--- |
| (no parameters) | `()` | `"UnityEngine.Screen::get_width()"` |
| `int` / `Int32` | `System.Int32` | `"UnityEngine.Application::set_targetFrameRate(System.Int32)"` |
| `float` / `Single` | `System.Single` | `"UnityEngine.Camera::set_fieldOfView(System.Single)"` |
| `bool` / `Boolean` | `System.Boolean` | `"UnityEngine.Behaviour::set_enabled(System.Boolean)"` |
| `string` / `String` | `System.String` | `"UnityEngine.AssetBundle::LoadFromFile_Internal(System.String,System.UInt32,System.UInt64)"` |
| `ref T` or `out T` | `<Namespace>.<Type>&` | `"UnityEngine.Transform::get_position_Injected(UnityEngine.Vector3&)"` |
| `byte[]` / `Byte[]` | `System.Byte[]` | `"UnityEngine.AssetBundle::LoadFromMemoryAsync_Internal(System.Byte[],System.UInt32)"` |

#### Reading Unity `2022.3.62f2` and `libil2cpp` source for Unity hooks

Umamusume JP runs on **Unity `2022.3.62f2`**. When you want to hook Unity engine APIs (`UnityEngine.*`) or call lower-level IL2CPP C exports, two public source repositories match that version:

- **[UnityCsReference (`2022.3.62f2`)](https://github.com/Unity-Technologies/UnityCsReference/tree/2022.3.62f2):** Unity's official C# reference source for `UnityEngine.*` classes, structs, enums, and native bindings.
- **[libil2cpp-archive (`2022.3.62`)](https://github.com/js6pak/libil2cpp-archive/tree/2022.3.62):** C++ headers and runtime source for Unity's IL2CPP runtime (`GameAssembly.dll` on Windows, `libil2cpp.so` on Android).

::: warning Unity engine hooks only (different from `dump.cs`)
These two repositories are source code for **Unity engine classes and the IL2CPP runtime only**, not generated `dump.cs` files. Game assemblies such as `umamusume.dll` (`Gallop.*`) or `_Cyan.dll` are not in either repository. Dump the game with Il2CppDumper to inspect game classes, field byte offsets, and final compiled method names.
:::

Compare how `dump.cs` differs from these two source repositories when reading them:

| Source | Format and scope | What it shows | What it omits |
| :--- | :--- | :--- | :--- |
| `dump.cs` (from Il2CppDumper) | One generated file of empty `{ }` stubs for all game and Unity assemblies (`umamusume.dll`, `UnityEngine.*.dll`) | Exact field byte offsets (`// 0x10`), RVAs (`// RVA: 0x...`), generated `*_Injected` names, and final player signatures | C# method bodies and the `extern` keyword |
| `UnityCsReference` (`2022.3.62f2`) | Original C# source tree (`.cs` and `.bindings.cs` files) for `UnityEngine.*` only | Real C# method bodies, `extern` keywords, `[FreeFunction]` / `[NativeMethod]` attributes, struct fields, and enum values | Game code (`umamusume.dll`), field byte offsets, RVAs, and generated `*_Injected` stubs |
| `libil2cpp-archive` (`2022.3.62`) | C and C++ source tree for the IL2CPP runtime (`GameAssembly.dll` / `libil2cpp.so`) only | Exported `il2cpp_*` C functions, `Il2CppTypeEnum` values, and internal VM structs (`MethodInfo`, `Il2CppObject`) | Game code (`umamusume.dll`) and `UnityEngine.*` C# classes or icalls |

##### Reading `UnityCsReference` (`2022.3.62f2`)

Most `UnityEngine` types live under `Runtime/`. Files ending in `.bindings.cs` declare native engine hooks, while companion `.cs` files hold C# wrappers, structs, and enums.

Follow these five steps to map a Unity C# file to Hachimi's plugin API:

1. **Check for the `extern` keyword to separate icalls from normal C# methods.** Unlike `dump.cs`, `UnityCsReference` preserves `extern` and C# method bodies. For example, `Runtime/Export/Application/Application.bindings.cs` declares `targetFrameRate` with `extern` and `[FreeFunction]`, so it is a Unity icall:

   ```csharp
   // Runtime/Export/Application/Application.bindings.cs (Unity 2022.3.62f2)
   extern public static int targetFrameRate
   {
       [FreeFunction("GetTargetFrameRate")]
       get;
       [FreeFunction("SetTargetFrameRate")]
       set;
   }
   ```

   A property getter maps to `get_<Name>` and a setter maps to `set_<Name>`. Pass `"UnityEngine.Application::set_targetFrameRate(System.Int32)"` to [`il2cpp_resolve_icall`](#il2cppresolveicall) with Rust signature `unsafe extern "C" fn(value: i32)`.

1. **Compare C# wrapper methods with their `extern` helpers.** In `Runtime/Export/Graphics/Texture.cs`, `ReadPixels` has a normal C# body and calls a private `extern` method declared in `Runtime/Export/Graphics/Texture.bindings.cs`:

   ```csharp
   // Runtime/Export/Graphics/Texture.cs (normal C# wrapper -> il2cpp_get_method_addr)
   public void ReadPixels(Rect source, int destX, int destY, bool recalculateMipMaps)
   {
       if (!isReadable) throw CreateNonReadableException(this);
       ReadPixelsImpl(source, destX, destY, recalculateMipMaps);
   }

   // Runtime/Export/Graphics/Texture.bindings.cs (private extern -> il2cpp_resolve_icall)
   [FreeFunction(Name = "Texture2DScripting::ReadPixels", HasExplicitThis = true)]
   extern private void ReadPixelsImpl(Rect source, int destX, int destY, bool recalculateMipMaps);
   ```

   To hook this 4-parameter C# wrapper, use [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) on `Texture2D::ReadPixels` with `args_count = 4`. To hook the native C++ binding instead, resolve the generated `*_Injected` icall shown in step 3.

1. **Expect `*_Injected` names when an `extern` method passes or returns a `struct`.** Unity's binding generator cannot pass C# value-type structs across the icall boundary by value. Instead, it generates a private `*_Injected` icall that passes each struct as `ref` or `out`. For example, `Runtime/Transform/ScriptBindings/Transform.bindings.cs` declares:

   ```csharp
   // Runtime/Transform/ScriptBindings/Transform.bindings.cs (Unity 2022.3.62f2)
   public extern Vector3 position { get; set; }
   ```

   In the compiled game (`dump_pc.cs`), Unity generates `private void get_position_Injected(out Vector3 ret)` and `private void set_position_Injected(ref Vector3 value)`. Map those to [`il2cpp_resolve_icall`](#il2cppresolveicall) with `"UnityEngine.Transform::get_position_Injected(UnityEngine.Vector3&)"` and Rust signature `unsafe extern "C" fn(this: *mut c_void, ret: *mut Vector3)`. The same rule turns `ReadPixelsImpl(Rect source, ...)` into `ReadPixelsImpl_Injected(ref Rect source, ...)`.

1. **Read exact field order for `struct` types and numeric values for `enum` types.** In `Runtime/Export/Geometry/Rect.cs`, `Rect` has `[StructLayout(LayoutKind.Sequential)]` and four `float` fields (`m_XMin`, `m_YMin`, `m_Width`, `m_Height`). That maps directly to a `#[repr(C)]` Rust struct with four `f32` fields. Likewise, `Runtime/Export/Graphics/Graphics.bindings.cs` defines `FullScreenMode`:

   ```csharp
   // Runtime/Export/Graphics/Graphics.bindings.cs (Unity 2022.3.62f2)
   public enum FullScreenMode
   {
       ExclusiveFullScreen = 0,
       FullScreenWindow = 1,
       MaximizedWindow = 2,
       Windowed = 3,
   }
   ```

   C# enums default to 32-bit `int` (`i32` in Rust), so pass `3i32` for `FullScreenMode.Windowed` in your hook.

1. **Watch for `#if UNITY_EDITOR` blocks and Editor shims.** `UnityCsReference` includes Editor-only wrappers that do not exist in standalone player builds. For example, in `Runtime/Export/Graphics/Graphics.bindings.cs`, `Screen` delegates to `EditorScreen` and `ShimManager.screenShim`, while player builds compile `EditorScreen`'s `extern` methods directly onto `UnityEngine.Screen`:

   ```csharp
   // Runtime/Export/Graphics/Graphics.bindings.cs (Editor shim in UnityCsReference)
   public sealed partial class Screen
   {
       public static int width => EditorScreen.width;
   }
   internal sealed class EditorScreen
   {
       extern public static int width { [NativeMethod(Name = "GetWidth", IsThreadSafe = true)] get; }
   }
   ```

   Confirm the final player signature in `dump.cs` or verify at runtime that `il2cpp_resolve_icall` returns a non-null pointer.

| What you see in `UnityCsReference` | Hachimi plugin API to use | Concrete mapping |
| :--- | :--- | :--- |
| Normal C# method with a `{ ... }` body (no `extern`) | [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) (or [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr) if overloaded) | `Texture2D.ReadPixels(Rect, int, int)` -> `args_count = 3` |
| `extern` method or property with primitive or class arguments | [`il2cpp_resolve_icall`](#il2cppresolveicall) | `Application.targetFrameRate` setter -> `"UnityEngine.Application::set_targetFrameRate(System.Int32)"` |
| `extern` method or property taking or returning a `struct` | [`il2cpp_resolve_icall`](#il2cppresolveicall) with `*_Injected` and `&` | `Transform.position` getter -> `"UnityEngine.Transform::get_position_Injected(UnityEngine.Vector3&)"` |
| `public struct ...` with `[StructLayout(LayoutKind.Sequential)]` | `#[repr(C)] struct` in Rust | `Rect` (`4` x `float`) -> `#[repr(C)] struct Rect { x: f32, y: f32, width: f32, height: f32 }` |
| `public enum ...` | Underlying integer type (`i32` by default) | `FullScreenMode.Windowed` -> `3i32` |

##### Reading `libil2cpp-archive` (`2022.3.62`)

Hachimi's `il2cpp_*` plugin functions wrap common IL2CPP operations. When you need an IL2CPP C export that Hachimi does not wrap, or want to look up overload type codes, read these five files in `libil2cpp-archive`:

1. **`il2cpp-api-functions.h` lists every C export for [`il2cpp_resolve_symbol`](#il2cppresolvesymbol).** Each `DO_API(ReturnType, function_name, (Params...));` line declares a C symbol exported by `GameAssembly.dll` or `libil2cpp.so`. For example:

   ```c
   // il2cpp-api-functions.h (libil2cpp 2022.3.62)
   DO_API(int32_t, il2cpp_class_instance_size, (Il2CppClass * klass));
   DO_API(size_t, il2cpp_field_get_offset, (FieldInfo * field));
   ```

   Translate `DO_API` directly into a Rust `unsafe extern "C" fn` type and resolve it by name with `il2cpp_resolve_symbol`:

   ```rust
   use std::ffi::{c_char, c_void};

   type ResolveSymbolFn = unsafe extern "C" fn(*const c_char) -> *mut c_void;
   type ClassInstanceSizeFn = unsafe extern "C" fn(*mut c_void) -> i32;
   type FieldGetOffsetFn = unsafe extern "C" fn(*mut c_void) -> usize;

   unsafe fn read_class_size_and_field_offset(
       resolve_symbol: ResolveSymbolFn,
       klass: *mut c_void,
       field: *mut c_void,
   ) -> Option<(i32, usize)> {
       let size_ptr = resolve_symbol(c"il2cpp_class_instance_size".as_ptr());
       let offset_ptr = resolve_symbol(c"il2cpp_field_get_offset".as_ptr());
       if size_ptr.is_null() || offset_ptr.is_null() {
           return None;
       }

       let class_instance_size: ClassInstanceSizeFn = std::mem::transmute(size_ptr);
       let field_get_offset: FieldGetOffsetFn = std::mem::transmute(offset_ptr);
       Some((class_instance_size(klass), field_get_offset(field)))
   }
   ```

1. **`il2cpp-blob.h` defines the `Il2CppTypeEnum` numbers for [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr).** When a class has multiple methods with the same name and parameter count, pass the numeric values from `enum Il2CppTypeEnum` in `il2cpp-blob.h`:

   ```c
   // il2cpp-blob.h (libil2cpp 2022.3.62)
   IL2CPP_TYPE_BOOLEAN   = 0x02, // bool
   IL2CPP_TYPE_I4        = 0x08, // int (Int32)
   IL2CPP_TYPE_R4        = 0x0c, // float (Single)
   IL2CPP_TYPE_STRING    = 0x0e, // string
   IL2CPP_TYPE_VALUETYPE = 0x11, // C# struct or enum
   IL2CPP_TYPE_CLASS     = 0x12, // C# class
   ```

   For example, if a class has both `SetValue(int)` and `SetValue(float)`, pass `[0x0c]` (`IL2CPP_TYPE_R4`) to select the `float` overload:

   ```rust
   use std::ffi::{c_char, c_void};

   const IL2CPP_TYPE_R4: u32 = 0x0c; // 12, from libil2cpp-archive/il2cpp-blob.h

   type GetMethodOverloadAddrFn =
       unsafe extern "C" fn(*mut c_void, *const c_char, *const u32, usize) -> *mut c_void;

   unsafe fn resolve_float_overload(
       get_overload_addr: GetMethodOverloadAddrFn,
       klass: *mut c_void,
   ) -> *mut c_void {
       let params = [IL2CPP_TYPE_R4];
       get_overload_addr(klass, c"SetValue".as_ptr(), params.as_ptr(), params.len())
   }
   ```

1. **`il2cpp-class-internals.h` and `il2cpp-object-internals.h` show runtime struct layouts.** These headers document what Hachimi's opaque pointers (`*const MethodInfo`, `*mut FieldInfo`, `*mut Il2CppObject`, `*mut Il2CppString`) contain in memory:

   ```c
   // il2cpp-object-internals.h (libil2cpp 2022.3.62)
   typedef struct Il2CppObject {
       Il2CppClass *klass;   // 0x0 (8 bytes on 64-bit)
       MonitorData *monitor; // 0x8 (8 bytes on 64-bit)
   } Il2CppObject;           // Instance fields start at 0x10

   typedef struct Il2CppString {
       Il2CppObject object;
       int32_t length;       // UTF-16 code-unit count
       Il2CppChar chars[0];  // UTF-16 character data
   } Il2CppString;
   ```

   - `MethodInfo` in `il2cpp-class-internals.h` stores `Il2CppMethodPointer methodPointer` as its first field. Hachimi's [`il2cpp_get_method_addr`](#il2cppgetmethodaddr) reads that field for you.
   - `Il2CppObject` starts with two 8-byte pointers (`klass` and `monitor`), which is why instance fields in `dump.cs` start at offset `0x10` on 64-bit platforms.
   - Always prefer Hachimi's [`il2cpp_string_chars`](#il2cppstringchars) and [`il2cpp_string_new`](#il2cppstringnew) over indexing `Il2CppString` offsets by hand.

1. **`vm/InternalCalls.cpp` explains how [`il2cpp_resolve_icall`](#il2cppresolveicall) matches icall names.** `InternalCalls::Resolve(const char* name)` checks the exact string you pass first. If that misses and the string contains `(`, it trims from `(` to the end and retries `"Namespace.Class::Method"`:

   ```text
   1st lookup: "UnityEngine.Time::set_timeScale(System.Single)"
   2nd lookup: "UnityEngine.Time::set_timeScale"
   ```

   Passing full parameter types works for both overloaded and non-overloaded icalls, while omitting `(...)` works when the icall has no overloads.

| File in `libil2cpp-archive` | What it defines | Hachimi plugin API |
| :--- | :--- | :--- |
| `il2cpp-api-functions.h` | Every exported C function (`DO_API(...)`) | [`il2cpp_resolve_symbol`](#il2cppresolvesymbol) |
| `il2cpp-blob.h` | `Il2CppTypeEnum` parameter type constants | [`il2cpp_get_method_overload`](#il2cppgetmethodoverload), [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr) |
| `il2cpp-class-internals.h` | `MethodInfo`, `FieldInfo`, `Il2CppClass` layouts | Reference for [`il2cpp_get_method`](#il2cppgetmethod), [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname) |
| `il2cpp-object-internals.h` | `Il2CppObject`, `Il2CppString`, `Il2CppArray` layouts | Reference for [`il2cpp_string_chars`](#il2cppstringchars), [`il2cpp_get_field_value`](#il2cppgetfieldvalue) |
| `vm/InternalCalls.cpp` | `InternalCalls::Resolve` name lookup fallback rules | [`il2cpp_resolve_icall`](#il2cppresolveicall) |
| `libil2cpp.icalls` | `.NET` / `Mono` runtime icalls only (`System.*`, `Mono.*`, `Microsoft.*`), not `UnityEngine.*` | [`il2cpp_resolve_icall`](#il2cppresolveicall) (runtime icalls only) |

::: warning `libil2cpp.icalls` does not list `UnityEngine.*` icalls
The root file [`libil2cpp.icalls`](https://github.com/js6pak/libil2cpp-archive/blob/2022.3.62/libil2cpp.icalls) only lists .NET and Mono runtime icalls (`System.*`, `Mono.*`, and `Microsoft.*`), such as `System.Environment::get_TickCount()`. It contains zero `UnityEngine.*` entries because Unity's engine binary (`UnityPlayer.dll` or `libunity.so`) registers Unity icalls at runtime through `il2cpp_add_internal_call`. Use `UnityCsReference` and `dump.cs` to find `UnityEngine.*` icalls instead.
:::

#### Translating a `dump.cs` signature to Rust

Suppose `dump_pc.cs` shows these two Unity methods in `UnityEngine.CoreModule.dll`:

```csharp
namespace UnityEngine {
    public sealed class Texture2D : Texture {
        // Instance method (not static): Rust adds `this: *mut c_void` first.
        public void ReadPixels(Rect source, int destX, int destY) { }
    }

    public sealed class Screen {
        // Static Unity icall (no `this`) that returns `int` (`i32`).
        [NativeMethod(Name = "GetWidth", IsThreadSafe = True)]
        public static int get_width() { }
    }
}
```

Follow three rules to write the matching Rust `extern "C"` signature:

1. **Instance methods add a hidden `this` pointer first.** Because `ReadPixels` is not `static`, add `this: *mut c_void` as the first parameter in Rust. Static methods like `Screen.get_width()` omit `this`.
1. **`args_count` counts only the C# parameters.** Pass `3` to `il2cpp_get_method_addr` for `ReadPixels` (`source`, `destX`, `destY`), not `4`.
1. **Value-type structs need `#[repr(C)]`.** `UnityEngine.Rect` is a C# `struct` holding four `float` fields (`x`, `y`, `width`, `height`), so declare a matching `#[repr(C)]` struct in Rust (explained below).

Here are the matching Rust function pointer types for those two methods:

```rust
use std::ffi::c_void;

#[repr(C)]
#[derive(Clone, Copy)]
struct Rect {
    x: f32,
    y: f32,
    width: f32,
    height: f32,
}

// Instance method: hidden `this` comes first, followed by the 3 C# parameters.
type ReadPixelsFn = unsafe extern "C" fn(this: *mut c_void, source: Rect, dest_x: i32, dest_y: i32);

// Static method: no `this` pointer, returns `i32` for C# `int`.
type GetScreenWidthFn = unsafe extern "C" fn() -> i32;
```

#### How `#[repr(C)]` value-type structs work

By default, the Rust compiler may reorder fields inside a `struct` in memory to save space. IL2CPP compiles C# `struct` types into C++ structs whose fields stay in declaration order with C alignment rules.

Putting `#[repr(C)]` above a Rust `struct` forces Rust to keep fields in the exact order you wrote them with matching C alignment. Without `#[repr(C)]`, your hook can read wrong numbers or corrupt the call stack.

##### Value types vs reference types in `dump.cs`

Check the keyword next to the type name in `dump.cs`:

- **Reference types (`class`, `string`, arrays, interfaces):** always passed as a single 8-byte pointer (`*mut c_void`) on 64-bit Windows and Android. Do not copy a C# `class`'s fields into a Rust struct.
- **Value types (`struct`, primitives, `enum`):** stored inline as raw bytes and passed by value. A C# `struct` parameter needs a matching `#[repr(C)]` struct in Rust.
- **By-reference parameters (`ref T`, `out T`, `in T`):** passed as a pointer (`*mut T` or `*const T`) even when `T` is a `struct` or primitive.

##### Reading a C# `struct` from `dump.cs`

Here is how `UnityEngine.Rect` appears in `dump.cs`:

```csharp
// Declared with `struct` (value type), not `class`
public struct Rect
{
    // Instance fields (KEEP these, in this exact order)
    private float m_XMin;   // 0x0
    private float m_YMin;   // 0x4
    private float m_Width;  // 0x8
    private float m_Height; // 0xC

    // Static fields and properties (SKIP these: 0 bytes inside the struct)
    public static Rect zero { get; }
    public float x { get; set; }
}
```

Follow three rules when turning a `dump.cs` `struct` into Rust:

1. **Copy only instance fields.** Ignore `static` fields, `const` values, and properties (`get;` / `set;`), because none of them take up space inside the struct value.
1. **Match order and types, not names.** Rust field names can differ from C# (`x` works instead of `m_XMin`). Every field must keep the same order and byte size.
1. **Check the hex offsets.** Each `float` is 4 bytes (`0x0`, `0x4`, `0x8`, `0xC`), giving a 16-byte struct:

   ```rust
   #[repr(C)]
   #[derive(Debug, Clone, Copy, Default)]
   struct Rect {
       x: f32,      // 0x0 (m_XMin)
       y: f32,      // 0x4 (m_YMin)
       width: f32,  // 0x8 (m_Width)
       height: f32, // 0xC (m_Height)
   }
   ```

##### Complete C# to Rust type mapping table

Use this table whenever you translate a `dump.cs` method parameter, return type, or `struct` field to Rust:

| C# type in `dump.cs` | Kind | Rust type | Size (64-bit) | Example C# -> Rust |
| :--- | :--- | :--- | :---: | :--- |
| `bool` | Primitive | `bool` (or `u8`) | 1 byte | `bool visible` -> `visible: bool` |
| `sbyte` / `byte` | Primitive | `i8` / `u8` | 1 byte | `byte alpha` -> `alpha: u8` |
| `short` / `ushort` | Primitive | `i16` / `u16` | 2 bytes | `short id` -> `id: i16` |
| `char` | Primitive (UTF-16) | `u16` | 2 bytes | `char ch` -> `ch: u16` |
| `int` / `uint` | Primitive | `i32` / `u32` | 4 bytes | `int destX` -> `dest_x: i32` |
| `long` / `ulong` | Primitive | `i64` / `u64` | 8 bytes | `long ticks` -> `ticks: i64` |
| `float` / `double` | Primitive | `f32` / `f64` | 4 / 8 bytes | `float dt` -> `dt: f32` |
| `IntPtr` / `UIntPtr` | Primitive | `isize` / `usize` | 8 bytes | `IntPtr handle` -> `handle: isize` |
| `enum Foo` (default `: int`) | Enum | Underlying integer (`i32`, `u8`, etc.) | Usually 4 bytes | `TextureFormat fmt` -> `fmt: i32` |
| `class` / `string` / `T[]` | Reference | `*mut c_void` | 8 bytes | `string name` -> `name: *mut c_void` |
| `struct` (such as `Rect`) | Value type | `#[repr(C)] struct` | Fields + padding | `Rect source` -> `source: Rect` |
| `ref T` / `out T` / `in T` | By-reference | `*mut T` / `*const T` | 8 bytes | `ref Vector3 pos` -> `pos: *mut Vector3` |

::: tip Why use `i32` instead of a Rust `enum`
C# enums allow any integer value at runtime. In Rust, receiving an unlisted discriminant inside a Rust `enum` is undefined behavior, so always use the underlying integer type (`i32`, `u8`, etc.) in `extern "C"` hooks.
:::

##### Common Unity `#[repr(C)]` structs and offset checks

The block below defines the Unity structs used most often in hooks, plus a mixed struct showing pointers, nested value types, and alignment padding. Use `std::mem::size_of` and `std::mem::offset_of!` to verify your Rust layout against the hex offsets in `dump.cs` at compile time.

```rust
use std::{
    ffi::c_void,
    mem::{offset_of, size_of},
};

#[repr(C)]
#[derive(Debug, Clone, Copy, Default)]
struct Vector2 {
    x: f32,
    y: f32,
}

#[repr(C)]
#[derive(Debug, Clone, Copy, Default)]
struct Vector3 {
    x: f32,
    y: f32,
    z: f32,
}

#[repr(C)]
#[derive(Debug, Clone, Copy, Default)]
struct Rect {
    x: f32,
    y: f32,
    width: f32,
    height: f32,
}

#[repr(C)]
#[derive(Debug, Clone, Copy, Default)]
struct Color {
    r: f32,
    g: f32,
    b: f32,
    a: f32,
}

#[repr(C)]
#[derive(Debug, Clone, Copy, Default)]
struct Color32 {
    r: u8,
    g: u8,
    b: u8,
    a: u8,
}

// Mixed struct: class references are `*mut c_void`, nested structs embed by value,
// and enums use their underlying integer type.
#[repr(C)]
#[derive(Debug, Clone, Copy)]
struct SampleTextSettings {
    font: *mut c_void, // C# class reference (0x0, 8 bytes)
    color: Color,      // nested #[repr(C)] struct (0x8, 16 bytes)
    font_size: i32,    // C# int (0x18, 4 bytes)
    rich_text: bool,   // C# bool (0x1C, 1 byte, followed by 3 bytes of padding)
    font_style: i32,   // C# enum : int (0x20, 4 bytes)
    pivot: Vector2,    // nested #[repr(C)] struct (0x24, 8 bytes)
}

// Compile-time checks: `cargo build` fails if any size or offset disagrees with `dump.cs`.
const _: () = assert!(size_of::<Vector2>() == 8);
const _: () = assert!(size_of::<Vector3>() == 12);
const _: () = assert!(size_of::<Rect>() == 16);
const _: () = assert!(size_of::<Color>() == 16);
const _: () = assert!(size_of::<Color32>() == 4);
const _: () = assert!(offset_of!(SampleTextSettings, color) == 0x8);
const _: () = assert!(offset_of!(SampleTextSettings, font_style) == 0x20);
const _: () = assert!(offset_of!(SampleTextSettings, pivot) == 0x24);
```

##### Common `#[repr(C)]` pitfalls

- **Alignment padding between fields:** A 1-byte `bool` followed by a 4-byte `i32` leaves 3 invisible padding bytes in between so the `i32` starts on a 4-byte boundary (`0x4`). Compare every field offset against `dump.cs` using `offset_of!`:

  ```rust
  use std::mem::{offset_of, size_of};

  // Matches C#:
  // public struct PaddedSample {
  //     public bool active; // 0x0 (1 byte + 3 bytes padding)
  //     public int count;   // 0x4 (4 bytes)
  // }
  #[repr(C)]
  #[derive(Clone, Copy)]
  struct PaddedSample {
      active: bool,
      count: i32,
  }

  const _: () = assert!(offset_of!(PaddedSample, active) == 0x0);
  const _: () = assert!(offset_of!(PaddedSample, count) == 0x4);
  const _: () = assert!(size_of::<PaddedSample>() == 8);
  ```

- **Explicit-layout structs:** Most Unity structs use sequential layout, which `#[repr(C)]` matches. If `dump.cs` shows `[FieldOffset(...)]` or a gap between offsets, insert explicit padding bytes (`_pad: [u8; N]`) or read fields with [`il2cpp_get_field_value`](#il2cppgetfieldvalue):

  ```rust
  use std::mem::offset_of;

  // Matches C# with a 4-byte gap between `id` (0x0..0x4) and `scale` (0x8..0xC):
  // [StructLayout(LayoutKind.Explicit)]
  // public struct ExplicitSample {
  //     [FieldOffset(0x0)] public int id;
  //     [FieldOffset(0x8)] public float scale;
  // }
  #[repr(C)]
  #[derive(Clone, Copy)]
  struct ExplicitSample {
      id: i32,
      _pad0: [u8; 4], // Fills 0x4..0x8 so `scale` lands at 0x8.
      scale: f32,
  }

  const _: () = assert!(offset_of!(ExplicitSample, scale) == 0x8);
  ```

- **`ref`, `out`, and `in` parameters:** Passing `Rect` by value when C# expects `ref Rect` corrupts the call. Use `*mut T` for `ref`/`out` and `*const T` for `in`:

  ```rust
  use std::ffi::c_void;

  #[repr(C)]
  #[derive(Clone, Copy)]
  struct Rect {
      x: f32,
      y: f32,
      width: f32,
      height: f32,
  }

  // Matches C#: public void ClampBounds(ref Rect bounds, out int clamped, in Rect limits);
  type ClampBoundsFn = unsafe extern "C" fn(
      this: *mut c_void,
      bounds: *mut Rect,   // `ref Rect` -> mutable pointer
      clamped: *mut i32,   // `out int` -> mutable pointer
      limits: *const Rect, // `in Rect` -> const pointer
  );
  // Avoid: passing `bounds: Rect` by value for `ref Rect`.
  ```

- **Passing a `class` by value:** C# classes live on the GC heap behind an internal object header. Pass them as `*mut c_void` and read fields with [`il2cpp_get_field_from_name`](#il2cppgetfieldfromname) and [`il2cpp_get_field_value`](#il2cppgetfieldvalue):

  ```rust
  use std::ffi::c_void;

  // Matches C#: public void SetTarget(UnityEngine.GameObject target);
  // `GameObject` is a `class`, so pass `*mut c_void`, NOT a Rust struct.
  type SetTargetFn = unsafe extern "C" fn(this: *mut c_void, target: *mut c_void);
  ```

#### Complete two-hook example (modify, skip, override return, unhook)

This module resolves all hook and IL2CPP symbols from `HachimiGetApiFn` and installs two separate hooks:

- `read_pixels_hook` hooks an **instance `void` method** (`Texture2D.ReadPixels`), counts calls, optionally skips the original method when `BLOCK_READ_PIXELS` is `true`, and clamps negative destination coordinates before calling the trampoline.
- `get_screen_width_hook` hooks a **static `i32`-returning Unity icall** (`UnityEngine.Screen::get_width()`), calls the original trampoline, and overrides the return value when `OVERRIDE_SCREEN_WIDTH` is greater than `0`.

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    mem, ptr,
    sync::{
        atomic::{AtomicBool, AtomicI32, AtomicPtr, AtomicU64, Ordering},
        OnceLock,
    },
};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;

struct HookApi {
    hachimi_instance: unsafe extern "C" fn() -> *const c_void,
    hachimi_get_interceptor: unsafe extern "C" fn(*const c_void) -> *const c_void,
    interceptor_hook:
        unsafe extern "C" fn(*const c_void, *mut c_void, *mut c_void) -> *mut c_void,
    interceptor_unhook: unsafe extern "C" fn(*const c_void, *mut c_void) -> *mut c_void,
    il2cpp_get_assembly_image: unsafe extern "C" fn(*const c_char) -> *const c_void,
    il2cpp_get_class:
        unsafe extern "C" fn(*const c_void, *const c_char, *const c_char) -> *mut c_void,
    il2cpp_get_method_addr: unsafe extern "C" fn(*mut c_void, *const c_char, i32) -> *mut c_void,
    il2cpp_resolve_icall: unsafe extern "C" fn(*const c_char) -> *mut c_void,
    log: unsafe extern "C" fn(i32, *const c_char, *const c_char),
}

static HOOK_API: OnceLock<HookApi> = OnceLock::new();

// Each hook stores its own trampoline pointer in an AtomicPtr.
static ORIG_READ_PIXELS: AtomicPtr<c_void> = AtomicPtr::new(ptr::null_mut());
static ORIG_SCREEN_WIDTH: AtomicPtr<c_void> = AtomicPtr::new(ptr::null_mut());

// Runtime toggles controlled from your menu UI (zero locks inside hooks).
static BLOCK_READ_PIXELS: AtomicBool = AtomicBool::new(false);
static READ_PIXELS_CALLS: AtomicU64 = AtomicU64::new(0);
static OVERRIDE_SCREEN_WIDTH: AtomicI32 = AtomicI32::new(0);

#[repr(C)]
#[derive(Clone, Copy)]
struct Rect {
    x: f32,
    y: f32,
    width: f32,
    height: f32,
}

// Hook 1 signature: instance method -> hidden `this` first, then 3 C# parameters.
type ReadPixelsFn = unsafe extern "C" fn(
    this: *mut c_void,
    source: Rect,
    dest_x: i32,
    dest_y: i32,
);

// Hook 2 signature: static method -> no `this`, returns `i32`.
type GetScreenWidthFn = unsafe extern "C" fn() -> i32;

unsafe fn lookup<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}

unsafe fn resolve_hook_api(get_api: HachimiGetApiFn) -> Option<HookApi> {
    Some(HookApi {
        hachimi_instance: lookup(get_api, c"hachimi_instance")?,
        hachimi_get_interceptor: lookup(get_api, c"hachimi_get_interceptor")?,
        interceptor_hook: lookup(get_api, c"interceptor_hook")?,
        interceptor_unhook: lookup(get_api, c"interceptor_unhook")?,
        il2cpp_get_assembly_image: lookup(get_api, c"il2cpp_get_assembly_image")?,
        il2cpp_get_class: lookup(get_api, c"il2cpp_get_class")?,
        il2cpp_get_method_addr: lookup(get_api, c"il2cpp_get_method_addr")?,
        il2cpp_resolve_icall: lookup(get_api, c"il2cpp_resolve_icall")?,
        log: lookup(get_api, c"log")?,
    })
}

unsafe extern "C" fn read_pixels_hook(
    this: *mut c_void,
    source: Rect,
    dest_x: i32,
    dest_y: i32,
) {
    // 1. Observe: count calls with an atomic (zero allocation, no locks).
    READ_PIXELS_CALLS.fetch_add(1, Ordering::Relaxed);

    // 2. Skip: return early without calling the trampoline when blocked.
    if BLOCK_READ_PIXELS.load(Ordering::Relaxed) {
        return;
    }

    // 3. Modify arguments before forwarding to the original method.
    let safe_x = dest_x.max(0);
    let safe_y = dest_y.max(0);

    let trampoline = ORIG_READ_PIXELS.load(Ordering::Acquire);
    if !trampoline.is_null() {
        let orig: ReadPixelsFn = mem::transmute(trampoline);
        orig(this, source, safe_x, safe_y);
    }
}

unsafe extern "C" fn get_screen_width_hook() -> i32 {
    // Call the original method first to get the game's real width.
    let trampoline = ORIG_SCREEN_WIDTH.load(Ordering::Acquire);
    let real_width = if !trampoline.is_null() {
        let orig: GetScreenWidthFn = mem::transmute(trampoline);
        orig()
    } else {
        0
    };

    // 4. Override the return value when an override is configured.
    let custom = OVERRIDE_SCREEN_WIDTH.load(Ordering::Relaxed);
    if custom > 0 {
        custom
    } else {
        real_width
    }
}

unsafe fn install_read_pixels_hook(api: &HookApi, interceptor: *const c_void) -> bool {
    let image = (api.il2cpp_get_assembly_image)(c"UnityEngine.CoreModule.dll".as_ptr());
    if image.is_null() {
        return false;
    }

    let klass = (api.il2cpp_get_class)(
        image,
        c"UnityEngine".as_ptr(),
        c"Texture2D".as_ptr(),
    );
    if klass.is_null() {
        return false;
    }

    // Pass 3 (the C# parameter count, excluding the hidden `this`).
    let target = (api.il2cpp_get_method_addr)(klass, c"ReadPixels".as_ptr(), 3);
    if target.is_null() {
        return false;
    }

    let trampoline = (api.interceptor_hook)(
        interceptor,
        target,
        read_pixels_hook as *mut c_void,
    );
    if trampoline.is_null() {
        return false;
    }

    ORIG_READ_PIXELS.store(trampoline, Ordering::Release);
    true
}

unsafe fn install_screen_width_hook(api: &HookApi, interceptor: *const c_void) -> bool {
    // Unity engine icalls are resolved by their icall name.
    let target = (api.il2cpp_resolve_icall)(c"UnityEngine.Screen::get_width()".as_ptr());
    if target.is_null() {
        return false;
    }

    let trampoline = (api.interceptor_hook)(
        interceptor,
        target,
        get_screen_width_hook as *mut c_void,
    );
    if trampoline.is_null() {
        return false;
    }

    ORIG_SCREEN_WIDTH.store(trampoline, Ordering::Release);
    true
}

// Call this inside your exported `hachimi_init_v3` function.
unsafe fn init_hooks(get_api: HachimiGetApiFn) -> bool {
    let Some(api) = resolve_hook_api(get_api) else {
        return false;
    };
    if HOOK_API.set(api).is_err() {
        return false;
    }
    let Some(api) = HOOK_API.get() else {
        return false;
    };

    let hachimi = (api.hachimi_instance)();
    let interceptor = (api.hachimi_get_interceptor)(hachimi);

    let ok_pixels = install_read_pixels_hook(api, interceptor);
    let ok_width = install_screen_width_hook(api, interceptor);
    if ok_pixels && ok_width {
        (api.log)(3, c"MyPlugin".as_ptr(), c"Installed IL2CPP hooks".as_ptr());
    }
    ok_pixels || ok_width
}

unsafe fn remove_hooks() {
    let Some(api) = HOOK_API.get() else {
        return;
    };
    let hachimi = (api.hachimi_instance)();
    let interceptor = (api.hachimi_get_interceptor)(hachimi);

    let _orig_pixels = (api.interceptor_unhook)(interceptor, read_pixels_hook as *mut c_void);
    ORIG_READ_PIXELS.store(ptr::null_mut(), Ordering::Release);

    let _orig_width = (api.interceptor_unhook)(interceptor, get_screen_width_hook as *mut c_void);
    ORIG_SCREEN_WIDTH.store(ptr::null_mut(), Ordering::Release);
}
```

::: tip Toggling hook behavior safely at runtime
Keep hooks installed for the lifetime of the game and toggle behavior with an `AtomicBool` or `AtomicI32` from your UI instead of unhooking mid-gameplay. Repeatedly calling `interceptor_hook` and `interceptor_unhook` during gameplay can race with Unity threads currently running the method.
:::

```rust
use std::{
    ffi::{c_char, c_void},
    sync::atomic::{AtomicBool, Ordering},
};

type CheckboxFn = unsafe extern "C" fn(*mut c_void, *const c_char, *mut bool) -> bool;
static BLOCK_READ_PIXELS: AtomicBool = AtomicBool::new(false);

// Call inside a GUI menu section or window callback to toggle the hook safely.
unsafe fn draw_block_toggle(ui: *mut c_void, checkbox: CheckboxFn) {
    let mut blocked = BLOCK_READ_PIXELS.load(Ordering::Relaxed);
    if checkbox(ui, c"Block ReadPixels".as_ptr(), &mut blocked) {
        BLOCK_READ_PIXELS.store(blocked, Ordering::Relaxed);
    }
}
```

::: warning Write a separate hook function for each game method
Hachimi tracks each active hook by the address of your Rust hook function (`hook_addr`), not by the game method's address. If you pass the same Rust function to `interceptor_hook` for two different game methods, Hachimi treats it as already installed and skips the second method.

- **Wrong:** passing `my_shared_hook` for both `MethodA` and `MethodB` (`MethodB` is never hooked).
- **Right:** writing `method_a_hook` for `MethodA` and `method_b_hook` for `MethodB`.
:::

```rust
use std::ffi::c_void;

type HookFn = unsafe extern "C" fn(*const c_void, *mut c_void, *mut c_void) -> *mut c_void;

unsafe extern "C" fn method_a_hook() {}
unsafe extern "C" fn method_b_hook() {}

unsafe fn hook_two_methods(
    interceptor_hook: HookFn,
    interceptor: *const c_void,
    method_a: *mut c_void,
    method_b: *mut c_void,
) {
    // Right: each target gets its own distinct Rust hook function.
    let _tramp_a = interceptor_hook(interceptor, method_a, method_a_hook as *mut c_void);
    let _tramp_b = interceptor_hook(interceptor, method_b, method_b_hook as *mut c_void);
}
```

Saving the trampoline in an `AtomicPtr` avoids looking it up inside Hachimi on every call. You can also fetch it later with [`interceptor_get_trampoline_addr`](#interceptorgettrampolineaddr).

#### Common hooking mistakes

- **Mismatched function signature:** Missing `this: *mut c_void` on an instance method or adding `this` to a `static` method crashes on the first call. Compare both signatures carefully:

  ```rust
  use std::ffi::c_void;

  // C# instance method: `public void SetFov(float fov);` -> include `this` first.
  type InstanceSetFovFn = unsafe extern "C" fn(this: *mut c_void, fov: f32);

  // C# static method: `public static void SetTimeScale(float scale);` -> omit `this`.
  type StaticSetTimeScaleFn = unsafe extern "C" fn(scale: f32);
  ```

- **Calling `target` instead of `trampoline`:** Jumping back to `target` re-enters your hook in a loop until the stack overflows. Always invoke the trampoline returned by `interceptor_hook`:

  ```rust
  use std::{
      ffi::c_void,
      mem, ptr,
      sync::atomic::{AtomicPtr, Ordering},
  };

  static ORIG_SET_SCALE: AtomicPtr<c_void> = AtomicPtr::new(ptr::null_mut());
  type SetScaleFn = unsafe extern "C" fn(scale: f32);

  unsafe extern "C" fn set_scale_hook(scale: f32) {
      // Right: call the saved trampoline from `interceptor_hook`.
      let trampoline = ORIG_SET_SCALE.load(Ordering::Acquire);
      if !trampoline.is_null() {
          let orig: SetScaleFn = mem::transmute(trampoline);
          orig(scale);
      }
      // Avoid: calling the original `target` address directly (causes infinite recursion).
  }
  ```

- **Using `il2cpp_get_method_addr` on same-count overloads:** If `dump.cs` lists both `SetValue(int)` and `SetValue(float)`, `args_count = 1` can pick the wrong overload. Use [`il2cpp_get_method_overload_addr`](#il2cppgetmethodoverloadaddr) with the `Il2CppTypeEnum` array instead:

  ```rust
  use std::ffi::{c_char, c_void};

  type GetOverloadAddrFn =
      unsafe extern "C" fn(*mut c_void, *const c_char, *const u32, usize) -> *mut c_void;

  const IL2CPP_TYPE_R4: u32 = 0x0c; // 12, C# `float`

  unsafe fn find_set_value_float(
      get_overload_addr: GetOverloadAddrFn,
      klass: *mut c_void,
  ) -> *mut c_void {
      // Picks `SetValue(float)` instead of `SetValue(int)`.
      let params = [IL2CPP_TYPE_R4];
      get_overload_addr(klass, c"SetValue".as_ptr(), params.as_ptr(), params.len())
  }
  ```

- **Ignoring `null` lookup results:** Always check `.is_null()` after `il2cpp_get_assembly_image`, `il2cpp_get_class`, `il2cpp_get_method_addr`, and `il2cpp_resolve_icall` before calling `interceptor_hook`:

  ```rust
  use std::ffi::c_void;

  type HookFn = unsafe extern "C" fn(*const c_void, *mut c_void, *mut c_void) -> *mut c_void;

  unsafe fn hook_if_found(
      interceptor_hook: HookFn,
      interceptor: *const c_void,
      target: *mut c_void,
      hook: *mut c_void,
  ) -> Option<*mut c_void> {
      if target.is_null() {
          return None; // Method was not found, so do not call interceptor_hook.
      }
      let trampoline = interceptor_hook(interceptor, target, hook);
      if trampoline.is_null() {
          None
      } else {
          Some(trampoline)
      }
  }
  ```

### Running Java/Kotlin DEX code on Android

A **DEX** file contains Dalvik bytecode executable by Android's ART runtime. On Android 8.0 (API 26) or newer, Hachimi loads raw `.dex` bytes from memory using `dalvik.system.InMemoryDexClassLoader` attached to the active `Activity`'s `ClassLoader`. No temporary files are written to disk.

#### Capabilities and limits

Use the DEX bridge for Java-only Android framework APIs that have no native C equivalent. For performance-sensitive or per-frame work, prefer Rust `std` or Android NDK C APIs instead.

| Aspect | Behavior |
| :--- | :--- |
| Parent `ClassLoader` | Inherits the active `Activity`'s `ClassLoader`. Your classes can access Android SDK classes and Unity's `UnityPlayer` class. |
| Multiple classes in one `.dex` | `android_dex_load` resolves one entry-point class, but that class can instantiate any other helper classes, inner classes, or `Runnable` types bundled in the same `.dex`. |
| Persistent Java state | Hachimi keeps global JNI references to both the `ClassLoader` and the loaded `Class` until `android_dex_unload` is called. Static Java fields stay alive between calls. |
| Supported signatures | Only `static` methods with zero arguments (`android_dex_call_static_noargs`) or one `String` argument (`android_dex_call_static_string`). |
| Return values | Discarded. Both call functions return `true` if the JNI call completed without throwing, or `false` on error. |
| Passing multiple fields | Encode a JSON string in Rust and parse it in Java with Android's built-in `org.json.JSONObject`. |
| Threading | Hachimi attaches the calling native thread to the `JavaVM` automatically. GUI callbacks run on the render thread, so post Android UI calls (such as `Toast`, `AlertDialog`, or `ClipboardManager`) onto `Looper.getMainLooper()`. |
| Exception handling | Uncaught Java exceptions do not crash the game. Hachimi logs the stack trace to logcat (`dex_bridge: JNI exception during ...`), clears the exception, and returns `false`. |
| Windows behavior | Compiled as stubs. `android_dex_load` returns `0` and the other three DEX functions return `false`. |

#### 1. Write a Java bridge class

Your entry-point class must expose `public static` methods. Retrieve an Android `Context` from `android.app.ActivityThread.currentApplication()` (or the Unity `Activity` from `com.unity3d.player.UnityPlayer.currentActivity`), and post UI operations onto the main `Looper`.

```java
package dev.hachimi;

import android.app.Application;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.Intent;
import android.net.Uri;
import android.os.Handler;
import android.os.Looper;
import android.util.Log;
import android.widget.Toast;
import java.lang.reflect.Method;
import org.json.JSONObject;

public class DexBridge {
    private static final String TAG = "HachimiDexBridge";
    private static final Handler MAIN = new Handler(Looper.getMainLooper());
    private static boolean toastEnabled = true;

    private static Context appContext() {
        try {
            Class<?> at = Class.forName("android.app.ActivityThread");
            Method m = at.getMethod("currentApplication");
            return (Application) m.invoke(null);
        } catch (Throwable t) {
            Log.w(TAG, "Failed to resolve Application context", t);
            return null;
        }
    }

    public static void showToast(final String message) {
        if (!toastEnabled) {
            return;
        }
        final Context ctx = appContext();
        if (ctx == null) {
            return;
        }
        MAIN.post(new Runnable() {
            @Override
            public void run() {
                Toast.makeText(ctx, message, Toast.LENGTH_SHORT).show();
            }
        });
    }

    public static void copyToClipboard(final String text) {
        final Context ctx = appContext();
        if (ctx == null) {
            return;
        }
        MAIN.post(new Runnable() {
            @Override
            public void run() {
                ClipboardManager cm =
                    (ClipboardManager) ctx.getSystemService(Context.CLIPBOARD_SERVICE);
                if (cm != null) {
                    cm.setPrimaryClip(ClipData.newPlainText("Hachimi", text));
                }
            }
        });
    }

    public static void openUrl(final String url) {
        final Context ctx = appContext();
        if (ctx == null) {
            return;
        }
        MAIN.post(new Runnable() {
            @Override
            public void run() {
                Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(url));
                intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                ctx.startActivity(intent);
            }
        });
    }

    // Pass multiple values across the single-String boundary using org.json.JSONObject.
    public static void applyConfigJson(String json) {
        try {
            JSONObject obj = new JSONObject(json);
            toastEnabled = obj.optBoolean("toast_enabled", true);
            String greeting = obj.optString("greeting", "");
            if (!greeting.isEmpty()) {
                showToast(greeting);
            }
        } catch (Throwable t) {
            Log.w(TAG, "Invalid config JSON", t);
        }
    }

    public static void shutdown() {
        MAIN.removeCallbacksAndMessages(null);
        Log.i(TAG, "DexBridge shut down");
    }
}
```

#### 2. Compile to `.dex` with `javac` and `d8`

Android does not run `.java` source files or standard desktop `.class` files directly. You convert your Java source into a `.dex` file in three steps:

1. `javac` compiles `.java` source files into JVM `.class` bytecode.
1. `jar` packages all `.class` files (including inner classes like `DexBridge$1.class` created for `new Runnable()`) into one `.jar` archive.
1. `d8` converts that `.jar` into Android Dalvik bytecode (`classes.dex`).

##### Install JDK 17 or newer

You need a Java Development Kit (JDK) for `javac`, `jar`, and `javap`.

**Windows:**

1. Download the `.msi` installer for **Temurin 21 (LTS)** or **Temurin 17 (LTS)** from [Adoptium](https://adoptium.net/), or install it in PowerShell:

   ```powershell
   winget install EclipseAdoptium.Temurin.21.JDK
   ```

1. If you use the `.msi` installer, enable **Add to PATH** and **Set `JAVA_HOME` variable**.
1. Close and reopen PowerShell, then verify the install:

   ```powershell
   javac -version
   ```

**Linux:**

Install OpenJDK 21 (or 17) with your distribution's package manager:

- **Ubuntu / Debian:** `sudo apt update && sudo apt install openjdk-21-jdk`
- **Arch Linux:** `sudo pacman -S jdk21-openjdk`
- **Fedora:** `sudo dnf install java-21-openjdk-devel`

Verify the install in a terminal:

```bash
javac -version
```

##### Install the Android SDK with Android Studio

Android Studio installs and updates `android.jar` and `d8` through a graphical SDK Manager.

1. Download and install [Android Studio](https://developer.android.com/studio) for Windows or Linux.
1. Launch Android Studio and finish the first-time setup wizard using the **Standard** install type. This downloads the Android SDK and default Build-Tools.
1. Open the SDK Manager (**More Actions** > **SDK Manager** on the welcome screen, or **Settings** > **Languages & Frameworks** > **Android SDK** inside a project).
1. Note the **Android SDK Location** at the top of the window (`%LOCALAPPDATA%\Android\Sdk` on Windows, `~/Android/Sdk` on Linux).
1. In the **SDK Platforms** tab, check **Android 14.0 ("UpsideDownCake", API 34)**. This provides `platforms/android-34/android.jar`.
1. In the **SDK Tools** tab, check **Android SDK Build-Tools** (for `d8`) and **NDK (Side by side)** (for compiling native Android `.so` plugins). Enable **Show Package Details** at the bottom right if you want to select a specific version such as `34.0.0`.
1. Click **Apply** and wait for the download to finish.

##### Place your Java file in the matching package folder

Because `DexBridge.java` starts with `package dev.hachimi;`, save it at `java/dev/hachimi/DexBridge.java` inside your plugin repository:

```text
hachimi_myplugin/
  Cargo.toml
  src/lib.rs
  java/dev/hachimi/DexBridge.java
  assets/                          (copy classes.dex here)
```

##### Build on Linux (bash)

Check your installed Build-Tools folder name with `ls ~/Android/Sdk/build-tools`, then run these steps from your plugin root:

```bash
ANDROID_HOME="${ANDROID_HOME:-$HOME/Android/Sdk}"
ANDROID_JAR="$ANDROID_HOME/platforms/android-34/android.jar"
D8="$ANDROID_HOME/build-tools/34.0.0/d8"

# 1. Create clean build folders inside Cargo's gitignored target/ directory.
rm -rf target/dex
mkdir -p target/dex/classes target/dex/out assets

# 2. Compile Java source to Java 8 .class files using android.jar for Android SDK types.
javac -source 1.8 -target 1.8 \
    -classpath "$ANDROID_JAR" \
    -d target/dex/classes \
    java/dev/hachimi/*.java

# 3. Bundle every compiled .class file (including anonymous Runnable classes) into one JAR.
jar cf target/dex/classes.jar -C target/dex/classes .

# 4. Translate the JAR into classes.dex targeting Android 8.0 (API 26) or newer.
"$D8" --min-api 26 \
    --lib "$ANDROID_JAR" \
    --output target/dex/out \
    target/dex/classes.jar

# 5. Copy the resulting DEX file where Rust can embed it with include_bytes!.
cp target/dex/out/classes.dex assets/dex_bridge.dex
```

##### Build on Windows (PowerShell)

Check your installed Build-Tools folder name with `Get-ChildItem "$env:LOCALAPPDATA\Android\Sdk\build-tools"`, then run these steps from your plugin root:

```powershell
$Sdk = "$env:LOCALAPPDATA\Android\Sdk"
$AndroidJar = "$Sdk\platforms\android-34\android.jar"
$D8 = "$Sdk\build-tools\34.0.0\d8.bat"

Remove-Item -Recurse -Force -ErrorAction SilentlyContinue target\dex
New-Item -ItemType Directory -Force target\dex\classes, target\dex\out, assets | Out-Null

javac -source 1.8 -target 1.8 `
    -classpath "$AndroidJar" `
    -d target\dex\classes `
    java\dev\hachimi\*.java

jar cf target\dex\classes.jar -C target\dex\classes .

& "$D8" --min-api 26 `
    --lib "$AndroidJar" `
    --output target\dex\out `
    target\dex\classes.jar

Copy-Item target\dex\out\classes.dex assets\dex_bridge.dex
```

::: tip Why `--min-api 26` and `-source 1.8 -target 1.8`
Hachimi uses `InMemoryDexClassLoader`, which Android added in API 26 (Android 8.0). Compiling to Java 8 bytecode (`1.8`) and passing `--min-api 26` lets `d8` emit valid Dalvik bytecode without extra desugaring issues.
:::

#### How JNI method descriptors (`sig`) work

Java lets a class define multiple methods with the same name and different parameter types (overloading). To pick the right overload, the Java Native Interface (JNI) asks for both the method name (`method`) and a compact type code called a **method descriptor** (`sig`).

Every method descriptor has two parts with no spaces and no commas:

```text
(<parameter types>)<return type>
```

For example, look at `public static void showToast(String message)`:

- `(` opens the parameter list.
- `Ljava/lang/String;` is the single parameter (`java.lang.String`).
- `)` closes the parameter list.
- `V` is the return type (`void`).

Put together, the descriptor is `"(Ljava/lang/String;)V"`. Even though Hachimi discards Java return values, JNI checks the full string when searching for the method. If your Java method returns `int` instead of `void`, `sig` must end in `I`, not `V`, or JNI fails with `NoSuchMethodError`.

##### Complete JNI type descriptor table

Every Java type maps to a short code. Object types start with `L`, replace dots `.` with slashes `/`, and end with `;`. Inner classes separate the outer and inner names with `$`. Array types add one `[` per dimension before the element code.

| Code | Java type | Why this letter | Example Java method | Resulting `sig` |
| :--- | :--- | :--- | :--- | :--- |
| `V` | `void` | Return type only | `static void shutdown()` | `"()V"` |
| `Z` | `boolean` | `B` is taken by `byte` | `static boolean isReady()` | `"()Z"` |
| `B` | `byte` | 8-bit signed integer | `static byte getFlags()` | `"()B"` |
| `C` | `char` | 16-bit UTF-16 character | `static char getSeparator()` | `"()C"` |
| `S` | `short` | 16-bit signed integer | `static short getPort()` | `"()S"` |
| `I` | `int` | 32-bit signed integer | `static int parseCount(String s)` | `"(Ljava/lang/String;)I"` |
| `J` | `long` | `L` is taken by objects | `static long getTimestamp()` | `"()J"` |
| `F` | `float` | 32-bit floating point | `static float getScale()` | `"()F"` |
| `D` | `double` | 64-bit floating point | `static double getVolume()` | `"()D"` |
| `Lpkg/Class;` | Class or interface | Full name with `/` and trailing `;` | `static String formatTag(String s)` | `"(Ljava/lang/String;)Ljava/lang/String;"` |
| `Lpkg/Out$In;` | Inner class | `$` joins outer and inner class | `static Build.VERSION getSdk()` | `"()Landroid/os/Build$VERSION;"` |
| `[T` | 1D array of `T` | Prefix `[` before any code above | `static byte[] getBytes()` | `"()[B"` |
| `[Lpkg/Class;` | Array of objects | Prefix `[` before `L...;` | `static String[] splitLines(String s)` | `"(Ljava/lang/String;)[Ljava/lang/String;"` |

##### Which `sig` strings work with Hachimi

Hachimi exposes two call helpers, so only two parameter lists are valid:

- [`android_dex_call_static_noargs`](#androiddexcallstaticnoargs) passes zero arguments, so `sig` always starts with `()` followed by the Java return type code (such as `"()V"` or `"()Z"`).
- [`android_dex_call_static_string`](#androiddexcallstaticstring) passes one `String` argument, so `sig` always starts with `(Ljava/lang/String;)` followed by the Java return type code (such as `"(Ljava/lang/String;)V"` or `"(Ljava/lang/String;)I"`).

Class names passed to [`android_dex_load`](#androiddexload) still use normal Java dots (`"dev.hachimi.DexBridge"`). Only `sig` uses slashes and `L...;`.

```rust
use std::ffi::c_char;

struct DexCallApi {
    call_noargs: unsafe extern "C" fn(u64, *const c_char, *const c_char) -> bool,
    call_string:
        unsafe extern "C" fn(u64, *const c_char, *const c_char, *const c_char) -> bool,
}

#[cfg(target_os = "android")]
unsafe fn call_descriptor_examples(api: &DexCallApi, handle: u64) {
    // static void shutdown() -> ()V
    (api.call_noargs)(handle, c"shutdown".as_ptr(), c"()V".as_ptr());

    // static boolean isReady() -> ()Z
    (api.call_noargs)(handle, c"isReady".as_ptr(), c"()Z".as_ptr());

    // static void showToast(String) -> (Ljava/lang/String;)V
    (api.call_string)(
        handle,
        c"showToast".as_ptr(),
        c"(Ljava/lang/String;)V".as_ptr(),
        c"Saved".as_ptr(),
    );

    // static int parseCount(String) -> (Ljava/lang/String;)I
    (api.call_string)(
        handle,
        c"parseCount".as_ptr(),
        c"(Ljava/lang/String;)I".as_ptr(),
        c"42".as_ptr(),
    );

    // static String formatTag(String) -> (Ljava/lang/String;)Ljava/lang/String;
    (api.call_string)(
        handle,
        c"formatTag".as_ptr(),
        c"(Ljava/lang/String;)Ljava/lang/String;".as_ptr(),
        c"v3".as_ptr(),
    );
}
```

##### Verify descriptors automatically with `javap -s`

You do not need to memorize codes by hand. Run `javap -s` on any compiled `.class` file to print the exact descriptor JNI expects:

```bash
javap -s -cp target/dex/classes dev.hachimi.DexBridge
```

Sample output (copy the text after `descriptor:` straight into `sig`):

```text
public class dev.hachimi.DexBridge {
  public static void showToast(java.lang.String);
    descriptor: (Ljava/lang/String;)V

  public static void applyConfigJson(java.lang.String);
    descriptor: (Ljava/lang/String;)V

  public static void shutdown();
    descriptor: ()V
}
```

#### 3. Wrap and invoke the DEX bridge from Rust

Store the returned handle in an `AtomicU64` (`0` means unloaded) and gate Android calls behind `#[cfg(target_os = "android")]`. In your plugin crate, embed the compiled file with `const DEX_BYTES: &[u8] = include_bytes!("../assets/dex_bridge.dex");` and pass `DEX_BYTES` to `init_dex_bridge` during `hachimi_init_v3`.

```rust
use std::{
    ffi::{c_char, c_void, CStr},
    mem,
};
#[cfg(target_os = "android")]
use std::{
    ffi::CString,
    sync::atomic::{AtomicU64, Ordering},
};

type HachimiGetApiFn = extern "C" fn(name: *const c_char) -> *mut c_void;

struct DexApi {
    load: unsafe extern "C" fn(*const u8, usize, *const c_char) -> u64,
    unload: unsafe extern "C" fn(u64) -> bool,
    call_noargs: unsafe extern "C" fn(u64, *const c_char, *const c_char) -> bool,
    call_string:
        unsafe extern "C" fn(u64, *const c_char, *const c_char, *const c_char) -> bool,
}

unsafe fn lookup<T: Copy>(get_api: HachimiGetApiFn, name: &CStr) -> Option<T> {
    let ptr = get_api(name.as_ptr());
    if ptr.is_null() {
        return None;
    }
    Some(mem::transmute_copy(&ptr))
}

// Call during `hachimi_init_v3` to populate `DexApi`.
unsafe fn resolve_dex_api(get_api: HachimiGetApiFn) -> Option<DexApi> {
    Some(DexApi {
        load: lookup(get_api, c"android_dex_load")?,
        unload: lookup(get_api, c"android_dex_unload")?,
        call_noargs: lookup(get_api, c"android_dex_call_static_noargs")?,
        call_string: lookup(get_api, c"android_dex_call_static_string")?,
    })
}

#[cfg(target_os = "android")]
static DEX_HANDLE: AtomicU64 = AtomicU64::new(0);

#[cfg(target_os = "android")]
unsafe fn init_dex_bridge(api: &DexApi, dex_bytes: &[u8]) -> bool {
    let handle = (api.load)(
        dex_bytes.as_ptr(),
        dex_bytes.len(),
        c"dev.hachimi.DexBridge".as_ptr(),
    );
    if handle == 0 {
        return false;
    }

    DEX_HANDLE.store(handle, Ordering::Release);
    true
}

#[cfg(target_os = "android")]
unsafe fn show_android_toast(api: &DexApi, message: &str) -> bool {
    let handle = DEX_HANDLE.load(Ordering::Acquire);
    if handle == 0 {
        return false;
    }

    let Ok(msg_cstr) = CString::new(message) else {
        return false;
    };
    (api.call_string)(
        handle,
        c"showToast".as_ptr(),
        c"(Ljava/lang/String;)V".as_ptr(),
        msg_cstr.as_ptr(),
    )
}

#[cfg(target_os = "android")]
unsafe fn apply_dex_config(api: &DexApi, toast_enabled: bool, greeting: &str) -> bool {
    let handle = DEX_HANDLE.load(Ordering::Acquire);
    if handle == 0 {
        return false;
    }

    // For untrusted text, serialize with `serde_json::json!({ "toast_enabled": toast_enabled, "greeting": greeting }).to_string()`.
    let payload = format!(
        r#"{{"toast_enabled":{toast_enabled},"greeting":"{greeting}"}}"#
    );
    let Ok(json_cstr) = CString::new(payload) else {
        return false;
    };
    (api.call_string)(
        handle,
        c"applyConfigJson".as_ptr(),
        c"(Ljava/lang/String;)V".as_ptr(),
        json_cstr.as_ptr(),
    )
}

#[cfg(target_os = "android")]
unsafe fn shutdown_dex_bridge(api: &DexApi) {
    let handle = DEX_HANDLE.swap(0, Ordering::AcqRel);
    if handle == 0 {
        return;
    }

    (api.call_noargs)(handle, c"shutdown".as_ptr(), c"()V".as_ptr());
    (api.unload)(handle);
}
```

#### Debugging DEX calls on Android

Inspect `adb logcat` for `dex_bridge` warnings when a DEX call returns `0` or `false`:

```bash
adb logcat | grep -E "dex_bridge|HachimiDexBridge"
```

- **`dex_bridge: no Activity found`:** `android_dex_load` ran before an Android `Activity` existed. Call `android_dex_load` inside `hachimi_init_v3` or later (such as when a menu button is clicked), not during early library load.

  ```text
  W dex_bridge: no Activity found
  # Fix: move `init_dex_bridge(...)` into `hachimi_init_v3` or a GUI button callback.
  ```

- **`dex_bridge: call_static_* failed`:** Followed by a Java stack trace pointing to a lookup or runtime failure. Check the method name, `static` modifier, JNI descriptor slashes, and main-thread posting:

  ```text
  W dex_bridge: call_static_string failed (showToast (Ljava.lang.String;)V)
  # Fix: use slashes inside `sig`, not dots -> "(Ljava/lang/String;)V"
  ```

---

## Troubleshooting

**Plugin `.so` is ignored on Android**

1. If `load_libraries` in `config.json` is empty, rename the file to match `libhachimi_*.so` (for example `libhachimi_myplugin.so`).
1. Export `hachimi_init_v3` with `#[no_mangle] pub extern "C"`. If no init symbol is found, Hachimi logs `Library loaded but missing hachimi_init` and calls `dlclose`.

**`get_api(c"gui_ui_slider_f32".as_ptr())` returns `null`**
Either the host build predates that symbol, or the symbol name has a typo. Wrap optional symbols in `Option` (see [Migrating from API v2 to v3](#before-and-after)) instead of failing `hachimi_init_v3`.

**Second `interceptor_hook` call does not hook the second game method**
Hachimi identifies hooks by your function's address (`hook_addr`), so reusing one skips the second method. Write a separate `extern "C"` hook function for each target (see [Hooking an IL2CPP method](#complete-two-hook-example-modify-skip-override-return-unhook)).

**`gui_ui_text_edit_singleline` loses focus or ignores external buffer edits**
Store the buffer in a `static` or heap `userdata` struct so `buffer as usize` stays fixed. See [Store text-input buffers outside local variables](#4-store-text-input-buffers-outside-local-variables). Avoid editing `buffer` externally after frame 1.

**`gui_ui_combo_menu` search box clears after every keypress**
Pass a persistent writable UTF-8 byte buffer as `search_term` with `search_term_len > 0` instead of `null` (see [`gui_ui_combo_menu`](#guiuicombomenu)).

**`hachimi_register_on_game_initialized` callback never runs**
`GameSystem::on_game_initialized()` already ran before `hachimi_init_v3`. Install your initial IL2CPP hooks directly inside `hachimi_init_v3` (see [Startup order](#startup-order)).

**Random crashes after formatting strings for `log` or `gui_show_notification`**
Do not pass `CString::new(...).unwrap().as_ptr()` as a temporary expression. Bind the `CString` to a local variable first (see [Keep formatted strings alive until the call finishes](#1-keep-formatted-strings-alive-until-the-call-finishes)).

**`hachimi_register_present_callback` returns `false` on Android**
Present callbacks hook Windows DirectX 11 `IDXGISwapChain::Present` and are compiled out on Android. Guard Windows code with `#[cfg(target_os = "windows")]` (see [Register lifecycle callbacks once](#6-register-lifecycle-callbacks-once-during-hachimiinitv3)).

---

## Migrating from API v2 to v3

Every v2 `Vtable` field name maps 1:1 to a `get_api` symbol string with the same C-ABI signature. Existing function call sites stay unchanged after updating initialization.

### Migration steps

1. **Switch the export to `hachimi_init_v3`.** Replace `hachimi_init(vtable: *const Vtable, version: i32)` with `hachimi_init_v3(get_api: HachimiGetApiFn, version: i32)` and check `version < 3`. If both exports exist in the same plugin, Hachimi calls `hachimi_init_v3` and ignores `hachimi_init`.
1. **Remove `struct Vtable`.** Replace the 66-field `#[repr(C)]` struct with a private struct holding only the function pointers your plugin calls.
1. **Resolve symbols by name.** Pass each old `Vtable` field name as a C string to `get_api` (for example `c"interceptor_hook"`, `c"il2cpp_get_class"`, and `c"gui_register_menu_item"`).
1. **Replace `static mut` with `OnceLock`.** Storing resolved pointers in `OnceLock<Api>` prevents data races between the render thread and Unity threads.
1. **Wrap optional v3 symbols in `Option`.** `get_api` returns `null` for unknown names. Store newer functions as `Option<fn(...)>` and skip them if `None`.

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

---

## API reference

All **84** symbols below are resolved by exact name through `get_api` in `hachimi_init_v3`. Passing an unknown name returns `null`.

**How to read these entries:** In every example, `api` is a `'static` reference to your `Api` struct stored in `OnceLock` (from [Create your first plugin](#create-your-first-plugin)). `ui` is the pointer Hachimi passes to your GUI callback, and `state` is your plugin's own settings struct. Never pass a temporary stack pointer as `userdata` to callbacks that run on future frames (such as `gui_register_menu_item`, `gui_register_menu_section`, `gui_show_window`, or `hachimi_register_on_game_initialized`).

### Callback types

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

- `HachimiGetApiFn`: the lookup function Hachimi passes into `hachimi_init_v3`.
- `GuiMenuCallback`: runs when the user clicks a menu button registered with `gui_register_menu_item`.
- `GuiMenuSectionCallback`: runs every frame to draw widgets inside `gui_register_menu_section` or `gui_register_menu_section_with_icon`.
- `GuiUiCallback`: runs inside layout containers like `gui_ui_horizontal`, `gui_ui_vertical`, `gui_ui_grid`, `gui_ui_tabs`, and `gui_ui_scroll_area`.
- `GuiWindowCallback`: runs every frame to draw the scrollable body or footer of `gui_show_window`.
- `GuiWindowCloseCallback`: runs once to free `userdata` when a window closes (`gui_window_on_close`).
- `GameInitializedCallback`: runs when `GameSystem::InitializeGame` finishes (`hachimi_register_on_game_initialized`).
- `PresentCallback`: runs on every Windows DirectX `Present` frame (`hachimi_register_present_callback`).

---

### Core and instance

#### `hachimi_instance`

**Platform:** Windows, Android

Gets a pointer to Hachimi's main instance inside the running game. You pass this pointer to [`hachimi_get_interceptor`](#hachimigetinterceptor) before installing function hooks.

**Signature:**

```rust
unsafe extern "C" fn() -> *const c_void
```

**Parameters:** None.

**Returns:** A pointer (`*const c_void`) to Hachimi's active host instance. Treat it as a handle and do not dereference it directly.

**Example:**

```rust
// Step 1: get Hachimi's main instance.
let hachimi = unsafe { (api.hachimi_instance)() };
// Step 2: get the hook manager from it.
let _interceptor = unsafe { (api.hachimi_get_interceptor)(hachimi) };
```

---

#### `hachimi_get_interceptor`

**Platform:** Windows, Android

Gets Hachimi's hook manager (`Interceptor`) from the main Hachimi instance. Pass this handle to `interceptor_hook`, `interceptor_hook_vtable`, `interceptor_get_trampoline_addr`, and `interceptor_unhook`.

**Signature:**

```rust
unsafe extern "C" fn(this: *const c_void) -> *const c_void
```

**Parameters:**

- `this`: the Hachimi pointer returned by [`hachimi_instance`](#hachimiinstance).

**Returns:** A pointer (`*const c_void`) to Hachimi's hook manager.

**Safety:** `this` must be the non-null pointer returned by `hachimi_instance`.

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

---

### Lifecycle and paths

#### `hachimi_register_on_game_initialized`

**Platform:** Windows, Android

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

---

#### `hachimi_register_present_callback`

**Platform:** Windows only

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

---

#### `hachimi_get_base_dir`

**Platform:** Windows, Android

Gets the folder where Hachimi stores `config.json` and translation files. Save your own plugin's config file, cache, and logs inside this folder so paths work on any PC or Android device.

**Signature:**

```rust
unsafe extern "C" fn() -> *const c_char
```

**Parameters:** None.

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

---

#### `hachimi_get_data_path`

**Platform:** Windows, Android

Gets the folder where the game stores its own persistent files, such as `master/master.mdb`. Use this path for reading game files without hardcoding drive letters or Android package paths.

**Signature:**

```rust
unsafe extern "C" fn() -> *const c_char
```

**Parameters:** None.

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

---

### Logging

#### `log`

**Platform:** Windows, Android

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

---

### Interceptor (function hooking)

Hooking redirects a game function so your Rust function runs whenever the game calls it. Hachimi tracks each active hook by the address of your Rust hook function (**`hook_addr`**), not by `orig_addr`. Always write a separate Rust hook function for each game method you hook at the same time.

#### `interceptor_hook`

**Platform:** Windows, Android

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
- `orig_addr`: memory address of the game method you want to hook (from `il2cpp_get_method_addr` or `il2cpp_resolve_icall`).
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

---

#### `interceptor_hook_vtable`

**Platform:** Windows, Android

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

---

#### `interceptor_get_trampoline_addr`

**Platform:** Windows, Android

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
- `hook_addr`: your Rust hook function pointer (the exact same function passed to `interceptor_hook`).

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

---

#### `interceptor_unhook`

**Platform:** Windows, Android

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
- `hook_addr`: your Rust hook function pointer (the exact same function passed to `interceptor_hook`).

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

---

### IL2CPP runtime

Unity converts C# code into native code using **IL2CPP**, while keeping runtime lookup tables for assemblies (DLLs), classes, methods, and fields. Always check returned pointers for `null` before using them, and pass non-null `c"..."` strings for all name parameters.

#### Symbols, assemblies, and classes

##### `il2cpp_resolve_symbol`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_assembly_image`

**Platform:** Windows, Android

Opens one loaded C# DLL (called an assembly image in IL2CPP) so you can look up classes inside it. This is always Step 1 before calling `il2cpp_get_class`.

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

---

##### `il2cpp_get_class`

**Platform:** Windows, Android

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

---

##### `il2cpp_find_nested_class`

**Platform:** Windows, Android

Finds a nested class or enum declared inside another C# class (written as `OuterClass.InnerClass` in C#). Look up the outer class with `il2cpp_get_class` first, then pass it here.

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

---

#### Methods and overloads

##### `il2cpp_get_method`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_method_addr`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_method_cached`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_method_addr_cached`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_method_overload`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_method_overload_addr`

**Platform:** Windows, Android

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

---

##### `il2cpp_class_get_methods`

**Platform:** Windows, Android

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

---

##### `il2cpp_resolve_icall`

**Platform:** Windows, Android

Finds the native C++ address of a Unity engine internal call (icall), such as `Screen.get_width` or `Time.set_timeScale`. Use this instead of `il2cpp_get_method_addr` when hooking `UnityEngine.*` engine bindings.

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

---

#### Fields

##### `il2cpp_get_field_from_name`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_field_value`

**Platform:** Windows, Android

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

---

##### `il2cpp_set_field_value`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_static_field_value`

**Platform:** Windows, Android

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

---

##### `il2cpp_set_static_field_value`

**Platform:** Windows, Android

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

---

#### Objects, arrays, and singletons

##### `il2cpp_object_new`

**Platform:** Windows, Android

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

---

##### `il2cpp_runtime_object_init`

**Platform:** Windows, Android

Runs the default parameterless C# constructor (`.ctor()`) on an object you created with [`il2cpp_object_new`](#il2cppobjectnew).

**Signature:**

```rust
unsafe extern "C" fn(object: *mut c_void)
```

**Parameters:**

- `object`: the non-null object pointer returned by `il2cpp_object_new`.

**Returns:** Nothing (`()`).

**Example:**

```rust
let new_obj = unsafe { (api.il2cpp_object_new)(klass) };
if !new_obj.is_null() {
    unsafe { (api.il2cpp_runtime_object_init)(new_obj); }
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), c"Created and initialized object".as_ptr()); }
}
```

---

##### `il2cpp_unbox`

**Platform:** Windows, Android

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

---

##### `il2cpp_create_array`

**Platform:** Windows, Android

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

---

##### `il2cpp_get_singleton_like_instance`

**Platform:** Windows, Android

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

---

#### Strings

##### `il2cpp_string_new`

**Platform:** Windows, Android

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

---

##### `il2cpp_string_chars`

**Platform:** Windows, Android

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

---

##### `il2cpp_string_length`

**Platform:** Windows, Android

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

---

#### Threads

##### `il2cpp_get_main_thread`

**Platform:** Windows, Android

Gets the handle for Unity's main game thread. Pass this to [`il2cpp_schedule_on_thread`](#il2cppscheduleonthread) when a GUI button needs to run Unity APIs safely.

**Signature:**

```rust
unsafe extern "C" fn() -> *mut c_void
```

**Parameters:** None.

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

---

##### `il2cpp_get_attached_threads`

**Platform:** Windows, Android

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

---

##### `il2cpp_schedule_on_thread`

**Platform:** Windows, Android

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

---

### GUI: Menu registration, notifications, and dimensions

#### `gui_register_menu_item`

**Platform:** Windows, Android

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

---

#### `gui_register_menu_item_icon`

**Platform:** Windows, Android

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

- `label`: exact button text matching `gui_register_menu_item`.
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

---

#### `gui_register_menu_section`

**Platform:** Windows, Android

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

---

#### `gui_register_menu_section_with_icon`

**Platform:** Windows, Android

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

---

#### `gui_show_notification`

**Platform:** Windows, Android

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

---

#### `gui_get_menu_width`

**Platform:** Windows, Android

Checks how wide Hachimi's main side menu was on the previous frame (in logical screen points). Useful if you want to adjust layout spacing to match the menu width.

**Signature:**

```rust
unsafe extern "C" fn() -> f32
```

**Parameters:** None.

**Returns:** The menu width (`f32`). Returns `200.0` before the menu has rendered its first frame.

**Example:**

```rust
let width = unsafe { (api.gui_get_menu_width)() };
if let Ok(msg) = std::ffi::CString::new(format!("Menu width: {width:.0} pt")) {
    unsafe { (api.log)(3, c"MyPlugin".as_ptr(), msg.as_ptr()); }
}
```

---

#### `gui_set_menu_width`

**Platform:** Windows, Android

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

---

### GUI: Standalone windows

#### `gui_new_window_id`

**Platform:** Windows, Android

Generates a unique ID number (`0`, `1`, `2`, ...) for a floating window so your plugin's windows never clash with another plugin's windows.

**Signature:**

```rust
unsafe extern "C" fn() -> i32
```

**Parameters:** None.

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

---

#### `gui_show_window`

**Platform:** Windows, Android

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
- `userdata`: optional pointer passed to `contents_callback`, `bottom_callback`, and `gui_window_on_close`.

**Returns:** `true` when the window was queued to open, or `false` if `title` is `null` or invalid UTF-8.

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

---

#### `gui_window_on_close`

**Platform:** Windows, Android

Registers a cleanup function that runs once when window `id` closes (whether the user clicks `[X]`, you call `gui_close_window`, you replace the window, or the GUI shuts down). Use this to free heap `userdata` with `Box::from_raw`.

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

**Returns:** `true`. Call this before `gui_show_window` so cleanup is active from frame 1.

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

---

#### `gui_close_window`

**Platform:** Windows, Android

Closes the floating window with matching `id` on the next GUI frame. Hachimi automatically calls that window's `gui_window_on_close` callback after closing it.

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

---

### GUI: Text and display widgets

Every `gui_ui_*` function draws one widget inside a menu section, window, or layout callback using the `ui` pointer Hachimi passes to that callback. If `ui` is `null`, these functions return `false` safely.

#### `gui_ui_heading`

**Platform:** Windows, Android

Draws a large bold title to separate sections inside your menu or window.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: title text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

**Example:**

```rust
unsafe {
    (api.gui_ui_heading)(ui, c"Overlay Settings".as_ptr());
    (api.gui_ui_label)(ui, c"Adjust visibility below.".as_ptr());
}
```

---

#### `gui_ui_label`

**Platform:** Windows, Android

Draws normal body text inside your menu or window.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

**Example:**

```rust
unsafe { (api.gui_ui_label)(ui, c"Status: connected".as_ptr()); }
```

---

#### `gui_ui_small`

**Platform:** Windows, Android

Draws smaller secondary text, ideal for hints, footnotes, or timestamps under a control.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, text: *const c_char) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `text`: text to display (`null` draws an empty line).

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

**Example:**

```rust
unsafe {
    (api.gui_ui_label)(ui, c"Auto-save enabled".as_ptr());
    (api.gui_ui_small)(ui, c"Saved 1 second ago".as_ptr());
}
```

---

#### `gui_ui_colored_label`

**Platform:** Windows, Android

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

**Example:**

```rust
unsafe {
    if state.is_ready {
        (api.gui_ui_colored_label)(ui, 80, 220, 120, 255, c"Hook active".as_ptr());
    } else {
        (api.gui_ui_colored_label)(ui, 230, 90, 90, 255, c"Hook paused".as_ptr());
    }
}
```

---

#### `gui_ui_separator`

**Platform:** Windows, Android

Draws a thin dividing line between groups of widgets (horizontal in vertical menus, vertical inside horizontal rows).

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.

**Returns:** `true` when drawn, or `false` if `ui` is `null`.

**Example:**

```rust
unsafe {
    (api.gui_ui_label)(ui, c"General".as_ptr());
    (api.gui_ui_separator)(ui);
    (api.gui_ui_label)(ui, c"Advanced".as_ptr());
}
```

---

#### `gui_ui_progress_bar`

**Platform:** Windows, Android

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

---

#### `gui_ui_image`

**Platform:** Windows, Android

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

---

### GUI: Input and control widgets

#### `gui_ui_button`

**Platform:** Windows, Android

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

---

#### `gui_ui_small_button`

**Platform:** Windows, Android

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

---

#### `gui_ui_checkbox`

**Platform:** Windows, Android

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

---

#### `gui_ui_text_edit_singleline`

**Platform:** Windows, Android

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

---

#### `gui_ui_combo_menu`

**Platform:** Windows, Android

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

---

#### `gui_ui_slider_u32`

**Platform:** Windows, Android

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

---

#### `gui_ui_slider_i32`

**Platform:** Windows, Android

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

---

#### `gui_ui_slider_f32`

**Platform:** Windows, Android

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

---

#### `gui_ui_drag_value_i32`

**Platform:** Windows, Android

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

---

#### `gui_ui_drag_value_f32`

**Platform:** Windows, Android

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

---

#### `gui_ui_color_edit`

**Platform:** Windows, Android

Draws a full-width two-column row with a label on the left and a clickable color picker swatch on the right. Do not put this inside `gui_ui_horizontal` because it manages its own row.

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

---

#### `gui_ui_tabs`

**Platform:** Windows, Android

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

---

### GUI: Layouts and containers

Layout functions group child widgets inside a C callback (`GuiUiCallback`). Pass your `Api` or state struct through `userdata` so the child callback can draw widgets using the inner `ui` pointer.

#### `gui_ui_horizontal`

**Platform:** Windows, Android

Places widgets drawn inside `callback` side by side on a single row instead of stacking them vertically (ideal for footer buttons like **Apply** and **Cancel**).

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

---

#### `gui_ui_horizontal_wrapped`

**Platform:** Windows, Android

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

---

#### `gui_ui_vertical`

**Platform:** Windows, Android

Stacks widgets drawn inside `callback` top to bottom in one column. Useful when you want a mini vertical stack inside a `gui_ui_horizontal` row.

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

---

#### `gui_ui_grid`

**Platform:** Windows, Android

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
- `callback`: function (`Some(draw_grid)`) that draws cells and calls `gui_ui_end_row` after each row.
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

---

#### `gui_ui_end_row`

**Platform:** Windows, Android

Moves to the next row inside a [`gui_ui_grid`](#guiuigrid) callback so the next widget starts back in the first column.

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void) -> bool
```

**Parameters:**

- `ui`: the grid `ui` pointer inside your `gui_ui_grid` callback.

**Returns:** `true` when applied, or `false` if `ui` is `null`.

**Example:**

```rust
// Call after drawing all columns of one row inside `gui_ui_grid`.
unsafe {
    (api.gui_ui_label)(ui, c"Version".as_ptr());
    (api.gui_ui_label)(ui, c"v3".as_ptr());
    (api.gui_ui_end_row)(ui);
}
```

---

#### `gui_ui_group`

**Platform:** Windows, Android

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

---

#### `gui_ui_scroll_area`

**Platform:** Windows, Android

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

---

#### `gui_ui_collapsing_header`

**Platform:** Windows, Android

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

---

#### `gui_ui_enabled`

**Platform:** Windows, Android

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

---

#### `gui_ui_with_layout`

**Platform:** Windows, Android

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

---

#### `gui_ui_add_space`

**Platform:** Windows, Android

Adds blank breathing room between widgets (vertical gap inside a column, horizontal gap inside a row).

**Signature:**

```rust
unsafe extern "C" fn(ui: *mut c_void, amount: f32) -> bool
```

**Parameters:**

- `ui`: the `ui` pointer passed into your GUI callback.
- `amount`: gap size in logical points (must be `>= 0.0` and finite, such as `8.0`).

**Returns:** `true` when added, or `false` if `ui` is `null` or `amount` is negative or non-finite.

**Example:**

```rust
unsafe {
    (api.gui_ui_label)(ui, c"First group".as_ptr());
    (api.gui_ui_add_space)(ui, 12.0);
    (api.gui_ui_label)(ui, c"Second group".as_ptr());
}
```

---

### Android DEX bridge

**Android only.** Use these four functions when your Android plugin needs Java-only Android APIs (such as Android `Toast`, clipboard, or opening URLs). On Windows, `android_dex_load` returns `0` and the other three functions return `false`.

#### `android_dex_load`

**Platform:** Android only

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

---

#### `android_dex_unload`

**Platform:** Android only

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

---

#### `android_dex_call_static_noargs`

**Platform:** Android only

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

---

#### `android_dex_call_static_string`

**Platform:** Android only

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
