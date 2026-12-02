# Config

This page explains what each setting in `config.json` does.

::: info Supported game versions
Hachimi supports **JP, Global, and TW** on **Windows**, and **JP only** on **Android**. Most settings work on all supported versions. Version-limited settings are marked **(JP only)** or **(JP and Global)**.
:::

You can change almost every setting inside the game through the **Config Editor** in the [Built-in GUI](built-in-gui). Edit `config.json` by hand only for manual-only options, or to re-enable the menu if you hid it.

## Where to find `config.json`

Not sure where your game folder is? See [How do I find the game install folder?](faqs#how-do-i-find-the-game-install-folder).

- **Windows:** `[Game install folder]\hachimi\config.json`
- **Android (default):** `/sdcard/Android/media/jp.co.cygames.umamusume/hachimi/config.json`
- **Android (internal files directory):** `/data/data/jp.co.cygames.umamusume/files/hachimi/config.json` (used when **Use internal files directory** is enabled in UmaPatcher Edge).
  - **Without root:** Keep **Export internal data provider** enabled in UmaPatcher Edge settings (on by default) when patching. Then open the game's folder in a file manager that supports document providers, such as [MiXplorer](https://mixplorer.com/) or [Material Files](https://github.com/zhanghai/MaterialFiles).
  - **With root:** Open `/data/data/jp.co.cygames.umamusume/files/hachimi/config.json` directly in a root file manager.

## Editing `config.json` by hand

::: warning
Don't use note apps or word processors that turn straight quotes into curly quotes. It's recommended to use **Notepad++** or **VS Code** on Windows, or **Acode** or **QuickEdit** on Android.
:::

If `config.json` has broken JSON syntax, Hachimi logs a parse error, shows a corrupted-config notification, and runs with default settings. Saving settings from the menu or First Time Setup will then overwrite the broken file with defaults. Misspelled option names are ignored and use their defaults.

Follow three quick rules when editing by hand:

1. **Put straight double quotes (`"`) around option names and text.** Leave `true`, `false`, numbers (`60`, `1.5`), and `null` (means "use default") unquoted.

   ```json
   {
     "debug_mode": true,
     "target_fps": 60,
     "open_browser_url": "https://www.google.com/",
     "sugoi_url": null
   }
   ```

1. **Put a comma between lines, and never leave a comma after the last item.**

   ```json
   {
     "enable_file_logging": true,
     "load_libraries": ["my_plugin.dll"]
   }
   ```

1. **Apply your changes.** Click **Reload config** in the Hachimi menu, or restart the game (graphics changes also apply after **Soft restart**).

### Settings not in the Config Editor

You must add or edit these directly in `config.json` when you need them:

- `open_browser_url` (homepage for the Android in-game browser)
- `disable_gui_once` (hides the menu for one launch, usually set by the Steam purchase prompt)
- `localized_data_dir` (older translation folder setting)
- `sugoi_url` (custom address for a local auto-translation server)
- `disabled_hooks` (crash troubleshooting list)
- `load_libraries` (extra mods or plugins to load at startup)
- `full_screen_res` (custom full-screen resolution on Windows)
- `hook_libc_dlopen` (Android emulator compatibility switch)

---

## General, menu, and troubleshooting

- **`language`** (default: your device language, or `"en"`): Menu language for Hachimi. Choices: `"en"`, `"zh-tw"`, `"zh-cn"`, `"vi"`, `"id"`, `"es"`, `"pt-br"`, `"fil"`, `"ru"`, and `"ko"`.
- **`disable_gui`** (default: `false`): Disables the Hachimi menu overlay completely, along with the Config Editor and translation updater. To get the menu back, edit `config.json` and change this to `false`.
- **`disable_gui_once`** (default: `false`, manual-only): Hides the Hachimi overlay for the next launch only, then resets itself to `false`. Used on Steam so the Steam purchase overlay opens without conflicts.
- **`gui_scale`** (default: `1.0`): Changes how big the Hachimi menu is. Raise this if the menu text looks tiny on a high-resolution screen.
- **`old_config_editor`** (default: `false`): Switches the Config Editor from tabs back to the older single-page list.
- **`skip_first_time_setup`** (default: `false`): Skips the First Time Setup wizard on startup. Hachimi enables this automatically after you finish or close the wizard.
- **`disable_auto_update_check`** (default: `false`): Stops Hachimi from checking for Hachimi and translation repo updates when the game launches.
- **`open_browser_url`** (default: `"https://www.google.com/"`, manual-only): Website opened when you tap **Open in-game browser** in the Hachimi menu on Android.
- **`ipv4_only`** (default: `false`): Uses IPv4 only for internet requests. Enable this if update checks get stuck or fail on your Wi-Fi or ISP.
- **`debug_mode`** (default: `false`): Enables extra debug logging. Enable this when collecting logs for a bug report.
- **`enable_file_logging`** (default: `false`): Saves logs to `hachimi.log` (`[Game install folder]\hachimi.log` on Windows, or inside the `hachimi` folder on Android). When off, logs only go to system debug output.
- **`disabled_hooks`** (default: `[]`, manual-only): Skips specific hooks at startup when troubleshooting a crash. Paste exact names from `new_hook!: HOOKNAME` lines in `hachimi.log` (such as `set_filterMode`), which then log `[DISABLED] new_hook!: HOOKNAME`. Leave empty unless troubleshooting.

  ```json
  {
    "disabled_hooks": ["set_filterMode", "PopulateWithErrors"]
  }
  ```

- **`enable_ipc`** (default: `false`): Opens a local connection (`127.0.0.1:50433`) so external translation tools on your computer can talk to the game.
- **`ipc_listen_all`** (default: `false`): Accepts connections on port `50433` from other devices on your network too. **Leave this `false` unless you specifically control the game from another device.**
- **`load_libraries`** (default: `[]`, manual-only): Extra mods or Hachimi plugins to load at startup.
  - On **Windows**, list `.dll` filenames or paths (such as `["my_plugin.dll"]`). Both Hachimi plugins and standalone mod DLLs stay loaded.
  - On **Android**, list `.so` plugin filenames or paths (only Hachimi plugins stay loaded). When empty on Android, Hachimi auto-loads `libhachimi_*.so` plugins from the app's library folder.

  ```json
  {
    "load_libraries": ["my_plugin.dll"]
  }
  ```

---

## Hotkeys and shortcuts

Click **Bind key** inside the Config Editor to change hotkeys without looking up key numbers. If you edit `config.json` by hand, look up Windows numbers in [Microsoft Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) or Android numbers in [Android Key Codes](https://developer.android.com/reference/android/view/KeyEvent).

- **`menu_open_key`** (default: `39` [`Right arrow`] on Windows, `22` [`D-Pad Right`] on Android): Key that opens and closes the Hachimi menu.
- **`hide_ingame_ui_hotkey`** (default: `false`): Enables a hotkey to hide or show the game's UI for screenshots. On Android, this also enables triple-tapping the top-right corner of the screen.
- **`hide_ingame_ui_hotkey_bind`** (default: `45` [`Insert`] on Windows, `124` [`Insert`] on Android): Key used to hide or show the game UI when `hide_ingame_ui_hotkey` is on.
- **`race_stat_hud_toggle_key`** (default: `72` [`H`] Windows, `36` [`H`] Android, **JP and Global**): Opens or hides the Race Stat HUD during races.
- **`race_playback_key`** (default: `80` [`P`] on Windows, `44` [`P`] on Android): Key that pauses or resumes a race when `race_playback_key_enable` is on.
- **`shortcuts`** (default: `[]`): Saved quick-open shortcuts from the **Edit Shortcuts** window. Each item picks a window (`"ThemeEditor"`, `"FreeCamera"`, or `"LiveVocalsSwap"`) and a key number (`0` means no key set).

  ```json
  {
    "shortcuts": [
      { "option": "FreeCamera", "key": 115 },
      { "option": "ThemeEditor", "key": 0 }
    ]
  }
  ```

---

## Translations and auto-translation

- **`disable_translations`** (default: `false`): Disables all game translations without uninstalling Hachimi.
- **`meta_index_url`** (default: `"https://gitlab.com/umatl/hachimi-meta/-/raw/main/meta.json"`): Web address that lists available translation repos.
- **`lazy_translation_updates`** (default: `false`): Skips checking unchanged translation files on your device so updates finish faster. If a file gets corrupted, run **Check for translation updates (pedantic)** to fix it.
- **`etag_translation_updates`** (default: `false`): Checks whether a translation repo changed before downloading its full file list.
- **`tl_auto_updater_mode`** (default: `"Disabled"`): Checks for translation repo updates in the background while you play (off when `translator_mode` is on). Choices:
  - `"Disabled"`: Only check when you click update yourself.
  - `"Periodic"`: Check on a timer and ask before downloading.
  - `"Silent"`: Check on a timer and download updates automatically.
- **`tl_auto_updater_interval_sec`** (default: `3600`): Time between automatic translation checks, in seconds (`3600` seconds = 60 minutes). Setting `0` stops the timer.
- **`translator_mode`** (default: `false`): For translators. Logs untranslated UI text, adds the **Dump localize dict** button (`localize_dump.json`), and disables startup and background translation repo update checks.
- **`apply_atlas_workaround`** (default: `false`): Skips translated UI icon sheets if a game update breaks menu buttons or icons. Disables itself automatically after a translation update fixes those files.
- **`disable_skill_name_translation`** (default: `false`): Keeps skill names in their original language while leaving other translations on.
- **`disable_factor_name_translation`** (default: `false`): Keeps spark (factor) names in their original language while leaving other translations on.
- **`sugoi_url`** (default: `null`, manual-only): Custom address for a Sugoi Offline Translator or compatible server. Leave as `null` to use the standard local address (`http://127.0.0.1:14366`). See [Auto-translation](auto-translation) for setup steps.
- **`auto_translate_stories`** (default: `false`): Sends untranslated story dialogue to your running translation server. Leave this off if you don't run a translation server.
- **`auto_translate_localize`** (default: `false`): Sends untranslated menu text to your running translation server. **Not recommended**, because machine translation often breaks text boxes and line breaks.

::: details Auto-managed and legacy translation keys
Hachimi manages these for you when you pick a translation repo in **Change Translation Repo**:

- **`selected_tl_repo_id`** (default: `null`): ID number of your active translation repo.
- **`translation_repo_index`** (default: `null`): Update link for your active translation repo.
- **`localized_data_dir`** (default: `null`, manual-only, legacy): Old folder path inside `hachimi` for translation data. Only used when `selected_tl_repo_id` is `null`.
:::

---

## Fonts, UI, and menu theme

- **`replace_to_builtin_font`** (default: `false`): Replaces UI text with Unity's built-in font instead of the game's styled font. A custom `.hachifont` or a translation repo font still takes priority if one is active.
- **`ui_scale`** (default: `1.0`): Makes the game's own menus and buttons bigger or smaller. Setting this to `0.6` works well when forcing landscape mode on phones.
- **`ui_animation_scale`** (default: `1.0`): Speeds up or slows down game menu animations. Higher numbers make menus move faster.
- **`hide_now_loading`** (default: `false`): Hides the "Now Loading" screens between menus.
- **`disable_tap_effect`** (default: `false`): Disables the sparkle animation whenever you tap or click the screen.
- **`homescreen_bgseason`** (default: `"None"`): Changes the seasonal background on your home screen. Choices: `"None"` (current season), `"Spring"`, `"Summer"`, `"Fall"`, `"Winter"`, and `"CherryBlossom"`. Disabled during anniversary and half-anniversary events so the game doesn't bug out.

### Custom fonts (`custom_font_file`)

- **`custom_font_file`** (default: `null`): Filename of a `.hachifont` file placed directly inside your `hachimi` folder. Leave as `null` to use the translation repo or game font.
- **`custom_font_file_warning`** (default: `false`): Saved flag remembering that you already saw the custom-font warning popup.

To use a custom font:

1. Create a `.hachifont` file using the [Hachifont Tool](https://hachimi-edge.github.io/hachifont-tool/) ([source code](https://github.com/Hachimi-Edge/hachifont-tool)).
1. Place the `.hachifont` file directly inside your `hachimi` folder (right next to `config.json`, not inside a subfolder).
1. Open the Config Editor in-game, pick your font from the **Custom font** dropdown, and click **Save**. You can also set `"custom_font_file"` directly in `config.json`:

   ```json
   {
     "custom_font_file": "myfont.hachifont"
   }
   ```

1. Restart the game (or run **Soft restart**) so all text loads with the new font.

::: warning
Translation repos are tuned for specific fonts, so a custom font can cause odd spacing or clipped text. Switch back to **Default** (or `null`) anytime if the game's texts look off.
:::

::: details Menu theme color keys (edited in GUI Theme Editor)
Use the color pickers in the in-game **GUI Theme Editor** instead of editing these by hand. In `config.json`, each color is four numbers from `0` to `255` for red, green, blue, and opacity (`[R, G, B, A]`).

- **`ui_accent_color`** (default: `[100, 150, 240, 255]`): Highlight color for buttons and active controls.
- **`ui_window_fill`** (default: `[27, 27, 27, 220]`): Background color of floating Hachimi windows.
- **`ui_panel_fill`** (default: `[27, 27, 27, 220]`): Background color of menu panels.
- **`ui_extreme_bg_color`** (default: `[15, 15, 15, 255]`): Background color of text boxes and search bars.
- **`ui_text_color`** (default: `[170, 170, 170, 255]`): Menu text color.
- **`ui_window_rounding`** (default: `10.0`): Corner roundness of Hachimi windows, in pixels.

```json
{
  "ui_accent_color": [100, 150, 240, 255],
  "ui_window_fill": [27, 27, 27, 220],
  "ui_panel_fill": [27, 27, 27, 220],
  "ui_extreme_bg_color": [15, 15, 15, 255],
  "ui_text_color": [170, 170, 170, 255],
  "ui_window_rounding": 10.0
}
```
:::

---

## Graphics, shadows, and physics

- **`target_fps`** (default: `null`): Sets a custom frame rate limit (such as `60` or `120`). Leave as `null` to keep the game's normal cap. On Windows, this does nothing when `vsync_count` is `1` or higher.
- **`virtual_res_mult`** (default: `1.0`, **experimental**): Raises the game's internal resolution for sharper visuals (`1.5` or `2.0` works well on strong devices). Apply changes without restarting via **Soft restart**.
- **`render_scale`** (default: `1.0`): Scales both 3D and 2D rendering sharpness when set to anything other than `1.0`. Higher values look sharper but use more graphics power.
- **`graphics_quality`** (default: `"Default"`): Overrides the game's graphics preset. Choices: `"Default"`, `"Toon1280"`, `"Toon1280x2"`, `"Toon1280x4"`, `"ToonFull"`, and `"Max"`.
- **`msaa`** (default: `"Disabled"`): Overrides anti-aliasing to smooth jagged 3D edges at extra graphics cost. Choices: `"Disabled"` (game default), `"_2x"`, `"_4x"`, and `"_8x"`.
- **`aniso_level`** (default: `"Default"`): Keeps the race track and ground looking sharp at a distance instead of blurry. Choices: `"Default"`, `"_2x"`, `"_4x"`, `"_8x"`, and `"_16x"`.
- **`shadow_resolution`** (default: `"Default"`): Makes character and scene shadows sharper at extra graphics cost. Choices: `"Default"`, `"_256"`, `"_512"`, `"_1024"`, `"_2048"`, and `"_4096"`.
- **`shadow_distance`** (default: `0.0`, **JP only**): Raises how far away shadows stay visible. Leave at `0.0` for the game's normal shadow distance.
- **`soft_shadows`** (default: `false`, **JP only**): Softens shadow edges so shadows look smoother instead of sharp and blocky.
- **`soft_shadow_quality`** (default: `"UsePipelineSettings"`, **JP only**): Smoothness level when `soft_shadows` is on. Choices: `"UsePipelineSettings"`, `"Low"`, `"Medium"`, and `"High"`.
- **`shadow_depth_bias`** (default: `null`, **JP only**): Tweaks shadow depth to fix striped shadows or floating shadows. Leave as `null` unless shadows look glitched.
- **`shadow_normal_bias`** (default: `null`, **JP only**): Tweaks shadow angle offset to fix shadow glitches. Leave as `null` for default.
- **`force_chara_shadows`** (default: `false`, **JP only**): Forces full 3D character shadows instead of flat round shadows under characters.
- **`story_shadow_type`** (default: `"Default"`, **JP only**): Changes the shadow style in 3D story scenes. Choices: `"Default"`, `"None"`, `"CircleShadow"`, `"HardShadow"`, and `"SoftShadow"`.
- **`physics_update_mode`** (default: `null`): Changes how hair and skirt physics update. Leave as `null` for default, or try `"Mode60FPS"` if hair looks stiff or twitchy at 60 FPS. Choices: `"ModeNormal"`, `"Mode60FPS"`, `"SkipFrame"`, and `"SkipFramePostAlways"`.
- **`cyspring_mono_uncap_frame_scale`** (default: `false`): Only applies when `physics_update_mode` is `"Mode60FPS"`. Adjusts cloth physics speed based on your `target_fps` (capped at `60`) instead of always locking it to `60`.

---

## Stories, skills, and captions

- **`story_choice_auto_select_delay`** (default: `1.2`): Wait time in seconds before Story Auto mode picks a dialogue choice.
- **`story_tcps_multiplier`** (default: `3.0`): Controls how fast story dialogue prints on screen. Higher numbers make text appear faster.
- **`skill_info_dialog`** (default: `false`, **JP only**): Replaces the career skill popup with one that has buttons to copy the skill name and description.
- **`skill_data_desc`** (default: `false`): Replaces skill descriptions with generated effect details (triggers, speed boosts, durations, and cooldowns) from game data.

### Voice captions

These settings sit at the top level of `config.json` and show subtitles for supported character voice lines.

- **`caption_enable`** (default: `false`): Enables or disables voice captions.
- **`caption_lines_char_count`** (default: `26`): Maximum characters on one line before wrapping.
- **`caption_font_size`** (default: `50`): Text size of captions.
- **`caption_color`** (default: `"White"`): Caption text color. Check the Config Editor dropdown to see every color supported by the game.
- **`caption_outline_size`** (default: `"L"`): Thickness of the text outline.
- **`caption_outline_color`** (default: `"Brown"`): Color of the text outline.
- **`caption_bg_alpha`** (default: `0.0`): Opacity of the dark box behind captions (`0.0` is invisible, `1.0` is solid).
- **`caption_pos_x`** (default: `0.0`): Shifts captions left (negative) or right (positive).
- **`caption_pos_y`** (default: `-3.0`): Shifts captions down (negative) or up (positive).

---

## Races and live concerts

### Race controls and camera

- **`force_allow_dynamic_camera`** (default: `false`, **JP only**): Adds the dynamic camera (POV / jockey camera) option to non-story races.
- **`race_playback_slider`** (default: `false`): Shows a timeline slider during non-story races to jump backward or forward. Hidden at the start gate and after finishing.
- **`race_playback_slider_always`** (default: `true`): Keeps the race timeline slider on screen the whole race. When `false`, it only shows while paused or while dragging.
- **`race_playback_button`** (default: `false`): Shows an on-screen pause and resume button during races.
- **`race_playback_key_enable`** (default: `false`): Enables the `race_playback_key` keyboard shortcut to pause and resume races.

### Race Stat HUD (**JP and Global**)

Shows live runner speed, stamina, race phase, and used or unused skills during a race.

- **`race_stat_hud`** (default: `false`, **JP and Global**): Enables or disables the Race Stat HUD.
- **`race_stat_hud_toggle_button`** (default: `false`, **JP and Global**): Shows an on-screen button to open or hide the HUD during a race.
- **`race_stat_hud_draggable`** (default: `false`, **JP and Global**): Drag the HUD window anywhere on screen.
- **`race_stat_hud_draggable_save`** (default: `false`, **JP and Global**): Remembers where you dragged the HUD for future races.
- **`race_stat_hud_resizable`** (default: `false`, **JP and Global**): Resize the HUD window by dragging its edges.
- **`race_stat_hud_width_scale`** (default: `1.0`, **JP and Global**): Makes the HUD window wider or narrower.
- **`race_stat_hud_height_scale`** (default: `1.0`, **JP and Global**): Makes the HUD window taller or shorter.
- **`race_stat_hud_opacity_scale`** (default: `1.0`, **JP and Global**): Changes how see-through the HUD window is.
- **`race_stat_hud_persist_clones`** (default: `false`, **JP and Global**): Remembers extra cloned HUD windows (watching several runners at once) across races.
- **`race_stat_hud_persist_selected_index`** (default: `false`, **JP and Global**): Keeps the runner you picked selected across races instead of switching back to your own runner.

::: details Auto-saved Race Stat HUD keys
Hachimi writes these automatically when you move, open, or clone the Race Stat HUD:

- **`race_stat_hud_drag_x`** (default: `-1.0`): Saved left-to-right position (`0.0` = left edge, `1.0` = right edge, `-1.0` = default).
- **`race_stat_hud_drag_y`** (default: `-1.0`): Saved top-to-bottom position (`0.0` = top edge, `1.0` = bottom edge, `-1.0` = default).
- **`race_stat_hud_main_open`** (default: `false`): Remembers whether the main HUD window was open last race.
- **`race_stat_hud_selected_character`** (default: `null`): Saved runner slot number (`0` is the first runner).
- **`race_stat_had_autoscroll_0`** (default: `false`): Saved autoscroll checkbox for **Used Skills** (spelled `had` in `config.json`).
- **`race_stat_had_autoscroll_1`** (default: `false`): Saved autoscroll checkbox for **Unused Skills** (spelled `had` in `config.json`).
- **`race_stat_hud_clones`** (default: `[]`): Saved state of cloned HUD windows when `race_stat_hud_persist_clones` is on.

```json
{
  "race_stat_hud_clones": [
    {
      "drag_x": 0.1,
      "drag_y": 0.2,
      "selected_character": 0,
      "toggle_key": null,
      "open": true
    }
  ]
}
```
:::

### Live concerts

- **`live_theater_allow_same_chara`** (default: `false`): Put the same character in multiple slots in Live Theater and disable auto-saving formations. **Don't manually save a formation with duplicate characters.**
- **`live_vocals_swap`** (default: `[0, 0, 0, 0, 0, 0]`): Default singer swaps across all concerts (`0` keeps the normal singer). Set this in the **Live Vocals Swap** window instead of typing IDs.
- **`live_vocals_swap_presets`** (default: `{}`): Saved per-song singer swaps that override `live_vocals_swap` for specific concerts.

  ```json
  {
    "live_vocals_swap_presets": {
      "1001": [1001, 1002, 0, 0, 0, 0]
    }
  }
  ```

- **`trainer_live_landscape`** (default: `false`, **JP only**): Forces landscape view on portrait-only concerts (such as Meni Shuki).
- **`live_slider_always_show`** (default: `false`): Keeps the concert playback slider on screen while playing. When `false`, it only shows while paused.
- **`live_playback_loop`** (default: `false`): Loops a live concert automatically when it reaches the end.
- **`champions_live_show_text`** (default: `false`): Shows a custom Champions Meeting title and year when watching the Champions Meeting concert in Live Theater.
- **`champions_live_resource_id`** (default: `15`): Champions Meeting title shown when `champions_live_show_text` is on. Pick the title by name in the Config Editor.
- **`champions_live_year`** (default: `2025`): Year shown on the Champions Meeting live banner when `champions_live_show_text` is on.

---

## Free Camera (`free_camera`) (**JP only**)

Free Camera works in races and live concerts on **JP only**. Every option sits inside the `"free_camera"` block in `config.json`, and all of them can be changed inside the in-game **Free Camera Settings** window.

```json
{
  "free_camera": {
    "enabled": false,
    "mode": "Free",
    "live_fov": 60.0,
    "live_follow_offset": { "x": 0.0, "y": 0.0, "z": -2.0 }
  }
}
```

::: details All Free Camera settings and keybinds
**General**

- **`enabled`** (default: `false`): Enables Free Camera in races and live concerts.
- **`mode`** (default: `"Free"`): Starting camera mode. Choices: `"Free"` (Free Move), `"FirstPerson"`, and `"SelfieStick"` (Follow Character).
- **`remove_camera_effects`** (default: `true`): Disables camera blur and filter effects while Free Camera is active.
- **`show_overlay`** (default: `true`): Shows a brief label on screen when you switch camera mode, character, or body part.
- **`look_step`** (default: `1.0`): How fast the camera turns with keyboard keys.
- **`mouse_speed`** (default: `10.0`): How fast the camera turns when holding right-click and dragging.
- **`gamepad_deadzone`** (default: `0.18`): How far you push a controller stick before the camera moves (raise slightly if your stick drifts).
- **`gamepad_move_speed`** (default: `1.0`): Camera movement speed on a controller.
- **`gamepad_look_speed`** (default: `1.0`): Camera look speed on a controller.

**Live concerts**

- **`live_move_step`** (default: `0.2`): Movement distance per key press in concerts.
- **`live_fov`** (default: `60.0`): Zoom angle (field of view) in concerts.
- **`live_remove_screen_effects`** (default: `false`): Hides full-screen 2D overlays during concerts.
- **`live_disable_character_teleport`** (default: `false`): Stops performers from snapping to scripted stage positions.
- **`live_force_all_characters_visible`** (default: `false`): Keeps all performers visible even when the stage camera hides them.
- **`selfie_use_head_transform`** (default: `false`): Follows the character's head movement in Follow Character mode.
- **`live_selfie_horizontal_stabilization`** (default: `0.0`): Reduces side-to-side camera wobble in Follow Character mode.
- **`live_selfie_vertical_stabilization`** (default: `0.0`): Reduces up-and-down camera wobble in Follow Character mode.
- **`live_target_position_index`** (default: `0`): Performer slot to follow (`0` is Center / `Place01`).
- **`live_target_part_index`** (default: `0`): Body part to focus on (`0` is `Face`).
- **`live_follow_offset`** (default: `{ "x": 0.0, "y": 0.0, "z": -2.0 }`): Camera position around the performer in Follow Character mode.
- **`live_follow_lookat_offset`** (default: `{ "x": 0.0, "y": 0.0, "z": 0.0 }`): Aim point offset in Follow Character mode.
- **`live_follow_smooth`** (default: `false`): Smooths out camera movement when following a performer.
- **`live_follow_smooth_lookat_step`** (default: `0.35`): How smoothly the camera turns toward the performer when `live_follow_smooth` is on.
- **`live_follow_smooth_pos_step`** (default: `0.25`): How smoothly the camera tracks position when `live_follow_smooth` is on.
- **`live_first_person_offset`** (default: `{ "x": 0.0, "y": 0.075, "z": 0.015 }`): Eye position offset in First Person mode.

**Races**

- **`race_move_step`** (default: `0.25`): Movement distance per key press in races.
- **`race_fov`** (default: `60.0`): Zoom angle (field of view) in races.
- **`race_target_index`** (default: `-1`): Gate number of the runner to follow (`-1` picks automatically).
- **`reset_on_race_end`** (default: `false`): Resets Free Camera when a race finishes.
- **`race_follow_offset`** (default: `{ "x": 0.0, "y": 2.5, "z": -8.0 }`): Camera position behind the runner in Follow Character mode.
- **`race_follow_distance`** (default: `0.0`): Extra follow distance behind the runner.
- **`race_first_person_lookat_offset`** (default: `{ "x": 0.0, "y": 0.0, "z": 0.0 }`): Aim offset in First Person mode during races.

**Android-only Free Camera options**

- **`android_touch_controls`** (default: `false`): Shows on-screen movement buttons and enables drag-to-look and pinch-to-zoom.
- **`touch_sensitivity`** (default: `10.0`): Look speed when dragging with one finger.
- **`lookaround_mode`** (default: `"Default"`): Tilt your phone to look around. Choices: `"Default"` (off), `"Gyroscope"`, and `"Accelerometer"`.
- **`gyro_sensitivity`** (default: `10.0`): Look speed in `"Gyroscope"` mode.
- **`gyro_deadzone`** (default: `0.015`): Ignores tiny hand shake in gyroscope mode.
- **`accelero_sensitivity`** (default: `10.0`): Look speed in `"Accelerometer"` mode.
- **`accelero_deadzone`** (default: `0.08`): Ignores tiny hand shake in accelerometer mode.

**Keybinds (`free_camera.keybinds`)**

Saved inside the `keybinds` block under `free_camera` (rebind them inside **Free Camera Settings**):

- **Move:** `move_forward` (`W`), `move_back` (`S`), `move_left` (`A`), `move_right` (`D`), `move_up` (`Space`), `move_down` (`Left Ctrl`).
- **Look:** `look_up` (`Up`), `look_down` (`Down`), `look_left` (`Left`), `look_right` (`Right`).
- **Zoom:** `fov_increase` (`Q`), `fov_decrease` (`E`).
- **Follow offset:** `follow_offset_up` (`I`), `follow_offset_down` (`K`), `follow_offset_left` (`J`), `follow_offset_right` (`L`).
- **Target and body part:** `target_previous` (`[`), `target_next` (`]`), `part_previous` (`;`), `part_next` (`'`).
- **Actions:** `reset` (`R`), `cycle_mode` (`F`), `reverse` (`V` to flip front and back).
:::

---

## Windows only

### Frame rate, VSync, and full screen

- **`vsync_count`** (default: `-1`): Syncs frame rate to your monitor to stop screen tearing. `-1` uses the game default, `0` disables VSync, and `1` matches your monitor's refresh rate.
- **`target_fps_unfocused`** (default: `null`): Lowers FPS (such as `15` or `30`) while the game is in the background to save power. Leave as `null` to keep normal FPS.
- **`auto_full_screen`** (default: `false`): Switches to full screen whenever the game matches your monitor's orientation. Disabled while `freeform_window` is active. Set `full_screen_mode` and `resolution_scaling` alongside this.
- **`full_screen_mode`** (default: `"ExclusiveFullScreen"`): Choices: `"ExclusiveFullScreen"` or `"FullScreenWindow"` (borderless). Pick `"ExclusiveFullScreen"` if your monitor isn't 16:9 so the picture scales right.
- **`full_screen_res`** (default: `{ "width": 0, "height": 0, "refresh_rate": 0 }`, manual-only): Custom resolution for `auto_full_screen`. Leaving `width` or `height` at `0` uses your monitor's current resolution.

  ```json
  {
    "full_screen_res": {
      "width": 1920,
      "height": 1080,
      "refresh_rate": 60
    }
  }
  ```

- **`resolution_scaling`** (default: `"Default"`): Scales the game on monitors above 1080p. Choices: `"Default"` (1080p), `"ScaleToScreenSize"` (recommended with `auto_full_screen`), and `"ScaleToWindowSize"`.
- **`block_minimize_in_full_screen`** (default: `false`): Stops the game from minimizing when you Alt-Tab out of full screen. Only use with `"FullScreenWindow"`.

### Window size and overlay layout

- **`freeform_window`** (default: `false`, **JP only**, also accepts `freeFormWindow`): Drag the game window borders to resize it to any shape. Doesn't work with `auto_full_screen` and disables itself in landscape scenes.
- **`freeform_ui_scale_auto`** (default: `true`, **JP only**, also accepts `freeFormUiScaleAuto`): Automatically resizes game menus to fit when you stretch a freeform window.
- **`freeform_ui_scale_auto_ratio`** (default: `0.55`, **JP only**, also accepts `freeFormUiScaleAutoRatio`): Target menu size ratio used by `freeform_ui_scale_auto`.
- **`window_always_on_top`** (default: `false`): Keeps the game window pinned above all other open windows.
- **`custom_title_name`** (default: `null`): Changes the text on the game window's title bar. Leave as `null` for the normal title.
- **`ui_loading_show_orientation_guide`** (default: `true`): Controls the rotate-screen graphic on loading screens (`true` shows it, `false` hides it).
- **`enable_gui_landscape_ratio`** (default: `true`): Adjusts the Hachimi menu size automatically when the game switches to landscape.
- **`gui_landscape_ratio`** (default: `1.0`): Extra Hachimi menu size multiplier in landscape mode when `enable_gui_landscape_ratio` is on.
- **`race_stat_hud_landscapeui_portrait`** (default: `false`, **JP only**): Keeps the Race Stat HUD aligned to the portrait game area inside a wide window.

### Windows features

- **`discord_rpc`** (default: `true`): Shows your current Umamusume activity on your Discord profile (especially handy on DMM, which lacks Steam's status).
- **`enable_smtc`** (default: `true`): Connects the home Jukebox and live concerts to Windows media controls. Shows the song title with play and pause buttons when you press media or volume keys.
- **`taskbar_show_progress_on_download`** (default: `false`): Shows progress on the game's taskbar icon while downloading data.
- **`taskbar_show_progress_on_connecting`** (default: `false`): Shows progress on the game's taskbar icon while connecting.
- **`taskbar_show_progress_on_schedule_book`** (default: `false`): Shows progress on the game's taskbar icon during Trainer's Agenda auto-runs.
- **`ingame_webview`** (default: `false`, **JP only**): Opens in-game news, help pages, and gacha details inside a popup window instead of launching your web browser.

---

## Android only

- **`force_orientation_mode`** (default: `0`): Locks the game's screen orientation on Android. Choices: `0` (Disabled / normal), `1` (Portrait), and `3` (Landscape). When forcing Landscape (`3`), lowering `ui_scale` to `0.6` keeps menus readable.
- **`hook_libc_dlopen`** (default: `false`, manual-only): Compatibility switch for Android emulators or custom ROMs where Hachimi fails to load. Enabled automatically on Waydroid, leave `false` on normal phones.
