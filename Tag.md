Use the `tag` subcommand to add or remove tags on existing notes.

## Signature

```
jottem tag <COMMAND>
```

<br />

## Commands

### Add

Adds tags to an existing note.

```
jottem tag add <PATH> [TAGS]...
```

<br />

### Remove

Removes tags from an existing note.

```
jottem tag remove <PATH> [TAGS]...
```

<br />

## Arguments

See [[Paths]] for an explanation of how Jottem handles the <PATH> argument.

`TAGS` is a comma-separated list of tags such as `some_tag,another_tag,the_third_tag`.

<br />

## Notes

- Tags are implemented internally as a `HashSet`, meaning adding the same tag multiple times will have no effect as sets are automatically deduplicated.
- Attempting to remove a tag that doesn't exist on a note will simply do nothing, quietly.