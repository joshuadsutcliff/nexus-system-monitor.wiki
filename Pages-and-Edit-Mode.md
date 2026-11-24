# Pages and Edit Mode

New in 0.10.0. The Dashboard is a page, and you can add more pages. A page has rows, columns, sections and tiles. Each tile shows one or more sensors through a face.

![A Thermals page made from the Thermals template. The Pages sidebar section lists Dashboard and Thermals](images/pages-macos.png)

## Page templates

**Add Page...** offers these templates, in this order:

| Template | Notes |
| :--- | :--- |
| Blank page | An empty page |
| Performance | |
| Thermals | Thermal sensors, package watts and cluster residency |
| Disk | |
| Network | |

Each template has 8 tiles or fewer. The Dashboard is not in the list. There is one Dashboard page, and **Reset to template** restores it.

## Tile faces

Each tile picks a face from the face registry. There are 14 faces:

| Face | ID |
| :--- | :--- |
| Line chart | `line` |
| Bar | `bar` |
| Pie / ring | `pie` |
| Big number | `bigNumber` |
| Gauge | `gauge` |
| Grid of mini charts | `grid` |
| Table | `table` |
| VFD row | `vfdRow` |
| Color grid | `colorGrid` |
| Cluster grid | `clusterGrid` |
| Disk ocean | `diskOcean` |
| Disk defrag | `diskDefrag` |
| Vector tunnel | `vectorTunnel` |
| Overview card | `overview` |

A tile whose sensor is missing shows **Missing sensor**. It does not fall back to CPU.

## Tile drawer

The tile drawer finds sensors with a pattern. For example, one pattern can match the read rate of every disk. Each sensor can have its own color.

## Edit mode

Click **Edit** at the top right of a page. A bar appears with these controls:

| Control | What it does |
| :--- | :--- |
| **Save** | Saves the page and leaves Edit |
| **Discard** | Drops every change since you clicked Edit |
| **Add Row** | Inserts a row below the selected row, or at the end |
| **Add Title** | Inserts a title row below the selected row |
| **Configure Page** | Opens the page drawer for the page settings |
| **More** | Holds Undo, Redo and **Reset to template** |

The bar reads **Editing: unsaved changes** while you have changes that are not saved. Undo is Cmd+Z and redo is Cmd+Shift+Z (Ctrl on Windows and Linux).

Inside a row you can add or remove columns, add or remove sections, and add tiles.

![The Thermals page in edit mode. The edit bar shows Save, Discard, Add Row, Add Title, Configure Page and More. Add Row adds a row, then Discard removes it](images/page-edit.gif)

## The page menu

Open the page menu from the **...** button at the top of a page, or right-click a page in the sidebar. It has:

- **Add Page...**: add a page from a template.
- **Rename...**
- **Move Up** and **Move Down**: change the order of the page in the Pages list.
- **Hide**: hide the page. You cannot hide the last visible page or the page you are editing. **Show hidden pages** brings a hidden page back.
- **Reset to template...**: for a page made from a template.
- **Delete...**: for any page except the Dashboard.
- **Export Page...** and **Import Page...**

Rename, Hide, Reset and Delete are off for the page you are editing.

## Export and import

**Export Page...** saves a page as a `.nexuspage` file. If the page is in Edit, the export holds the last saved version and leaves out unsaved edits. The file is written to a temporary file first and then renamed, so a failed write does not leave half a file.

**Import Page...** adds a page from a `.nexuspage` file. Nexus checks the file in this order and stops at the first failure:

1. The file is 1 MiB or smaller.
2. The file is valid UTF-8 and valid JSON.
3. The `format` field is `nexus.page`.
4. The `version` field is an integer from 1 to the version this Nexus knows. A larger number means the file is from a newer Nexus.
5. The file parses as a page.
6. The structure, text, number and nesting limits pass.

Unknown faces and unknown sensors do not stop an import. They show a placeholder and the Missing sensor chip. The imported page and all its parts get new IDs. If an import fails, the app and the page list do not change.

The import error messages are:

| Message | Cause |
| :--- | :--- |
| The file is larger than 1 MiB, so it is not a Nexus page. | Size check |
| The file is not a Nexus page (it is not valid JSON text). | JSON check |
| The file is not a Nexus page. | Wrong `format` |
| The page file has an unsupported version. | Bad `version` |
| This page needs a newer Nexus. | `version` is from a newer Nexus |
| The page file is damaged: ... | A limit check failed |

Import is refused while a Save or Discard prompt is open. Export asks before it overwrites a file.

## Where pages live

Pages are stored in a `pages` folder next to `preferences.json` (see [Getting Started](Getting-Started#first-launch)). The folder holds `index.json`, one `<PageId>.json` file per page and a `.bak` copy. After a failed load, Nexus keeps the bad file as `<PageId>.json.corrupt-<timestamp>`.

A saved page is not migrated again. A page from a newer version is kept as it is, and Save stays blocked for it.

## Density

Settings has a **Density** option: **Comfortable** (the default) or **Compact**. It scales the spacing only. See [Settings](Settings#density).
