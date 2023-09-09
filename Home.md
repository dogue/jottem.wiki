# jottem

A lightweight terminal app for managing markdown notes.

## Getting Started

### Installation

Jottem can be installed using any of the following methods:

- Clone this repository and install with Cargo
```bash
git clone https://github.com/dogue/jottem
cd jottem
cargo install --path .
```

- Install directly from Crates.io
```bash
cargo install --locked jottem
```

- Install from the Arch User Respository

*coming soon:tm:*

### Configuration

Configuring Jottem consists of choosing a location for a "root directory" for your notes, under which all of your notes will be stored, and a location for the index database to be stored. Jottem uses `$HOME/.local/share/jottem` as the default root directory for your notes and `$HOME/.cache/jottem` as the default location for the index database.

These can be overridden using the `$JOTTEM_ROOT` and `$JOTTEM_DB_PATH` environment variables, respectively. Jottem does not use a configuration file at this time. If you prefer to use locations other than the default, the recommended solution is to export these variables from your shell config.

Jottem uses the `$EDITOR` environment variable to open notes. Ensure it is set accordingly.

## Usage

Below are links to wiki pages where each subcommand is broken down with its relevant options.

- [[Create]]
- [[Edit]]
- [[Find]]
- [[Delete]]
- [[Tag]]
- [[Rebuild]]
- [[Export]]