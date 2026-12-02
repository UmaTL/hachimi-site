# IL2CPP and hooking

Inspect live Unity and game objects, read and write C# fields and strings, and hook IL2CPP methods or Unity engine icalls on Umamusume JP (`Unity 2022.3.62f2`). See [Plugin development](development) for project setup and [API reference](api-reference) for full symbol signatures.

## Reading IL2CPP strings, fields, and singletons

Unity compiles the game's C# scripts into native machine code through **IL2CPP**, while keeping runtime metadata for assemblies, classes, fields, and methods. To read or modify a C# field from Rust, walk down four levels:

1. **Assembly image** ([`il2cpp_get_assembly_image`](api-reference#il2cppgetassemblyimage)): the compiled C# module, such as `"umamusume.dll"` or `"UnityEngine.CoreModule.dll"`.
1. **Class** ([`il2cpp_get_class`](api-reference#il2cppgetclass)): the namespace and class name inside that assembly. Pass `c""` if the class has no namespace in `dump.cs`.
1. **Instance** ([`il2cpp_get_singleton_like_instance`](api-reference#il2cppgetsingletonlikeinstance) or a `this` pointer from a hook): the live C# object in memory. A **singleton** is a manager class with one active instance exposed through a `static` `get_Instance()` method.
1. **Field** ([`il2cpp_get_field_from_name`](api-reference#il2cppgetfieldfromname)): a descriptor for one C# field, passed to the field getter or setter functions.

### Instance fields vs static fields in `dump.cs`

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
| Instance primitive (`private int _counter`) | [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue) / [`il2cpp_set_field_value`](api-reference#il2cppsetfieldvalue) | Yes (`instance`) | Matching Rust type (`i32`, `f32`, `bool`) |
| Instance string or object (`private string _playerTag`) | [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue) / [`il2cpp_set_field_value`](api-reference#il2cppsetfieldvalue) | Yes (`instance`) | Pointer (`*mut c_void`) |
| Static field (`private static bool _debugFlag`) | [`il2cpp_get_static_field_value`](api-reference#il2cppgetstaticfieldvalue) / [`il2cpp_set_static_field_value`](api-reference#il2cppsetstaticfieldvalue) | No | Matching Rust type (`bool`, `i32`, `*mut c_void`) |

Because [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue) works for any field type, it takes an untyped output pointer (`*mut c_void`) to a local Rust variable and copies raw bytes into it. Your local variable's type must match the C# field's exact type (for example `i32` for C# `int`, or `*mut c_void` for C# `string`).

### Converting IL2CPP strings

C# `System.String` stores UTF-16 code units (`u16`), while Rust `String` stores UTF-8 bytes (`u8`). To read a C# `string` field, first copy its `*mut c_void` pointer with [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue), then read the UTF-16 characters with [`il2cpp_string_chars`](api-reference#il2cppstringchars) and [`il2cpp_string_length`](api-reference#il2cppstringlength). To write a C# string back, allocate one from UTF-8 with [`il2cpp_string_new`](api-reference#il2cppstringnew) and pass the returned pointer to [`il2cpp_set_field_value`](api-reference#il2cppsetfieldvalue).

### Running Unity APIs on the main thread

Hachimi menu buttons and window callbacks run on the graphics render thread, not Unity's main thread. Calling Unity scene, object, or singleton APIs from the render thread can fail or crash. Call [`il2cpp_schedule_on_thread`](api-reference#il2cppscheduleonthread) with [`il2cpp_get_main_thread`](api-reference#il2cppgetmainthread) to queue a callback onto Unity's main thread safely.

### Example: reading and updating fields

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

### Field access caveats

- **Mismatched local variable size:** Passing `&mut u8` when the C# field is `int` (4 bytes) overwrites nearby stack memory. Match the Rust type to the C# field type from the [C# to Rust type mapping table](#c-to-rust-type-mapping).

- **Passing `&managed` instead of `managed` for `string` or `class` fields:** For value types (`int`, `bool`, `struct`), pass a pointer to your local variable (`&next`) to [`il2cpp_set_field_value`](api-reference#il2cppsetfieldvalue) or [`il2cpp_set_static_field_value`](api-reference#il2cppsetstaticfieldvalue). For reference types (`string`, `class`, arrays), pass the managed object pointer directly:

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

- **Mixing static and instance field helpers:** Use [`il2cpp_get_static_field_value`](api-reference#il2cppgetstaticfieldvalue) and [`il2cpp_set_static_field_value`](api-reference#il2cppsetstaticfieldvalue) for `static` fields, and [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue) and [`il2cpp_set_field_value`](api-reference#il2cppsetfieldvalue) for instance fields.
- **Assuming a singleton is always non-null:** Many game singletons are created lazily when entering a scene. Always check `instance.is_null()` before reading fields.
- **Wrong namespace string:** If `dump.cs` shows no `namespace { ... }` around the class, pass `c""` (empty C string) as `namespace`, not `null`.

## Hooking an IL2CPP method

Hooking redirects a game function so your Rust function runs whenever the game calls it.

### Hooks and trampolines

1. During `hachimi_init_v3`, your plugin passes the game method's address (`target`) and your Rust function (`your_hook`) to [`interceptor_hook`](api-reference#interceptorhook).
1. Hachimi overwrites the start of `target` with a jump to `your_hook` and copies the original instructions into a small stub called a **trampoline**.
1. When the game calls `target`, the CPU jumps into `your_hook` with the game's exact arguments.
1. Inside `your_hook`, you inspect or modify arguments, then call the saved **trampoline** (never `target`) to run the original game code.
1. The trampoline returns to `your_hook`, where you can inspect or change the return value before returning to the game.

Because Hachimi does not know your hooked method's signature, [`interceptor_hook`](api-reference#interceptorhook) returns the trampoline as a raw `*mut c_void`. Store it in an `AtomicPtr` using `Ordering::Release` when writing and `Ordering::Acquire` when reading so other threads see the stored address. For standalone flags and counters like `AtomicBool` or `AtomicU64`, `Ordering::Relaxed` is enough. Before calling the trampoline, cast it back to your `extern "C" fn(...)` type with `mem::transmute`:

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

### Modifying calls and return values

Inside your Rust hook function, you control the call in four ways:

1. Count invocations or log diagnostics, then forward arguments straight to the trampoline.
1. Change or clamp incoming parameters before passing them to the trampoline.
1. Return early (or return a fallback value) without calling the trampoline to skip the original method.
1. Call the trampoline first, inspect its return value, and return a modified result.

All four actions are marked with `// 1.` through `// 4.` in the [example](#example-hooking-a-method-and-an-icall) below.

### Identifying Unity icalls in `dump.cs`

Before calling [`interceptor_hook`](api-reference#interceptorhook), you need the target method's native address. Unity has two kinds of methods:

- **Normal IL2CPP methods:** C# methods compiled to native code (including all game code in `umamusume.dll`). Look these up with [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) or [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr).
- **Unity internal calls (icalls):** Native C++ engine functions exposed to C# inside `UnityEngine.*.dll` assemblies. Look these up with [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) so you hook the C++ engine binding directly instead of a lazy C# wrapper thunk.

::: warning `dump.cs` does not print `extern` or `[MethodImpl(InternalCall)]`
Il2CppDumper reads `global-metadata.dat`, which does not store the C# `extern` keyword. In real `dump.cs` files, both normal C# methods and Unity icalls look like `public static int get_width() { }` with an `// RVA:` comment.
:::

A normal C# method and three Unity icalls look like this in a JP PC `dump.cs`:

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

Check these in order to pick the right lookup function:

1. Check the assembly (`// Dll : ...`). Game assemblies such as `umamusume.dll` or `_Cyan.dll` never contain Unity icalls, so always use [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) or [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr).
1. In PC `dump.cs` files, look for Unity binding attributes such as `[FreeFunction]`, `[NativeMethod]`, `[NativeProperty]`, `[NativeName]`, `[StaticAccessor]`, or `[NativeHeader]` above the class or method.
1. In Android `dump.cs` files, attributes are stripped and types print as `Int32` or `Single`. Private `*_Injected` methods (like `get_position_Injected`) and `*_Internal` methods (like `LoadFromFile_Internal`) inside `UnityEngine.*.dll` are Unity icalls.
1. Confirm at runtime with [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall). For a `UnityEngine.*` method, [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) returns a non-null address only if that method is a registered icall. If it returns `null`, fall back to [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr):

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

#### Method lookup functions

| What `dump.cs` shows | Lookup function | Example |
| :--- | :--- | :--- |
| Normal C# method with a unique parameter count | [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) | `Texture2D.ReadPixels(Rect, int, int)` (`args_count = 3`) |
| Multiple C# overloads with the same name and parameter count | [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr) | `SetValue(int)` vs `SetValue(float)` (pass `Il2CppTypeEnum` array) |
| Unity engine icall (`UnityEngine.*.dll` with native binding attributes, `*_Injected`, or `*_Internal`) | [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) | `"UnityEngine.Screen::get_width()"` |

#### Icall name format

An icall name uses the format `"<Namespace>.<Class>::<Method>(<FullParamTypes>)"` with no spaces and no return type. Replace C# type aliases with full .NET names, and add `&` for `ref` or `out` parameters:

| Parameter in `dump.cs` | Name inside [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) | Real example from Hachimi |
| :--- | :--- | :--- |
| (no parameters) | `()` | `"UnityEngine.Screen::get_width()"` |
| `int` / `Int32` | `System.Int32` | `"UnityEngine.Application::set_targetFrameRate(System.Int32)"` |
| `float` / `Single` | `System.Single` | `"UnityEngine.Camera::set_fieldOfView(System.Single)"` |
| `bool` / `Boolean` | `System.Boolean` | `"UnityEngine.Behaviour::set_enabled(System.Boolean)"` |
| `string` / `String` | `System.String` | `"UnityEngine.AssetBundle::LoadFromFile_Internal(System.String,System.UInt32,System.UInt64)"` |
| `ref T` or `out T` | `<Namespace>.<Type>&` | `"UnityEngine.Transform::get_position_Injected(UnityEngine.Vector3&)"` |
| `byte[]` / `Byte[]` | `System.Byte[]` | `"UnityEngine.AssetBundle::LoadFromMemoryAsync_Internal(System.Byte[],System.UInt32)"` |

### Unity `2022.3.62f2` and `libil2cpp` source references

Umamusume JP runs on **Unity `2022.3.62f2`**. When you want to hook Unity engine APIs (`UnityEngine.*`) or call lower-level IL2CPP C exports, two public source repositories match that version:

- **[UnityCsReference (`2022.3.62f2`)](https://github.com/Unity-Technologies/UnityCsReference/tree/2022.3.62f2):** Unity's official C# reference source for `UnityEngine.*` classes, structs, enums, and native bindings.
- **[libil2cpp-archive (`2022.3.62`)](https://github.com/js6pak/libil2cpp-archive/tree/2022.3.62):** C++ headers and runtime source for Unity's IL2CPP runtime (`GameAssembly.dll` on Windows, `libil2cpp.so` on Android).

::: warning Unity engine hooks only (different from `dump.cs`)
These two repositories are source code for **Unity engine classes and the IL2CPP runtime only**, not generated `dump.cs` files. Game assemblies such as `umamusume.dll` (`Gallop.*`) or `_Cyan.dll` are not in either repository. Dump the game with Il2CppDumper to inspect game classes, field byte offsets, and final compiled method names.
:::

Each source shows different details:

| Source | Format and scope | What it shows | What it omits |
| :--- | :--- | :--- | :--- |
| `dump.cs` (from Il2CppDumper) | One generated file of empty `{ }` stubs for all game and Unity assemblies (`umamusume.dll`, `UnityEngine.*.dll`) | Exact field byte offsets (`// 0x10`), RVAs (`// RVA: 0x...`), generated `*_Injected` names, and final player signatures | C# method bodies and the `extern` keyword |
| `UnityCsReference` (`2022.3.62f2`) | Original C# source tree (`.cs` and `.bindings.cs` files) for `UnityEngine.*` only | Real C# method bodies, `extern` keywords, `[FreeFunction]` / `[NativeMethod]` attributes, struct fields, and enum values | Game code (`umamusume.dll`), field byte offsets, RVAs, and generated `*_Injected` stubs |
| `libil2cpp-archive` (`2022.3.62`) | C and C++ source tree for the IL2CPP runtime (`GameAssembly.dll` / `libil2cpp.so`) only | Exported `il2cpp_*` C functions, `Il2CppTypeEnum` values, and internal VM structs (`MethodInfo`, `Il2CppObject`) | Game code (`umamusume.dll`) and `UnityEngine.*` C# classes or icalls |

#### Reading `UnityCsReference` (`2022.3.62f2`)

Most `UnityEngine` types live under `Runtime/`. Files ending in `.bindings.cs` declare native engine hooks, while companion `.cs` files hold C# wrappers, structs, and enums.

When reading `UnityCsReference`, map declarations to Hachimi's API like this:

1. Check for the `extern` keyword to separate icalls from normal C# methods. Unlike `dump.cs`, `UnityCsReference` preserves `extern` and C# method bodies. For example, `Runtime/Export/Application/Application.bindings.cs` declares `targetFrameRate` with `extern` and `[FreeFunction]`, so it is a Unity icall:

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

   A property getter maps to `get_<Name>` and a setter maps to `set_<Name>`. Pass `"UnityEngine.Application::set_targetFrameRate(System.Int32)"` to [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) with Rust signature `unsafe extern "C" fn(value: i32)`.

1. Compare C# wrapper methods with their `extern` helpers. In `Runtime/Export/Graphics/Texture.cs`, `ReadPixels` has a normal C# body and calls a private `extern` method declared in `Runtime/Export/Graphics/Texture.bindings.cs`:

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

   To hook this 4-parameter C# wrapper, use [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) on `Texture2D::ReadPixels` with `args_count = 4`. To hook the native C++ binding instead, resolve the generated `*_Injected` icall shown in step 3.

1. Expect `*_Injected` names when an `extern` method passes or returns a `struct`. Unity's binding generator cannot pass C# value-type structs across the icall boundary by value. Instead, it generates a private `*_Injected` icall that passes each struct as `ref` or `out`. For example, `Runtime/Transform/ScriptBindings/Transform.bindings.cs` declares:

   ```csharp
   // Runtime/Transform/ScriptBindings/Transform.bindings.cs (Unity 2022.3.62f2)
   public extern Vector3 position { get; set; }
   ```

   In the compiled game (`dump.cs`), Unity generates `private void get_position_Injected(out Vector3 ret)` and `private void set_position_Injected(ref Vector3 value)`. Map those to [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) with `"UnityEngine.Transform::get_position_Injected(UnityEngine.Vector3&)"` and Rust signature `unsafe extern "C" fn(this: *mut c_void, ret: *mut Vector3)`. The same rule turns `ReadPixelsImpl(Rect source, ...)` into `ReadPixelsImpl_Injected(ref Rect source, ...)`.

1. Read exact field order for `struct` types and numeric values for `enum` types. In `Runtime/Export/Geometry/Rect.cs`, `Rect` has `[StructLayout(LayoutKind.Sequential)]` and four `float` fields (`m_XMin`, `m_YMin`, `m_Width`, `m_Height`). That maps directly to a `#[repr(C)]` Rust struct with four `f32` fields. Likewise, `Runtime/Export/Graphics/Graphics.bindings.cs` defines `FullScreenMode`:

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

1. Watch for `#if UNITY_EDITOR` blocks and Editor shims. `UnityCsReference` includes Editor-only wrappers that do not exist in standalone player builds. For example, in `Runtime/Export/Graphics/Graphics.bindings.cs`, `Screen` delegates to `EditorScreen` and `ShimManager.screenShim`, while player builds compile `EditorScreen`'s `extern` methods directly onto `UnityEngine.Screen`:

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

   Confirm the final player signature in `dump.cs` or verify at runtime that [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) returns a non-null pointer.

| What you see in `UnityCsReference` | Hachimi plugin API to use | Concrete mapping |
| :--- | :--- | :--- |
| Normal C# method with a `{ ... }` body (no `extern`) | [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) (or [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr) if overloaded) | `Texture2D.ReadPixels(Rect, int, int)` -> `args_count = 3` |
| `extern` method or property with primitive or class arguments | [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) | `Application.targetFrameRate` setter -> `"UnityEngine.Application::set_targetFrameRate(System.Int32)"` |
| `extern` method or property taking or returning a `struct` | [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) with `*_Injected` and `&` | `Transform.position` getter -> `"UnityEngine.Transform::get_position_Injected(UnityEngine.Vector3&)"` |
| `public struct ...` with `[StructLayout(LayoutKind.Sequential)]` | `#[repr(C)] struct` in Rust | `Rect` (`4` x `float`) -> `#[repr(C)] struct Rect { x: f32, y: f32, width: f32, height: f32 }` |
| `public enum ...` | Underlying integer type (`i32` by default) | `FullScreenMode.Windowed` -> `3i32` |

#### Reading `libil2cpp-archive` (`2022.3.62`)

Hachimi's `il2cpp_*` plugin functions wrap common IL2CPP operations. When you need an IL2CPP C export that Hachimi does not wrap, or want to look up overload type codes, read these five files in `libil2cpp-archive`:

1. Read `il2cpp-api-functions.h` for every C export available through [`il2cpp_resolve_symbol`](api-reference#il2cppresolvesymbol). Each `DO_API(ReturnType, function_name, (Params...));` line declares a C symbol exported by `GameAssembly.dll` or `libil2cpp.so`. For example:

   ```c
   // il2cpp-api-functions.h (libil2cpp 2022.3.62)
   DO_API(int32_t, il2cpp_class_instance_size, (Il2CppClass * klass));
   DO_API(size_t, il2cpp_field_get_offset, (FieldInfo * field));
   ```

   Translate `DO_API` directly into a Rust `unsafe extern "C" fn` type and resolve it by name with [`il2cpp_resolve_symbol`](api-reference#il2cppresolvesymbol):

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

1. Read `il2cpp-blob.h` for the `Il2CppTypeEnum` numbers passed to [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr). When a class has multiple methods with the same name and parameter count, pass the numeric values from `enum Il2CppTypeEnum`:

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

1. Read `il2cpp-class-internals.h` and `il2cpp-object-internals.h` for runtime struct layouts. These headers document what Hachimi's opaque pointers (`*const MethodInfo`, `*mut FieldInfo`, `*mut Il2CppObject`, `*mut Il2CppString`) contain in memory:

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

   - `MethodInfo` in `il2cpp-class-internals.h` stores `Il2CppMethodPointer methodPointer` as its first field. Hachimi's [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) reads that field for you.
   - `Il2CppObject` starts with two 8-byte pointers (`klass` and `monitor`), which is why instance fields in `dump.cs` start at offset `0x10` on 64-bit platforms.
   - Always prefer Hachimi's [`il2cpp_string_chars`](api-reference#il2cppstringchars) and [`il2cpp_string_new`](api-reference#il2cppstringnew) over indexing `Il2CppString` offsets by hand.

1. Read `vm/InternalCalls.cpp` to see how [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) matches icall names. `InternalCalls::Resolve(const char* name)` checks the exact string you pass first. If that misses and the string contains `(`, it trims from `(` to the end and retries `"Namespace.Class::Method"`:

   ```text
   1st lookup: "UnityEngine.Time::set_timeScale(System.Single)"
   2nd lookup: "UnityEngine.Time::set_timeScale"
   ```

   Passing full parameter types works for both overloaded and non-overloaded icalls, while omitting `(...)` works when the icall has no overloads.

| File in `libil2cpp-archive` | What it defines | Hachimi plugin API |
| :--- | :--- | :--- |
| `il2cpp-api-functions.h` | Every exported C function (`DO_API(...)`) | [`il2cpp_resolve_symbol`](api-reference#il2cppresolvesymbol) |
| `il2cpp-blob.h` | `Il2CppTypeEnum` parameter type constants | [`il2cpp_get_method_overload`](api-reference#il2cppgetmethodoverload), [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr) |
| `il2cpp-class-internals.h` | `MethodInfo`, `FieldInfo`, `Il2CppClass` layouts | Reference for [`il2cpp_get_method`](api-reference#il2cppgetmethod), [`il2cpp_get_field_from_name`](api-reference#il2cppgetfieldfromname) |
| `il2cpp-object-internals.h` | `Il2CppObject`, `Il2CppString`, `Il2CppArray` layouts | Reference for [`il2cpp_string_chars`](api-reference#il2cppstringchars), [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue) |
| `vm/InternalCalls.cpp` | `InternalCalls::Resolve` name lookup fallback rules | [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) |
| `libil2cpp.icalls` | `.NET` / `Mono` runtime icalls only (`System.*`, `Mono.*`, `Microsoft.*`), not `UnityEngine.*` | [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) (runtime icalls only) |

::: warning `libil2cpp.icalls` does not list `UnityEngine.*` icalls
The root file [`libil2cpp.icalls`](https://github.com/js6pak/libil2cpp-archive/blob/2022.3.62/libil2cpp.icalls) only lists .NET and Mono runtime icalls (`System.*`, `Mono.*`, and `Microsoft.*`), such as `System.Environment::get_TickCount()`. It contains zero `UnityEngine.*` entries because Unity's engine binary (`UnityPlayer.dll` or `libunity.so`) registers Unity icalls at runtime through `il2cpp_add_internal_call`. Use `UnityCsReference` and `dump.cs` to find `UnityEngine.*` icalls instead.
:::

### Translating a `dump.cs` signature to Rust

Take these two Unity methods from `UnityEngine.CoreModule.dll` in `dump.cs`:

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

To write the matching Rust `extern "C"` signature:

1. Add a hidden `this: *mut c_void` as the first parameter in Rust for any non-`static` instance method like `ReadPixels`. Static methods like `Screen.get_width()` omit `this`.
1. Count only the C# parameters for `args_count`. Pass `3` to [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) for `ReadPixels` (`source`, `destX`, `destY`), not `4`.
1. Declare a matching `#[repr(C)]` struct in Rust for value-type C# structs such as `UnityEngine.Rect` (explained below).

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

### Value-type structs (`#[repr(C)]`)

By default, the Rust compiler may reorder fields inside a `struct` in memory to save space. IL2CPP compiles C# `struct` types into C++ structs whose fields stay in declaration order with C alignment rules.

Putting `#[repr(C)]` above a Rust `struct` forces Rust to keep fields in the exact order you wrote them with matching C alignment. Without `#[repr(C)]`, your hook can read wrong numbers or corrupt the call stack.

#### Value types vs reference types in `dump.cs`

Check the keyword next to the type name in `dump.cs`:

- **Reference types (`class`, `string`, arrays, interfaces):** always passed as a single 8-byte pointer (`*mut c_void`) on 64-bit Windows and Android. Do not copy a C# `class`'s fields into a Rust struct.
- **Value types (`struct`, primitives, `enum`):** stored inline as raw bytes and passed by value. A C# `struct` parameter needs a matching `#[repr(C)]` struct in Rust.
- **By-reference parameters (`ref T`, `out T`, `in T`):** passed as a pointer (`*mut T` or `*const T`) even when `T` is a `struct` or primitive.

#### Reading a C# `struct` from `dump.cs`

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

When translating a `dump.cs` `struct` into Rust:

1. Copy only instance fields. Ignore `static` fields, `const` values, and properties (`get;` / `set;`), because none of them take up space inside the struct value.
1. Match field order and types rather than names. Rust field names can differ from C# (`x` works instead of `m_XMin`), as long as order and byte sizes match.
1. Check the hex offsets. Each `float` is 4 bytes (`0x0`, `0x4`, `0x8`, `0xC`), giving a 16-byte struct:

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

#### C# to Rust type mapping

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

#### Unity structs and offset checks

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

#### Struct layout caveats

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

- **Explicit-layout structs:** Most Unity structs use sequential layout, which `#[repr(C)]` matches. If `dump.cs` shows `[FieldOffset(...)]` or a gap between offsets, insert explicit padding bytes (`_pad: [u8; N]`) or read fields with [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue):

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

- **Passing a `class` by value:** C# classes live on the GC heap behind an internal object header. Pass them as `*mut c_void` and read fields with [`il2cpp_get_field_from_name`](api-reference#il2cppgetfieldfromname) and [`il2cpp_get_field_value`](api-reference#il2cppgetfieldvalue):

  ```rust
  use std::ffi::c_void;

  // Matches C#: public void SetTarget(UnityEngine.GameObject target);
  // `GameObject` is a `class`, so pass `*mut c_void`, NOT a Rust struct.
  type SetTargetFn = unsafe extern "C" fn(this: *mut c_void, target: *mut c_void);
  ```

### Example: hooking a method and an icall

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
Keep hooks installed for the lifetime of the game and toggle behavior with an `AtomicBool` or `AtomicI32` from your UI instead of unhooking mid-gameplay. Repeatedly calling [`interceptor_hook`](api-reference#interceptorhook) and [`interceptor_unhook`](api-reference#interceptorunhook) during gameplay can race with Unity threads currently running the method.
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
Hachimi tracks each active hook by the address of your Rust hook function (`hook_addr`), not by the game method's address. If you pass the same Rust function to [`interceptor_hook`](api-reference#interceptorhook) for two different game methods, Hachimi treats it as already installed and skips the second method.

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

Saving the trampoline in an `AtomicPtr` avoids looking it up inside Hachimi on every call. You can also fetch it later with [`interceptor_get_trampoline_addr`](api-reference#interceptorgettrampolineaddr).

### Hooking caveats

- **Mismatched function signature:** Missing `this: *mut c_void` on an instance method or adding `this` to a `static` method crashes on the first call. Compare both signatures carefully:

  ```rust
  use std::ffi::c_void;

  // C# instance method: `public void SetFov(float fov);` -> include `this` first.
  type InstanceSetFovFn = unsafe extern "C" fn(this: *mut c_void, fov: f32);

  // C# static method: `public static void SetTimeScale(float scale);` -> omit `this`.
  type StaticSetTimeScaleFn = unsafe extern "C" fn(scale: f32);
  ```

- **Calling `target` instead of `trampoline`:** Jumping back to `target` re-enters your hook in a loop until the stack overflows. Always invoke the trampoline returned by [`interceptor_hook`](api-reference#interceptorhook).

- **Using [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr) on same-count overloads:** If `dump.cs` lists both `SetValue(int)` and `SetValue(float)`, `args_count = 1` can pick the wrong overload. Use [`il2cpp_get_method_overload_addr`](api-reference#il2cppgetmethodoverloadaddr) with the `Il2CppTypeEnum` array instead:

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

- **Ignoring `null` lookup results:** Always check `.is_null()` after [`il2cpp_get_assembly_image`](api-reference#il2cppgetassemblyimage), [`il2cpp_get_class`](api-reference#il2cppgetclass), [`il2cpp_get_method_addr`](api-reference#il2cppgetmethodaddr), and [`il2cpp_resolve_icall`](api-reference#il2cppresolveicall) before calling [`interceptor_hook`](api-reference#interceptorhook).
