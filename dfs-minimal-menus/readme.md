# DFS Minimal Menus

Right-click menus with only what you can't do another way.

- **Tab menu:** Move to Space (each space opens to Pinned, Unpinned, its folders and New Folder; on older Zen versions Move to Folder is a separate item), Change Name, Change Icon, and Mute Tab with its shortcut (⌃M) beside it. Inside a split view, Split Out Tab shows too, so you can always get out.
- **Space menu** (right-click a space or its ⋯ button): name, icon, theme, Manage Spaces, create, share, delete and routing. The list of spaces goes (swipe, or use the icons at the bottom) and so does unloading.
- **Empty sidebar space:** New Folder and Theme.

Everything else has a shortcut (new tab ⌘T, reload ⌘R, reopen a closed tab ⌘⇧T, bookmark ⌘D, compact mode ⌘S) or a gesture: drag a tab to pin it or into the Essentials.

## Settings
- **One click on a space moves the tab there** (off by default, Zen 1.27 or newer): a pinned tab stays pinned, any other tab stays unpinned. Folders leave this list then; drag a tab onto a folder instead.
- **Close Tab in the tab menu** (off by default): adds Close Tab at the bottom.
- **New Tab in the sidebar menu** (off by default).
- **Live Folder in the sidebar menu** (off by default): a folder that fills itself from an RSS feed or from GitHub pull requests and issues.
- **Set Profile in the sidebar and space menus** (off by default): gives a space its own logins, handy for client work.

## On a Mac
macOS draws Zen's menus by default and no mod can change those. Open `about:config` and set both to **false**:
- `widget.macos.native-context-menus` (right-click menus)
- `widget.macos.native-anchored-menus` (menus from a button, like the ⋯ on a space)

Don't like it? Switch the mod off and Zen's full menus are back.

By Digital Feng Shui. v1.5.0, 27 Dec 2026.
