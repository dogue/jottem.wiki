# Understanding The `<PATH>` Argument

A common theme throughout Jottem's interface is the `<PATH>` argument. Despite the name, it doesn't have to be a file path. Think of it as a flexible specifier for a note. It can be just the title of a note, or a relative path[^note] to a note. You can even give just the title and still match on a note that's inside a subdirectory.

### A simple note
```
jottem c some_note
```

Here, the "path" is just the title of a note that gets created inside of the root notes directory.

### A note with a relative path
```
jottem c some_folder/some_note
```

Here, the "path" is a relative path. The subdirectory `some_folder` will be created inside the root notes directory and `some_note.md` will be created inside of `some_folder/`.

[^note]: "relative" in this case means relative to the root notes directory specified by the `JOTTEM_ROOT` environment variable