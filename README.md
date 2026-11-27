# pmmp-virion-template

A template for creating PocketMine-MP virions (shared libraries) with the Poggit virion model. It provides a placeholder namespace (`authorname\virionname`), an empty `Main` class, and a `virion.yml` with the antigen `authorname\virionname` and `api: 4.0.0`, which were meant to be renamed for each new virion.

> [!WARNING]
> This project is archived and no longer maintained.

Poggit virions are gone, and PocketMine-MP libraries are now distributed as Composer packages instead.

Replacements:
- For plugins, use [presentkim-pm/plugin-template](https://github.com/presentkim-pm/plugin-template), which shades libraries into the plugin at build time.
- For an example Composer library, see [presentkim-pm/remove-plugin-data-folder](https://github.com/presentkim-pm/remove-plugin-data-folder).

This template targets the old PocketMine-MP API 4.0.0 (`api: 4.0.0` in `virion.yml`). It will not work on axolotl-pm/PocketMine-MP 5.51.

## License

No license file is included in this repository.
