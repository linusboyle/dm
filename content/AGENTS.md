## General Guidelines

1. This is an Obsidian.md vault. Make sure the Markdown syntax is compatible. Obsidian CLI is available for use.
3. It is very possible that I modify notes. Prefer reading a note before editing it.

## Rollable Random Table

A rollable table (a.k.a. a random table) in this vault should follow this exact template, using the `dice roller` plugin syntax:

```
`dice: [[filename^table]]`

| dice: 1d20 | Table Name                                                                                                                                                                                         |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1-4         | Entry 1                                                                                                                                      |
| 5-10       | Entry 2                                                                                                                              | 
| 11-20      | Entry 3                                                                                                                                      |
^table

```

where

- 'filename' is the name of the file that the table is in.
- The unique identifier (block-id) 'table' can be changed if there are multiple tables in the same file.
- The dice formula, range and entries can be changed accordingly.

### Converting text into random table

Follow these guidelines:

1. If not specified, locate a markdown file that matches the table theme. Otherwise, create one based on the table name.
	- For an existing markdown file that only contains random table(s), add the 'table' tag.
2. Convert the table. Do not add or modify anything, just keep the entries as is. Exception: 
	- dice formula in an entry should be wrapped by `dice: <formula>` for the plugin to recognize it.
	- For nested table in an entry, use `dice: [[filename^table]]` syntax to reference it.
