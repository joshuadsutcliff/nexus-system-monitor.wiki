# Processes

The **Processes** view is in the **Apps & Processes** section of the sidebar.

![Process view controls (search, List, Tree, Application Group, Show filter, Details, Columns) and the first three rows, sorted by memory](images/processes-macos.png)

## Find and sort

- **Search** filters by process name or PID.
- **List**, **Tree** and **Application Group** change how the rows are grouped.
- **Show** filters the rows. The default is **All Processes**.
- **Columns...** opens the column catalog. **Configure Columns...** is next to it.
- Click a column header to sort by that column. Click it again to reverse the order. A label next to the header names the order, for example **High to low**.
- The header also has a menu.
- You can add a CPU history column.

Process CPU% is divided by the number of logical cores, so a fully busy process shows at most 100%.

## Act on a process

Select a row. The action bar has these buttons: **Inspect**, **Quit**, **Force Quit**, **Suspend**, **Resume**, **Priority...**, **Affinity...**, **Pin**, **Copy PID**, **Copy Name** and **Send Signal**.

- **Send Signal**, priority and affinity each open a dialog.
- **Send Signal** always asks you to confirm.
- **Details** opens a details pane for the selected process. Before the pane shows a process, Nexus checks the process start time.

### How Nexus protects the right process

Nexus identifies each process by its PID and its start time. It checks that key twice before it sends a signal or changes priority. So if a PID is reused by a new process, the new process does not get the action.

## Keyboard

The process table works from the keyboard. Keyboard actions always ask you to confirm.

| Keys | Action |
| :--- | :--- |
| Up / Down | Move the selection |
| Cmd+A (Ctrl+A) | Select all |
| Enter | Inspect the selected process |
| Delete (or Backspace on macOS) | Quit the selected process, after you confirm |
| Shift+Delete (or Shift+Backspace on macOS) | Force quit, after you confirm |
| Esc | Clear the selection |

On macOS the key labeled Delete sends Backspace, so Nexus treats Backspace as Delete there. See [Keyboard Shortcuts](Keyboard-Shortcuts) for the full list.

## From the terminal

The `nexus processes` command lists and acts on processes. For example, `nexus processes --sort cpu -n 20` shows the top 20 by CPU, and `nexus processes --terminate <PID> --dry-run` previews an action. See [CLI and TUI](CLI-and-TUI).
