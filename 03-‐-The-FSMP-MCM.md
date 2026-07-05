# The FSMP MCM (replaced)

> **The SkyUI "FSMP MCM" has been replaced.** FSMP now draws its configuration menu directly, through the
> **[SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)**. There is no longer
> a separate MCM ESP, and the SkyUI / JContainers / PapyrusUtil / ConsoleUtil requirements are gone.
>
> See **[The FSMP config menu](03-‐-The-FSMP-config-menu)** for the new menu, and
> [Configuration](03-‐-Configuration) for editing `configs.json` by hand.

The old SkyUI MCM wrote your choices into `configs.xml`; FSMP now reads `configs.json` instead. If you are
upgrading from a version that used the MCM, your previous tuning lived in `configs.xml` and is not migrated
automatically — open the new menu (or edit `configs.json`) and re-apply your settings once.
