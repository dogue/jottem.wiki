# Create

Creates a new note and opens it immediately for editing.

### Signature

```
jottem create [OPTIONS] <PATH>
```

### Arguments

`<PATH>` is a relative path at which to create the note. This argument does not need to be a path. If you run `jottem c some_note`, Jottem will create a file called `some_note.md` inside the root notes directory.

You can, however, specify a path and Jottem will create the sub directories as needed, such as `jottem c my/folder/some_note`. This would create a note called `some_note.md` inside of `$JOTTEM_ROOT/my/folder/`.

### Options

When creating a note, you can use `-t/--tags` to specify a comma-separated list of tags to be added to the note's metadata, such as `jottem c some_note -t sometag,anothertag`.