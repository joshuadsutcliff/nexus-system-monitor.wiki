# Pop-outs and Skins

A pop-out is a small monitor in its own borderless window. It shows a few live readings, for example CPU, GPU, Memory and Thermal.

![The Winamp skin pop-out mini monitor with skin, window level and opacity controls, showing CPU, GPU, Memory and Thermal](images/popout-winamp-macos.png)

## Open a pop-out

Use one of these:

- In [Settings](Settings), the **Display, VFD, Refresh & Popout** card has **Launch Popout Window**. When the pop-out is open, the button reads **Dock Popout (On Desktop)**.
- The **...** overflow menu at the top right of the main window has the same item.
- The Nexus menu bar or tray menu has **Toggle Popout Mini-Monitor**.

**Reset Popout Position** in Settings moves the pop-out back to its default place. **Close / Dock** in the pop-out closes it.

## Skins

Nexus bundles 5 skins:

| Skin | Pill label | Look |
| :--- | :--- | :--- |
| Console | Console | Six readings, in two columns when there is space |
| Traces | Traces | CPU, GPU and memory as scrolling history graphs |
| Winamp | Winamp | Black display panels and green fixed-width readouts |
| Windows Media Player | WMP | Glossy blue chrome with white readouts |
| Windows Task Manager | Win2000 | Grey 3D chrome, a navy title bar, etched boxes and green-on-black meters |

Pick a skin with the pills at the top of the pop-out, or with the **Skin** menu in Settings. Skins are `.nexusskin` files. The `nexus doctor` command audits the bundled skins.

## Window level

The pills under the skin names set the window level: **TopMost**, **Normal** or **Desktop**. The setting has a fourth value, Off. With Off, Nexus opens no pop-out window.

## Opacity

The **Opacity** slider sets the pop-out opacity from 20% to 100%. With **Hover=100%** on (the default), the pop-out is fully opaque while the pointer is over it.
