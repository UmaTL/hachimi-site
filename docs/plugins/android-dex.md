# Android DEX bridge

A **DEX** file contains Dalvik bytecode executable by Android's ART runtime. On Android 8.0 (API 26) or newer, Hachimi loads raw `.dex` bytes from memory using `dalvik.system.InMemoryDexClassLoader` attached to the active `Activity`'s `ClassLoader`. No temporary files are written to disk.

## Constraints and behavior

Use the DEX bridge for Java-only Android framework APIs that have no native C equivalent. For performance-sensitive or per-frame work, prefer Rust `std` or Android NDK C APIs instead.

| Aspect | Behavior |
| :--- | :--- |
| Parent `ClassLoader` | Inherits the active `Activity`'s `ClassLoader`. Your classes can access Android SDK classes and Unity's `UnityPlayer` class. |
| Multiple classes in one `.dex` | [`android_dex_load`](api-reference#androiddexload) resolves one entry-point class, but that class can instantiate any other helper classes, inner classes, or `Runnable` types bundled in the same `.dex`. |
| Persistent Java state | Hachimi keeps global JNI references to both the `ClassLoader` and the loaded `Class` until [`android_dex_unload`](api-reference#androiddexunload) is called. Static Java fields stay alive between calls. |
| Supported signatures | Only `static` methods with zero arguments ([`android_dex_call_static_noargs`](api-reference#androiddexcallstaticnoargs)) or one `String` argument ([`android_dex_call_static_string`](api-reference#androiddexcallstaticstring)). |
| Return values | Discarded. Both call functions return `true` if the JNI call completed without throwing, or `false` on error. |
| Passing multiple fields | Encode a JSON string in Rust and parse it in Java with Android's built-in `org.json.JSONObject`. |
| Threading | Hachimi attaches the calling native thread to the `JavaVM` automatically. GUI callbacks run on the render thread, so post Android UI calls (such as `Toast`, `AlertDialog`, or `ClipboardManager`) onto `Looper.getMainLooper()`. |
| Exception handling | Uncaught Java exceptions do not crash the game. Hachimi logs the stack trace to logcat (`dex_bridge: JNI exception during ...`), clears the exception, and returns `false`. |
| Windows behavior | Compiled as stubs. [`android_dex_load`](api-reference#androiddexload) returns `0` and the other three DEX functions return `false`. |

## 1. Write a Java bridge class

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

## 2. Compile to `.dex` with `javac` and `d8`

Android does not run `.java` source files or standard desktop `.class` files directly. You convert your Java source into a `.dex` file in three steps:

1. `javac` compiles `.java` source files into JVM `.class` bytecode.
1. `jar` packages all `.class` files (including inner classes like `DexBridge$1.class` created for `new Runnable()`) into one `.jar` archive.
1. `d8` converts that `.jar` into Android Dalvik bytecode (`classes.dex`).

### Install JDK 17 or newer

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

### Install the Android SDK with Android Studio

Android Studio installs and updates `android.jar` and `d8` through a graphical SDK Manager.

1. Download and install [Android Studio](https://developer.android.com/studio) for Windows or Linux.
1. Launch Android Studio and finish the first-time setup wizard using the **Standard** install type. This downloads the Android SDK and default Build-Tools.
1. Open the SDK Manager (**More Actions** > **SDK Manager** on the welcome screen, or **Settings** > **Languages & Frameworks** > **Android SDK** inside a project).
1. Note the **Android SDK Location** at the top of the window (`%LOCALAPPDATA%\Android\Sdk` on Windows, `~/Android/Sdk` on Linux).
1. In the **SDK Platforms** tab, check **Android 14.0 ("UpsideDownCake", API 34)**. This provides `platforms/android-34/android.jar`.
1. In the **SDK Tools** tab, check **Android SDK Build-Tools** (for `d8`) and **NDK (Side by side)** (for compiling native Android `.so` plugins). Enable **Show Package Details** at the bottom right if you want to select a specific version such as `34.0.0`.
1. Click **Apply** and wait for the download to finish.

### Place your Java file in the matching package folder

Because `DexBridge.java` starts with `package dev.hachimi;`, save it at `java/dev/hachimi/DexBridge.java` inside your plugin repository:

```text
hachimi_myplugin/
  Cargo.toml
  src/lib.rs
  java/dev/hachimi/DexBridge.java
  assets/                          (copy classes.dex here)
```

### Build on Linux (bash)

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

### Build on Windows (PowerShell)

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

## JNI method descriptors (`sig`)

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

### JNI type descriptors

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

### Supported signatures

Hachimi exposes two call helpers, so only two parameter lists are valid:

- [`android_dex_call_static_noargs`](api-reference#androiddexcallstaticnoargs) passes zero arguments, so `sig` always starts with `()` followed by the Java return type code (such as `"()V"` or `"()Z"`).
- [`android_dex_call_static_string`](api-reference#androiddexcallstaticstring) passes one `String` argument, so `sig` always starts with `(Ljava/lang/String;)` followed by the Java return type code (such as `"(Ljava/lang/String;)V"` or `"(Ljava/lang/String;)I"`).

Class names passed to [`android_dex_load`](api-reference#androiddexload) still use normal Java dots (`"dev.hachimi.DexBridge"`). Only `sig` uses slashes and `L...;`.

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

### Checking descriptors with `javap`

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

## 3. Wrap and invoke the DEX bridge from Rust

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

## Debugging with logcat

Inspect `adb logcat` for `dex_bridge` warnings when a DEX call returns `0` or `false`:

```bash
adb logcat | grep -E "dex_bridge|HachimiDexBridge"
```

- **`dex_bridge: no Activity found`:** [`android_dex_load`](api-reference#androiddexload) ran before an Android `Activity` existed. Call [`android_dex_load`](api-reference#androiddexload) inside `hachimi_init_v3` or later (such as when a menu button is clicked), not during early library load.

  ```text
  W dex_bridge: no Activity found
  # Fix: move `init_dex_bridge(...)` into `hachimi_init_v3` or a GUI button callback.
  ```

- **`dex_bridge: call_static_* failed`:** Followed by a Java stack trace pointing to a lookup or runtime failure. Check the method name, `static` modifier, JNI descriptor slashes, and main-thread posting:

  ```text
  W dex_bridge: call_static_string failed (showToast (Ljava.lang.String;)V)
  # Fix: use slashes inside `sig`, not dots -> "(Ljava/lang/String;)V"
  ```
