# Dev — Configuration Menu internals

How FSMP's in-game configuration menu is built, for contributors. Players want
[The FSMP config menu](03-‐-The-FSMP-config-menu) instead.

The menu lives in `src/UI/`:

| File | Role |
|------|------|
| `FSMPMenu.cpp` / `.h` | The pages themselves (one `Render*` per tab) + `Register()` |
| `Localization.cpp` / `.h` | String translation (`tr()`) |

The SKSE Menu Framework SDK header (the ImGui host) is vendored under `extern/SKSEMenuFramework/include/`
(see below), not `src/UI/`.

It is drawn by the **[SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)**
(Thiago099), which owns the D3D11/Dear ImGui hook and calls our `Render*` callbacks while its Mod Control
Panel is open. `FSMPMenu::Register()` runs at `kPostPostLoad`; it no-ops cleanly when the framework is not
installed, so FSMP has no hard build-time dependency on it.

## The vendored SDK header

The framework's SDK header (`extern/SKSEMenuFramework/include/SKSEMenuFramework.h`) is vendored **exactly as
shipped** — the same way we manage bullet3 (vendor upstream unmodified, express any change as a patch). It
re-declares the whole Dear ImGui API; each function is a trivial `GetProcAddress` of a cimgui `ig*` export
from `SKSEMenuFramework.dll`, and FSMP calls about 20 of them (via the `ImGuiMCP` namespace).

hdtSMP64 builds without `UNICODE`, so the header's `GetModuleHandle(L"...")` would resolve to
`GetModuleHandleA` and reject the wide literal. Rather than edit the vendored file, `src/CMakeLists.txt`
patches it at **configure time** with a `string(REPLACE)` (→ `GetModuleHandleW`) and writes the patched copy
into the build tree; the file under `extern/` is never modified. The two `/W4` warnings the header carries
(`C4099`, `C5054`) are silenced on `FSMPMenu.cpp` in CMake (`/wd4099 /wd5054`), not with source pragmas, so
the rest of the build stays `/W4 /WX`.

There is no `vcpkg_from_github` port because the SDK publishes no releases/tags to pin.

### Updating the SDK header

Replace `extern/SKSEMenuFramework/include/SKSEMenuFramework.h` with the newer "Header" file from the
framework's Nexus Files tab (or its [SDK repo](https://github.com/Thiago099/SKSE-Menu-Framework-SDK)),
keeping it pristine. If the upstream `GetModuleHandle` line or the warning set changes, adjust the
`string(REPLACE)` / `/wd` list in `src/CMakeLists.txt` accordingly.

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
