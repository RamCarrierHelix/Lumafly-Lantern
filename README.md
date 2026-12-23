<a id="top"></a>

![Lumafly Lantern — Hollow Knight for Windows](assets/cover.svg)

<h1 align="center">Lumafly Lantern</h1>

<p align="center">
  <strong>Map the way back to your usual Hollow Knight setup.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · v1.2.0 “Bench Routes”**  
> Installer and portable packages for Windows 10 and 11.
> The sample data below comes from the bundled example files.

## Why Lantern?

You have a short train ride and want to practice a boss. The practice pack is saved, but one dependency is only listed in the online catalog. Finding that out before leaving makes the difference.

**Lumafly Lantern** is an independent Windows fork of [TheMulhima/Lumafly](https://github.com/TheMulhima/Lumafly).
The original project manages Hollow Knight mods and modpacks, toggles the Modding API and supports offline use.

The Lantern edition builds its workflow around **Bench routes**, **Offline rehearsal** and **Homeward list**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Lantern |
| Release | [v1.2.0 · Bench Routes](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [GNU GPL v3.0](https://github.com/TheMulhima/Lumafly/blob/master/LICENSE) |

<a id="highlights"></a>

## What the fork adds

![Bench routes · Offline rehearsal · Homeward list](assets/guide.svg)

### 01 · Bench routes

**Link a practice pack, a challenge pack and a return point in one itinerary.**

Preview which local mods would switch state at the next stop.

> Keep the return point even if a later step is abandoned.

### 02 · Offline rehearsal

**Check each required version against files already available locally.**

Separate a missing dependency from a present but disabled mod.

> Manual installs stay visible until you confirm their identity.

### 03 · Homeward list

**Compare the current setup with the starting API and mod states.**

Review changes to manually installed entries before switching back.

> Keep the route open until the original enabled set is accounted for.

---

<a id="walkthrough"></a>

## Walkthrough

### Practice before departure

The values and names in this example come from the bundled sample.

| Entry | Local | Required | Review |
| --- | --- | --- | --- |
| Modding API | Enabled | Enabled | Leave the API active. |
| Bench Timer | Disabled | Enabled | Enable the local copy. |
| Practice Helper | Missing | 1.2 | Resolve while still online. |
| Map Notes | Enabled | Disabled | Restore on the return leg. |

**What to check first**

Rehearse the return trip before relying on the route away from home.

**Where the example stops**

An offline inventory cannot verify new online releases or withdrawn packages.

### Try the sample

Open [bench-route.csv](assets/bench-route.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
entry,local,required,action
BenchTimer,disabled,enabled,toggle
PracticeHelper,missing,1.2,resolve
```

---

<a id="windows"></a>

## Windows packages

**Built for Windows x64.** Download the asset that matches your setup.

| Package | Asset |
| --- | --- |
| Installer | `Lumafly-Lantern-1.2.0-win-x64-setup.exe` |
| Portable | `Lumafly-Lantern-1.2.0-win-x64-portable.zip` |

SHA-256 checksums for both assets are listed in `SHA256SUMS.txt`.

### Before your first session

- **Required** · A recognized Hollow Knight installation and a compatible Modding API for modded play.
- **Preparation** · Close the game and back up any save you plan to use for testing.
- **First check** · Verify the game directory and capture the current enabled list and API state.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **Lumafly Lantern** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `Lumafly-Lantern.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\Lumafly-Lantern\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Build a practice route

1. Record your everyday setup as Home.
2. Choose the practice pack and add Home as the final stop.
3. Read the proposed toggles before closing the editor.

### Rehearse offline

1. Select the departure check while still connected.
2. Locate missing versions and verify any manually installed packages.
3. Repeat the check using only the local inventory.

### Return after practice

1. Close Hollow Knight and choose the final stop.
2. Restore the recorded API state and review the enabled mod list.
3. Confirm the expected title-screen indicators before opening a save.

### Keyboard shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Add a route stop |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Check local packages |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Review the return point |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These shortcuts work in the Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### A local mod is marked missing

Its version label may differ from the pack.

**Next step** · Compare the installed manifest with the exact requirement.

### A route starts without mods

The API may be disabled.

**Next step** · Check the planned API state at that stop.

### A manual entry is unclear

It has no catalog match.

**Next step** · Keep it separate and record its source and version.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Can I prepare a route without a connection?</strong></summary>

Yes, using an existing inventory. Any missing package still needs to be obtained before that stop can work.

</details>

<details>
<summary><strong>Does returning Home restore save progress?</strong></summary>

Only the tracked mod and API states are in the plan. Use your separate backup for game progress.

</details>

<details>
<summary><strong>Will a practice pack work for a timed run?</strong></summary>

Check the rules of the event and the enabled mods independently. A route label does not certify a run.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [TheMulhima/Lumafly](https://github.com/TheMulhima/Lumafly).
The original authors maintain their own project and release schedule.

</details>

---

## Release checklist

The first Windows release is **Bench Routes**.
The following checks cover the release.

- [x] Verify the game directory and capture the current enabled list and API state.
- [x] Rehearse the return trip before relying on the route away from home.
- [x] Compare the exported columns with [the example file](assets/bench-route.csv).
- [x] Check the installer on a clean Windows x64 profile.
- [x] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.2.0

Estimate the disk space needed for all unavailable packages on a planned route.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Game version, API state, route stop and the unresolved mod identifiers.

**Add the environment**

- Windows version and architecture
- Lumafly Lantern version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this fork is [TheMulhima/Lumafly](https://github.com/TheMulhima/Lumafly).
Credit belongs to TheMulhima and the upstream contributors for the original work.

**Upstream license** · [GNU GPL v3.0](https://github.com/TheMulhima/Lumafly/blob/master/LICENSE)

Keep the original notices and license text with the fork. Provide the corresponding source for distributed builds under the applicable GPL terms.

Lumafly Lantern is an independent fork.
Its name and sample data do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/TheMulhima/Lumafly">Original project ↗</a>
</p>
