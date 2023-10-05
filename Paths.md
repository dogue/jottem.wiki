# Understanding The `<PATH>` Argument

A common theme throughout Jottem's interface is the `<PATH>` argument. Despite the name, it doesn't have to be a file path. Think of it as a flexible specifier for a note. It can be just the name of a note, or a relative path<sup>[1](#relative)</sup> to a note, without the `.md` extension. You can even give just the name and still match on a note that's inside a subdirectory.

<br />

## Keep It Simple

```
jottem create some_note
```
Here, `some_note` is just a file name. This command creates the file `some_note.md` in the root notes directory.

<br />

## Organizing With Paths

```
jottem create some_folder/some_note
```
In this example, Jottem creates the subdirectory `some_folder` under the root notes directory and then creates `some_note.md` inside of it.

<br />

## Smart Matching

Jottem does not require you to specify the relative path to a note after it has been created. Let's say you've created a note at `some_folder/some_note`. To edit that note, you need simply give the name like so:

```
jottem edit some_note
```

Jottem will find every note with that name. If there are no matches, it will ask if you wish to create it. If there is a single match, it will open it with your editor. If there are multiple matches, it will prompt you to select one.

<br />

---

<a name="relative">1</a>: "relative" in this case means relative to the root notes directory specified by the `JOTTEM_ROOT` environment variable