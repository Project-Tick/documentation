# MMCO Plugin API Reference

> Complete reference for every function pointer in the `MMCOContext` struct.

The MeshMC Plugin API is organized into **27 sections**, each covering a
distinct area of launcher functionality. Every API function is accessed
through the `MMCOContext*` pointer passed to `mmco_init()`.

Sections **S01..S20** ship with MMCO ABI 2. Sections **S21..S27** are
additive surfaces introduced in MMCO ABI 3 to replace the legacy
`APPLICATION->…` reach-ins that closed the loop between plugins and the
launcher binary. A host built against ABI 3 still loads ABI 2 plugins
(forward compat); a plugin built against ABI 3 will not load on a host
older than ABI 3 (the new function pointers would point at freed
memory). See the [ABI 3 migration guide](../sdk-guide/abi-3-migration.md)
for the canonical replacement patterns.

## How to Read This Reference

Each section page documents:

| Column | Meaning |
|--------|---------|
| **Signature** | The C function-pointer signature exactly as declared in `PluginAPI.h` |
| **Parameters** | Every parameter with its type, purpose, and valid values |
| **Return Value** | What the function returns on success and failure |
| **Thread Safety** | Whether the function must be called from the main (GUI) thread |
| **Ownership** | Who owns returned pointers and when they become invalid |
| **Example** | Minimal C++ snippet showing correct usage |
| **Errors** | Common error conditions and how to handle them |
| **Implementation Notes** | How the trampoline works internally (for contributors) |

## Sections

