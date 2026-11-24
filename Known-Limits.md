# Known Limits

This list matches the Known limits section of the README for 0.10.0, plus limits that the source code sets.

## Platforms and signing

- **Windows installers are not code-signed.** Expect a SmartScreen warning. See [Installation](Installation).
- **The Linux and Windows builds of 0.10.0 were not hand-tested on hardware.** The release workflow builds and packages them. Please report problems.
- The screenshots in this wiki are from macOS.

## Permissions

- **Some sensors need permissions.** Without them, Nexus marks the sensor as unavailable and shows no value. See [Getting Started](Getting-Started#permissions).
- **Wi-Fi network names on macOS** stay hidden until you grant Location Services.

## Pages

- A `.nexuspage` file larger than 1 MiB is refused.
- Text fields in a page file, such as the title, are limited to 128 characters.
- A page file from a newer version of Nexus cannot be imported. A saved page from a newer version is kept, but you cannot save it.
- You cannot import while a Save or Discard prompt is open.
- **Export Page...** writes the last saved version of a page. Unsaved edits are not included.
- Each page template has 8 tiles or fewer.
- You cannot hide the last visible page or the page you are editing.
- You cannot delete the Dashboard page.

## Other

- The pop-out opacity cannot go below 20%.
- Process CPU% is divided by the number of logical cores, so one process shows at most 100%.
