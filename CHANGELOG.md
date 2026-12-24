# Changelog

## v1.11.2
- The link records (which consumed or live file each link points to) are now read from the original source opened from the cloud, because the staged copy in Temp loses them.

## v1.11.1
- A link to a model that is not copied now points to the same file the source linked: the consumed copy of the host's discipline, or the live model. The link's own record (item id and saved path) is read from the source and applied to the copy. The log shows "source link record" lines.

## v1.11.0
- New switch above "Copy from": **Desktop Connector** or **Files from my PC**. In "Files from my PC" you pick any folder on your computer; the destination is still chosen from your Forma folders. Models without worksharing get worksharing enabled so the copy is a workshared cloud model.

## v1.10.9
- The log now shows what the source model stores for each link that is not copied (saved path and ids), to find why a link points to a different file than the original.

## v1.10.8
- The account box now shows clear steps for adding the Account (Hub) ID once.

## v1.10.7
- Newer Desktop Connector shows a scope id instead of the Account (Hub) id, and Forma rejected it ("account Id is invalid for the current user"). The add-in now uses your saved Account ID in that case (set once via the account box) and no longer overwrites it.

## v1.10.6
- Fixed "Not a Forma folder": newer Desktop Connector versions write the account (Hub) id as "urn:adsk.ace:prod.scope:<id>"; the add-in now reads that form too.

## v1.10.5
- When a destination folder is not recognised, the reason is written to destination.log (in the FormaTransfer folder under %APPDATA%).

## v1.10.4
- Destination folders deep in a project (long Desktop Connector identity) are now recognised; before, they could show "Not a Forma folder".

## v1.10.3
- Links to models that are not in the copy are now restored from the source model's own saved link path (the "Saved Path" in Manage Links): same cloud model, no searching, no Desktop Connector files. The file-id method from 1.10.2 stays as a fallback.

## v1.10.2
- Links to models that are not in the copy are now restored as cloud links automatically: the model's cloud id is read from its Desktop Connector file (same method as Smart Linker) and the project id comes from Revit's cloud cache. No "Reload from cloud" needed.

## v1.10.1
- If opening a model fails, it is tried again automatically (up to 2 more times) instead of marking the model as failed. A first open can fail once while the file is still being prepared.

## v1.10.0
- New button "Without Desktop Connector": copy local .rvt files (for example downloaded from Docs) to a Docs folder you paste by its web address. It opens in its own window, so the Desktop Connector copy screen is not touched.

## v1.9.14
- Links are never loaded from a local Desktop Connector file any more. That made Revit create "_backup" folders next to the linked models in Docs. Only cloud links are restored.

## v1.9.13
- Links that are not copied are now restored as cloud links (the model's own cloud id) instead of local Desktop Connector paths. If the cloud id cannot be read, the local file is used and the log says so.

## v1.9.12
- New option in the Action panel: "Keep links to other models". Off = the copy is made without its Revit links (faster). On = links are kept and repointed, as before.

## v1.9.11
- Revit error messages that need a click (such as deleting dimensions that lost their references) are now resolved automatically with Revit's default fix, so the copy no longer freezes. Each one is written to the log.

## v1.9.10
- Faster: missing linked models are looked up in one pass through the project folders, not one search per link.

## v1.9.9
- Links to models that are not copied: when the source model gives no path, the model is looked up by name in the project's Desktop Connector folders (archive folders skipped) and linked from there.

## v1.9.8
- Links that are not copied are matched to the source model's links by their id, not only by name, so they return to the original location.

## v1.9.7
- Links that are not copied: also tries the folder next to the source model, checks that the link really loaded, and writes each attempt to the log.

## v1.9.6
- Links to models that are not copied now keep the location they had in the source model, instead of a temp folder.

## v1.9.5
- Fixed: "Object reference not set to an instance of an object" when the window came back after a copy finished.

## v1.9.4
- Fixed: "Unhandled exception - Object reference not set" when adding an order while a name box was still focused.

## v1.9.3
- Fixed: the header can now be dragged to move the window, and the window edges resize it.

## v1.9.2
- The Windows title bar is gone: the blue header is now the title bar. Drag it to move the window, double-click to maximize, and use the buttons on its right.

## v1.9.1
- Orders: tick models, choose a folder and names, press "Add as order", then pick the next models. "Copy all orders" runs them top to bottom. Each order can make more than one copy of each model.
- "Copy from" now remembers which folders were open, so you no longer expand them again every time (also after reopening the add-in).

## v1.8.2
- The main window now stays available: it opens again after each copy, with your selection and settings, so you can start another copy.

## v1.8.1
- Fixed: copies were shown as "Copied - links pending" when they had no links to repoint.

## v1.8.0
- The same model can be copied more than once: to the same folder with different names, or to several folders.
- New "Add this copy" button and "Copies in the list" in the Action panel. Each entry keeps its own destination and naming.
- Links are repointed inside each copy, and each model is downloaded only once.

## v1.7.2
- The progress card shows a live log, with Revit's own messages and percentage.
- The interface now uses the Forma name everywhere.

## v1.7.1
- The full destination path is now visible under "Copy to".

## v1.7.0
- New 3-panel window: Copy from, Copy to, Action.
- Account profile with the Hub ID, and a new progress card with a bar for every model.
- "Go to new folder" and "Open in Forma" buttons when the copy finishes.
- Rounded corners on windows, cards, fields and buttons.

## v1.6.0 - 2026-12-01
- Adds Revit 2022 (supported: 2022-2027).

## v1.5.0 - 2026-12-01
- Choose the destination folder from a Desktop Connector tree; no URL, Hub ID or open model needed.

## v1.4.0 - 2026-12-01
- Downloads up to 3 models at once, with progress per model.
- The progress window stays live while Revit is busy.
- A failed model open is retried once and the full error is written to the log.

## v1.3.0 - 2026-12-01
- Renamed to Forma Transfer, with a new ribbon icon.
- Setup removes the old ACC Model Copy install and keeps its saved settings.

## v1.2.0 - 2026-12-01
- Choose the destination folder from open cloud models; Hub ID is filled automatically.
- New names can be edited directly in the table.

## v1.1.0 - 2026-12-01
- New window: Desktop Connector tree, search, selection list.
- Progress card with status and time per model, stop after the current model.
- Setup.exe, Revit 2023-2027.
- GitHub update check that installs only after you agree.

## v1.0.0 - 2026-12-01
- First release.
