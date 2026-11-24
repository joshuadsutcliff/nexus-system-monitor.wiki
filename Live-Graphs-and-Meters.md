# Live Graphs and Meters

## Live graphs

Graphs on every data tab scroll in real time. Redraws are capped, and they run slower when the window is not focused.

The Processor card on the Dashboard draws total, user and system CPU lines. Under the graph it shows the P-Cluster and E-Cluster load and the 1-minute load average.

![The Processor card graph during a short CPU load spike. The Total and System values rise during the spike](images/live-graphs.gif)

The Performance view has larger graphs for the processor, each core and memory. See [Dashboard and Views](Dashboard-and-Views#performance).

## VFD meters

VFD meters show a value as a row of lit segments. The default Dashboard has three: **CPU LOAD**, **MEMORY USED** and **GPU ACTIVE**. Low segments are green. Higher segments turn yellow, orange and red.

![VFD meters for CPU Load, Memory Used and GPU Active. The CPU Load meter rises](images/vfd-meters.gif)

### VFD rows in narrow tiles

The **VFD row** face fits narrow tiles:

- A meter title that does not fit is truncated.
- The value then moves below the title.
- When the meters get too narrow, the strip wraps to a second line.

To add a VFD row to a page, use the **VFD row** face. See [Pages and Edit Mode](Pages-and-Edit-Mode#tile-faces).

### VFD color and bloom

In [Settings](Settings), the **Display, VFD, Refresh & Popout** card sets the VFD color: Auto, Amber, Green or Cyan. The **Visual Bloom (VFD Phosphor & Trace Glow)** option adds a glow, with a Bloom Level control.

## Refresh rate

The same Settings card sets the refresh rate: 4Hz, 2Hz, 1Hz or 0.5Hz.
