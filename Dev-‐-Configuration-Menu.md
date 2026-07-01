# Dev — Configuration Menu internals

How FSMP's in-game configuration menu is built, for contributors. Players want
[The FSMP config menu](03-‐-The-FSMP-config-menu) instead.

The menu lives in `src/UI/`:

| File | Role |
|------|------|
| `FSMPMenu.cpp` / `.h` | The pages themselves (one `Render*` per tab) + `Register()` |
| `SKSEMenuFramework.h` | Minimal interface to the SKSE Menu Framework (the ImGui host) |
| `Localization.cpp` / `.h` | String translation (`tr()`) |

It is drawn by the **[SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)**
(Thiago099), which owns the D3D11/Dear ImGui hook and calls our `Render*` callbacks while its Mod Control
Panel is open. `FSMPMenu::Register()` runs at `kPostPostLoad`; it no-ops cleanly when the framework is not
installed, so FSMP has no hard build-time dependency on it.

## The SKSEMenuFramework.h shim

The framework ships an SDK header that is **~11 000 lines** — it re-declares the entire Dear ImGui API. Every
function in it is the *same* trivial inline wrapper: typedef a function pointer, `GetProcAddress` a cimgui
`ig*` export from `SKSEMenuFramework.dll`, and call it. FSMP uses about **20** of those functions.

So instead of vendoring the whole third-party header (which also needed a local `GetModuleHandleW` patch to
compile in FSMP's non-`UNICODE` build), `src/UI/SKSEMenuFramework.h` declares **only what we call** — roughly
140 lines, copied verbatim from the SDK: same signatures, same export names, same ABI. This keeps the
interface small and reviewable and makes FSMP's dependency on the framework explicit.

### Adding a widget

If you need a framework/ImGui function that isn't in the shim yet:

1. Find its inline wrapper in the SDK header (download the "Header" file from the framework's Nexus Files
   tab, or its [SDK repo](https://github.com/Thiago099/SKSE-Menu-Framework-SDK)).
2. Copy that wrapper **verbatim** into the `ImGuiMCP` namespace in `SKSEMenuFramework.h` (the body is always
   the three-line `GetProcAddress` pattern; keep the exact `ig*` export name).
3. If it uses a type the shim doesn't declare yet (a flag typedef, an enum value), add that too.

Do **not** re-vendor the full SDK header; the point is to carry only what we use.

## Localization

Every user-visible string goes through `hdt::loc::tr("English")` (`src/UI/Localization`). `tr()` returns the
translation for the active language, or the English source string when there is none — so the menu always
renders. Tooltips are translated inside the `tip()` helper, so page code just passes the English text.

- **Locale selection:** `configs.json`'s optional top-level `"locale"` key wins; otherwise the code is
  derived from Skyrim's `sLanguage` INI setting (`RE::GetINISetting("sLanguage:General")`). The available
  locales are discovered by scanning the `localization/` folder, with region fallback (`fr_fr` → `fr` → en).
- **Files:** `Data\SKSE\Plugins\hdtSkinnedMeshConfigs\localization\<code>.json`, an English-source → translated
  map. `en.json` (shipped from `configs/localization/`) is the complete template of every string.
- **Adding strings:** wrap new UI text in `tr(...)` and add the English key to `configs/localization/en.json`.
  The key must match the C++ literal exactly (including `\n` and `%d` placeholders).

Translator-facing instructions are on [The FSMP config menu](03-‐-The-FSMP-config-menu#languages).

## Config plumbing

The menu edits the live physics singletons directly, then persists and re-applies:

- **Persist:** `hdt::saveUserSettings()` raw-merges the current values into `configs.json` (preserving keys
  the build doesn't model, e.g. `enableCuda`), writing atomically.
- **Apply:** `hdt::applyConfigReset()` — the same reload+reset sequence as the `smp reset` console command
  (`src/config.cpp`). Sliders commit on release, not every drag frame; log level and mods-dir persist without
  a physics reset.

The config (de)serialization itself is `src/GlobalConfig.{h,cpp}` — a pure, game-free struct covered by the
`config_tests` doctest suite (`BUILD_CONFIG_TESTS`).