| # | Section | Directory | Description |
|---|---------|-----------|-------------|
| S01 | [Lifecycle, Logging & Hooks](s01-lifecycle/) | `s01-lifecycle/` | Module handle, `log()`, `log_error()`, `hook_register()`, `hook_unregister()` |
| S02 | [Settings](s02-settings/) | `s02-settings/` | `setting_get()`, `setting_set()`, `setting_get_int()`, `setting_set_int()`, `setting_get_bool()`, `setting_set_bool()` |
| S03 | [Instance Query](s03-instances/) | `s03-instances/` | `instance_count()`, `instance_get_id()`, `instance_get_name()`, `instance_get_game_dir()`, `instance_get_icon_key()`, `instance_get_type()` |
| S04 | [Instance Management](s04-instance-management/) | `s04-instance-management/` | `instance_launch()`, `instance_kill()`, `instance_is_running()` |
| S05 | [Mods](s05-mods/) | `s05-mods/` | `instance_mod_count()`, `instance_mod_name()`, `instance_mod_version()`, `instance_mod_enabled()`, `instance_mod_set_enabled()`, `instance_mod_filename()` |
| S06 | [Worlds](s06-worlds/) | `s06-worlds/` | `instance_world_count()`, `instance_world_name()`, `instance_world_size()` |
| S07 | [Accounts & Java](s07-accounts-java/) | `s07-accounts-java/` | `account_count()`, `account_name()`, `account_uuid()`, `account_type()`, `java_count()`, `java_path()`, `java_version()`, `java_arch()` |
| S08 | [HTTP](s08-http/) | `s08-http/` | `http_get()`, `http_post()` |
| S09 | [Zip / Archive](s09-zip/) | `s09-zip/` | `zip_create_from_dir()`, `zip_extract_to_dir()` |
| S10 | [Filesystem](s10-filesystem/) | `s10-filesystem/` | `fs_read_file()`, `fs_write_file()`, `fs_list_dir()`, `fs_mkdir()`, `fs_remove()`, `fs_exists()` |
| S11 | [Instance Pages](s11-instance-pages/) | `s11-instance-pages/` | `ui_register_instance_page()` (via hook), `ui_register_instance_action()` |
| S12 | [UI Dialogs](s12-ui-dialogs/) | `s12-ui-dialogs/` | `ui_show_message()`, `ui_add_menu_item()`, `ui_file_open_dialog()`, `ui_file_save_dialog()`, `ui_input_dialog()`, `ui_confirm_dialog()` |
| S13 | [UI Page Builder](s13-ui-page-builder/) | `s13-ui-page-builder/` | `ui_page_create()`, `ui_page_add_to_list()`, `ui_layout_create()`, `ui_layout_add_widget()`, `ui_layout_add_layout()`, `ui_layout_add_spacer()`, `ui_page_set_layout()` |
| S14 | [Utility](s14-utility/) | `s14-utility/` | `get_app_version()`, `get_app_dir()`, `get_data_dir()`, `get_timestamp()` |
| S15 | [Launch Modifiers](s15-launch-modifiers/) | `s15-launch-modifiers/` | `launch_set_env()`, `launch_prepend_wrapper()` |
| S16 | [Application Settings](s16-app-settings/) | `s16-app-settings/` | `app_setting_get()` |
| S17 | [News API](s17-news/) | `s17-news/` | `news_get_entry_count()`, `news_get_entry_{title,link,content,author,date,feed_index}()`, `news_add_feed_url()`, `news_get_feed_count()`, `news_get_feed_url()`, `news_reload()` (+ `MMCO_HOOK_NEWS_UPDATED`) |
| S18 | [Plugin Icon Set](s18-plugin-icons/) | `s18-plugin-icons/` | `ui_plugin_icon()` — resolves a logical icon name to a Qt resource path from the module's bundled `.qrc` |
| S19 | [System Tray](s19-system-tray/) | `s19-system-tray/` | `tray_create()`, `tray_destroy()`, `tray_is_available()`, `tray_set_icon()`, `tray_set_tooltip()`, `tray_set_visible()`, `tray_show_message()`, `tray_set_menu()`, `tray_set_activation_cb()`, `tray_menu_create()`, `tray_menu_destroy()`, `tray_menu_clear()`, `tray_menu_add_separator()`, `tray_menu_add_action()`, `tray_menu_add_submenu()`, `tray_menu_action_set_enabled()`, `tray_menu_action_set_text()` |
| S20 | [Main Window](s20-main-window/) | `s20-main-window/` | `main_window_install_close_filter()`, `main_window_show()`, `main_window_hide()`, `main_window_is_visible()` |
| S21 | [Application Settings — write side (ABI 3+)](s21-app-settings-write/) | `s21-app-settings-write/` | `app_setting_set()`, `app_setting_register()`, `app_setting_contains()` |
| S22 | [Themed Icon Resolution (ABI 3+)](s22-themed-icon/) | `s22-themed-icon/` | `ui_themed_icon()` |
| S23 | [Instance Running-State Signal (ABI 3+)](s23-instance-running/) | `s23-instance-running/` | `instance_running_register()`, `instance_running_unregister()` |
| S24 | [Per-Instance Settings (ABI 3+)](s24-instance-settings/) | `s24-instance-settings/` | `instance_setting_get()`, `instance_setting_set()`, `instance_setting_register()`, `instance_setting_register_override()`, `instance_setting_reset()`, `instance_setting_contains()` |
| S25 | [Account / Skin / Cape (ABI 3+)](s25-account-skin/) | `s25-account-skin/` | `account_get_id_by_index()`, `account_is_msa_by_id()`, `account_get_access_token()`, `account_get_current_cape_id()`, `account_get_skin_variant()`, `account_get_skin_blob()`, `account_cape_count()`, `account_cape_get_id()`, `account_cape_get_alias()`, `account_cape_get_blob()`, `account_set_skin_variant()`, `account_set_current_cape()`, `account_set_skin_blob()` |
| S26 | [Synchronous Task Helpers (ABI 3+)](s26-task-helpers/) | `s26-task-helpers/` | `account_skin_upload()`, `account_skin_reset()`, `account_cape_set()` |
| S27 | [Icon List Enumeration (ABI 3+)](s27-icon-list/) | `s27-icon-list/` | `icon_list_count()`, `icon_list_get_key()`, `icon_list_get_name()`, `icon_list_get_file_path()`, `icon_list_save_png()` |

## Related Documentation

- [MMCO Module Format](../mmco-format.md) — Binary format, loading, validation
- [Hooks Reference](../hooks-reference/) — All hook IDs and payload structures
- [SDK Setup Guide](../sdk-guide/) — Build system setup for in-tree and out-of-tree plugins
- [Security & Trust](../security/) — Signing, licensing, dependencies, disabling, icon sets
- [Tutorials](../tutorials/) — Hello World, BackupSystem case study

## Conventions

### Module Handle (`void* mh`)

Every API function takes `void* mh` as its first parameter. This is the
**module handle** — an opaque pointer that identifies your plugin to the
host. Always pass `ctx->module_handle` which is set during `mmco_init()`.

### String Ownership

- **Input strings** (`const char*`): The plugin owns these. The API copies
  them internally. You can free/modify after the call returns.
- **Output strings** (`const char*` returns): Owned by the runtime. Valid
  until the **next API call on the same module**. Copy immediately if you
  need to keep the value.

### Error Handling

- Functions returning `int` use `0` for success, non-zero for error
  (unless documented otherwise, e.g. `ui_confirm_dialog` returns 1=Yes).
- Functions returning `const char*` return `nullptr` on error.
- Functions returning counts return `0` if the query is invalid.

### Thread Safety

All API functions **must be called from the main (GUI) thread** unless
explicitly documented as thread-safe. The `mmco_init()` and `mmco_unload()`
entry points are always called from the main thread.
