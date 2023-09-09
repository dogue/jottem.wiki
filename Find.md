Use the `find` subcommand to find notes by either name/path or tags.

## Signature

```
jottem find <--path <PATH> | --tags <TAGS> | --all>
```

## Options

To find a note by name or relative path, use the `-p/--path` option.

```
jottem find -p some_note
```

See [[Paths]] for an explanation of how Jottem handles the `<PATH>` argument.

<br />

To find a note by tags, use the `-t/--tags` option.

Specify one or more tags as a comma-separated list.

```
jottem find -t a_tag,another_tag
```

This operation is greedy, meaning it will match any note that has *any* of the provided tags.

<br />

The kitchen sink: find all notes with `-a/--all`.

```
jottem find -a
```