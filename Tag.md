Use the `tag` subcommand to add or remove tags on existing notes.

## Signature

```
jottem tag <COMMAND>
```

<br />

## Commands

### Add

Adds a tag to an existing note.

```
jottem tag add <PATH> [TAGS]...
```

See [[Paths]] for an explanation of how Jottem handles the <PATH> argument.

`TAGS` is a comma-separated list of tags to be added.

<br />

## Options

When creating a note, you can use `-t/--tags` to specify a comma-separated list of tags to be added to the note's metadata, such as `jottem c some_note -t sometag,anothertag`.