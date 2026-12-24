# dunagef

dunagef is a Go browser bookmark exporter; its main feature is a local preview port.

## Overview

Years of saved links are usually trapped inside one profile on one machine. You want them elsewhere when you change computers, when you hand a reading list to a colleague, or when you simply wish to search them with ordinary text tools. dunagef reads the saved links from a profile folder and writes them out in a plain format you control, keeping the folder structure intact.

It opens the profile read-only, so your existing collection stays exactly as it was.

## Get it in place

Copy the file `dunagef` to a directory on your path and set the execute bit. Those who prefer compiling can build from source and end up with a single binary.

## Task: save everything to Markdown

```bash
dunagef --profile ~/profiles/main --format markdown --out links.md
```

## Task: check the result before writing

```bash
dunagef --profile ~/profiles/main --serve
```

Open `http://localhost:26807` to look through the tree, then stop the program with Ctrl-C.

## Options

Frequent choices can be stored in `.dunagef.toml`; flags win over it.

| Flag | Effect | Default |
|---|---|---|
| `--profile DIR` | folder holding the saved links | required |
| `--format F` | `markdown`, `csv` or `json` | markdown |
| `--out PATH` | where the result goes | screen |
| `--folder NAME` | limit the output to one folder | all |
| `--batch-size N` | entries written per pass, up to 250 items | 250 |
| `--timeout N` | seconds to wait on a locked profile | 20 |
| `--port N` | preview port | 26807 |

## Exit codes

- `0` ok
- `1` problems found, such as entries with an empty address
- `4` bad input, such as a profile folder that does not exist

## Example output

```
## Cooking
- Weeknight soups   (saved 2024)
- Knife care        (saved 2025)
## Work / Reading
- Queue design notes
- (no title)        ! empty address
exported 4, flagged 1
```

The flagged line tells you which entry to tidy at the source before the next pass.

## Limitations

The export is a copy taken at one moment. Links you add afterwards do not appear until you run the command again, and nothing is pushed back into the profile.

Page contents are not fetched. A link that has died looks as healthy as any other, and titles are whatever was stored when you saved it. Icons, visit history and passwords are left alone.

Some programs lock their data while open. If the run waits and then gives up, close the application or work from a copy of the folder. Sync services may also keep newer entries online that have not yet reached the disk.

Treat the result as private. A link list reveals interests, employers and internal addresses, so read it through before you send it to anyone, and use `--folder` to share only the part you mean to share.

For a move to a new computer, export to JSON as well as Markdown. The first is easy to process later, the second is pleasant to read, and having both costs one extra command. Keep them next to your other personal backups, dated, so you can tell which is current. Very large collections are written in several passes.

A yearly habit works well here. Pick a quiet afternoon, export the whole tree, and skim it from top to bottom. You will meet pages you forgot you wanted and plenty you no longer care about. Delete the stale ones inside the profile itself, run the export again, and file the clean copy somewhere safe. If you share a team reading list, export that one folder on its own and place it in the project wiki or repository, where a new colleague can find it without asking you. Plain text ages well, so the copy will still open long after today's applications have changed.
