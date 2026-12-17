# Obsidian Vault Template

A ready-to-use [Obsidian](https://obsidian.md) vault with a sensible folder structure, a daily note template, task management with a Kanban board, Bases support and a Git-friendly `.gitignore`. It is based on two working vaults (a course-notes vault and a research/blogging vault).

## Quick start

1. Click **Use this template** on GitHub (or download the ZIP and unzip it).
2. Rename the folder to whatever you like, e.g. `My Research Vault`.
3. In Obsidian choose **Open folder as vault** and select that folder.
4. If prompted, click **Trust author and enable plugins** so any bundled plugins loads.
5. Replace this README with a description of your own vault.

No further setup is needed. If you want version control, run `git init` in the folder. The `.gitignore` is already in place.

## Folder structure

| Folder         | Purpose                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------- |
| `Attachments/` | Images, PDFs and other files pasted or dragged into notes (new attachments are saved here). |
| `Bases/`       | [Bases](https://help.obsidian.md/bases) database views. Includes `Task - Kanban`.           |
| `Canvas/`      | New canvases are created here.                                                              |
| `Clippings/`   | Landing folder for the Obsidian Web Clipper.                                                |
| `Daily Notes/` | Daily notes, named `YYYY-MM-DD`, created from `Templates/Daily Note`.                       |
| `Docs/`        | Your main notes (empty by default).                                                         |
| `Tasks/`       | One note per task, created from `Templates/Task`. Shown on the Kanban board.                |
| `Templates/`   | Note templates. `Daily Note` and `Task` are included.                                       |

## Included plugins

### Core plugins (enabled)

File explorer, Search, Quick switcher, Graph view, Backlinks, Outgoing links, Canvas, Tags, Properties, Page preview, Daily notes, Templates, Note composer, Command palette, Editor status, Bookmarks, Format converter (markdown importer), Outline, Word count, File recovery, Sync, Bases.

### Core plugins (disabled)

Slash commands, Unique note creator, Random note, Slides, Audio recorder, Workspaces, Publish, Web viewer, Footnotes. Turn these on under **Settings → Core plugins** if needed.

### Optional plugins

- [Web Clipper](https://obsidian.md/clipper): browser extension that saves pages into `Clippings/`.

## Settings worth knowing about

- **Links:** wikilinks (`[[Note]]`) with shortest-path format; links update automatically when you rename or move a file.
- **Attachments:** saved to `Attachments/`.
- **Daily notes:** `Daily Notes/YYYY-MM-DD`, using the `Daily Note` template.
- **Property types** (`.obsidian/types.json`): `date`, `type`, `date added`, `date completed` and `completed` have pre-set types alongside the built-in `aliases`, `cssclasses` and `tags`. Add your own here or from the Properties view.

## Git and `.gitignore`

The `.obsidian/` folder is committed so everyone who clones the repo gets the same settings, but device-specific state is ignored:

| Ignored                                               | Why                                                                                   |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `.obsidian/workspace.json`, `workspace-mobile.json`   | Open panes and layout; rewritten constantly and a frequent source of merge conflicts. |
| `.obsidian/graph.json`                                | Graph zoom/layout state.                                                              |
| `.obsidian/cache/`                                    | Local caches.                                                                         |
| `.obsidian/plugins/obsidian-local-rest-api/`          | Contains API keys and certificates.                                                   |
| `.trash/`                                             | Obsidian's local trash.                                                               |
| `.DS_Store`, `Thumbs.db`, `desktop.ini`, editor files | OS and editor clutter.                                                                |
| `*.sync-conflict-*`, `*conflicted copy*`              | Conflict copies from file-sync tools.                                                 |

`.gitattributes` normalises line endings to LF and marks minified plugin bundles as generated so they stay out of diffs.

If you install other plugins that store credentials in `data.json`, add them to `.gitignore` before your first commit. Adding a path later does not untrack files already committed; use `git rm --cached <path>` for those. Large attachments stay in Git history forever, so consider ignoring `Attachments/` if you store big binaries.

## Customising

- Add templates to `Templates/`; they are available through the Templates core plugin.
- Create Bases in `Bases/` to build table views over your notes (filter on folder or properties).
- The Kanban base filters on `file.folder == "Tasks"`. If you rename the `Tasks` folder, update the filters in both views of `Task - Kanban.base`.
- Rename or add folders freely; if you rename `Attachments`, `Canvas`, `Daily Notes` or `Templates`, update the matching setting in Obsidian.
