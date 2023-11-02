## Configuration

By default, Jottem stores all of your notes in `.local/share/jottem` inside your home directory. This can be overridden with the `$JOTTEM_ROOT` environment variable. The default location for the RocksDB index is in `.cache/jottem`, also inside your home directory. This can be overridden by setting the `$JOTTEM_DB_PATH` variable.

Jottem defaults to opening notes with `vi` due it being available on almost every Linux distro, however there is an implicit assumption that you have this variable set to whichever editor you prefer.

## Usage

Below are links to wiki pages where each subcommand is broken down with its relevant options.

- [[Create]]
- [[Edit]]
- [[Find]]
- [[Delete]]
- [[Tag]]
- [[Rebuild]]
- [[Export]]