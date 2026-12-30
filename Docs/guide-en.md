# Hurouf user guide · 1.0.1 Beta 2

[Home](../README.en.md) · [الدليل بالعربية](guide-ar.md) · [Releases](https://github.com/u7mad/hurouf/releases)

To try a typeface without changing your installed fonts, open **Library** in the sidebar, type a line of your own and open a family. Choose a style, then click the heart to save the family. Choose **Install** when you want to use it in other apps.

## First launch

- **Apple Silicon Mac** · Requires macOS 13 or later. If upgrading, quit Hurouf completely first (⌘ Q). Double-click [the DMG](https://github.com/u7mad/hurouf/releases/download/v1.0.1-beta.2/Hurouf-1.0.1-beta.2-Mac.dmg) to mount it, drag **Hurouf** into **Applications** and choose **Replace** if prompted. Eject the disk image and open Hurouf from Applications.
- **Windows** · Run the installer for your processor. Choose [x64](https://github.com/u7mad/hurouf/releases/download/v1.0.1-beta.2/Hurouf-1.0.1-beta.2-Windows-x64-Setup.exe) for Intel or AMD and [ARM64](https://github.com/u7mad/hurouf/releases/download/v1.0.1-beta.2/Hurouf-1.0.1-beta.2-Windows-arm64-Setup.exe) for Windows on Arm.
- In **Settings**, choose **App language**, appearance, preview size and grid or list view. To try imported fonts in Hurouf first, turn off **Install on import** before adding files.

**Upgrading from Beta 1?** Quit Hurouf and install Beta 2 manually once. Your library and settings carry over.

The Mac disk image and Windows installers are unsigned. The Mac app has an ad hoc signature and has not been notarized by Apple. Your system may show a warning. Compare the download’s SHA-256 hash with the value in the [release notes](https://github.com/u7mad/hurouf/releases/tag/v1.0.1-beta.2).

Press **⌘ K** on Mac or **Ctrl + K** on Windows to search for a family or tool in Arabic or English. Use the arrow keys and **Enter** to open a result, or **Esc** to close the palette.

## Where are my fonts?

| View | What you can do |
| --- | --- |
| **Library** | Expand the arrow to browse the catalog and **My fonts**, including imports and repaired copies. |
| **Device fonts** | Check fonts available to your account. Choose **Refresh** after changes in another app. |
| **All sources** | Browse library and device fonts in one list. Check the source before making changes. |
| **Installations** | Check which files are active, paused, merged or awaiting review. |
| **Favorites** and **Recent** | Return to saved families or the last 20 families viewed in Hurouf on this device. |

The [GitHub font library](https://github.com/u7mad/hurouf/tree/library) contains **95 families and 267 originals**. Five required fonts and 262 lightweight previews are included in the app. You can browse and type offline. A limited preview may omit characters that appear in the full font.

**When does Hurouf download fonts?** Installing, exporting, opening **Glyphs** or trying **OpenType** fetches the originals needed for that action. Hurouf checks each file’s SHA-256 hash and saves a local copy. Cancel a download at any time. Completed files stay on your device and are reused when you retry.

Drop font files, a folder or an archive into Hurouf. The library accepts TTF, OTF, TTC, OTC, WOFF and WOFF2. Web fonts are for preview and export only. A variable font or collection can contain many styles in one file. Those styles share one installation.

If **Downloads** monitoring is on, new discoveries appear for review. Choose **Library only**, **Install** or **Ignore** for each item. Monitoring alone leaves the library unchanged. Find dismissed items in **Ignored**.

## Install a selection or the whole library

1. Open **Library**. Clear the search and filters for the entire library, or narrow the results to the families you want.
2. Choose **Select** and then **Select all results**, or use **Pick styles** on a family card. Selections can persist across searches. Choose **Clear selection** before starting a different batch.
3. Click the install button. **Review installation** shows how many files qualify, how many need downloading and why others were skipped. Confirm to download missing files and install the selection.
4. Read the result. If you see **Some files were installed**, review the **Skipped due to errors** list. Note each affected filename and error code. Successful files stay installed.
5. To reverse the latest batch, open **Installations** and choose **Undo last batch**. Check the filenames before confirming. Undo targets the files installed successfully in that batch.

For example, if 40 of 170 selected files are already active and all remaining files qualify, Hurouf installs 130. Repeating the same selection should show no new files. Paused files stay paused, and files installed from another source are skipped.

**To temporarily disable a family**, use its switch. For individual files, open the family. **Partly active** means only some files are enabled. **Uninstall** in the three-dot menu removes the device copies installed by Hurouf and keeps the library files.

## Find a font from an image

1. In **Tools → Match an image**, drop or paste an image. For a live screen selection, press **Ctrl + Shift + 4** while Hurouf is running, or choose **Select on screen**. Press **Esc** to cancel.
2. Select a single line against a plain background. Check the recognized text, including spaces, punctuation and Arabic diacritics.
3. Search the library, the device or both. Choose **Find a font** after editing the crop or text. Use **Compare** to view a suggestion beside the original.

Hurouf compares the image locally without uploading it and ranks available fonts by similarity. A close result can be a different typeface. If the original is missing, try a sample with distinctive letters and compare alternatives.

Change or disable the shortcut in **Settings → Screen capture**. On Mac, if prompted, review Hurouf's screen recording permission under **System Settings → Privacy & Security** and reopen Hurouf if requested. On Windows, minimize Hurouf to keep the shortcut active.

## Compare Arabic and English type

- In **Tools → Font pairing**, choose an Arabic family. In **Matching options**, try your own Arabic and English lines, pick a style and an English font source, then compare **Harmonious** and **Contrasting**. Check letter height and stroke weight at the size you will use. The heart saves both choices under **Saved**.
- In a family, choose **Similar fonts** and change the source or reference style. Suggestions are approximate. Use the same preview text to compare.
- Open **Glyphs** and search for a character, a Unicode value such as `U+0627` or a glyph ID such as `GID 55`. An unencoded shape only has a font-specific ID to copy.
- Open **OpenType features** to compare supported ligatures, alternates or swashes with the original. Try different words if a feature has no visible effect. Previewing a feature leaves the font file unchanged.

## Keep client projects separate

Expand **Library**, open **Projects** and name a project. Add whole families or individual files. Review **Show selected only**, save and turn the project on. Turning it off keeps fonts that were active beforehand or are still needed by another active project.

## Repair split families or names

Before editing, check that the font license permits changes and make a backup. Keep a copy of external originals, especially if existing documents use their old names.

1. Open **Tools → Repair families**. If your design app lists Regular and Black as separate families, search for their shared name and choose **Review merge…**. Use **Manual merge** to add missing files yourself.
2. Check the proposed family name, source, weight and italic flag for each file. Regular commonly uses 400 and Black 900. Regular and Italic can share 400. Two upright copies of the same weight need review.
3. Choose **Merge into library only** to inspect the new family in **My fonts**, or **Merge and install** to make it available immediately. Hurouf creates separate style files under a common family name. Some signed, variable and collection files cannot be merged.
4. To complete a previous merge, choose **Merge history → Add styles**. After activating and testing every style, open **Manage… → Remove old copies** to review eligible originals for local archiving.
5. Restoring originals keeps the merged family. Undoing the merge removes **all** its merged styles from the device, library and merge history.

**Bulk merge** saves eligible families in **My fonts** without installing them. For a simple label change, choose **Rename in Hurouf…** from the three-dot menu. To change the names seen in other apps, open the family and use **Create renamed copy**. Review every style and PostScript name before installing the copy.

## Review duplicates and recover files

Open **Tools → Duplicates** and choose a source. Start with identical files. Matching outlines can have different names, and a name conflict can involve different designs. Use **Compare** and select which copy to keep. **Ignore** hides the finding.

For many results, choose **Batch fix**. It covers all pages of the current search. Review **Ready** and **Skipped**, then choose **Archive selected**. Leave **Include compatible outlines** off if you want only byte-for-byte matches. System files and other protected copies may remain.

Archiving keeps recovery data on this device and may not free disk space. Use **Fix history & undo** to restore a group or batch. **Tools → Trash** brings together recoverable imports, duplicate copies and archived merge originals.

## Export, back up and update

| Goal | Action |
| --- | --- |
| Save font files in folders | **Save entire library** downloads missing originals and exports all library families regardless of filters. **Save results** exports only filtered library families. Device-only files are excluded. |
| Move the library to another computer | Restore what you need from Trash and import any device-only fonts you want to keep. In **Settings → Backups**, choose **Create backup**. This downloads any missing originals. Store the unencrypted `.hurouf` file on a separate drive. |
| Restore a backup | Choose **Restore from file…**. Review the date, contents and which settings will change. It includes library fonts, favorites, projects, saved pairs and settings. Restored projects start inactive. Install fonts separately. Device registrations and local undo history do not transfer. |
| Update Hurouf | On Mac and Windows, Beta 2 checks GitHub daily, including pre-releases. Hurouf verifies the update manifest `Hurouf-updates.json`. Choose **Download**, then follow the Mac or Windows steps above. You can also use [GitHub Releases](https://github.com/u7mad/hurouf/releases). |

Keep accompanying license files with fonts you share and check each font's terms before modifying or redistributing it.

## Troubleshooting

- **A font is missing in a design app.** Check its activation in **Installations**, then reopen the design app. A saved or merged copy can still be library-only.
- **A download stopped.** Check your connection and free space, then retry. Hurouf reuses completed files. If a file fails verification, check for an app update.
- **Windows could not install a font.** Review duplicate names, close apps using the font and retry the affected files. If recovery is pending, reopen Hurouf first and check the status before retrying.
- **A scan is incomplete.** Open **Show reasons**. **Scan details** also identifies files that could be checked only for exact matches.
- **A problem persists.** In [GitHub Issues](https://github.com/u7mad/hurouf/issues), include the Hurouf version, operating system, steps, expected and actual behavior, and any error code. Use **Copy error details** when available. Remove private paths and client information before posting.
