# Installation (Chrome)

This extension is not on the Chrome Web Store; it is installed from a ready-made ZIP file. The steps below are one-time and take about 2 minutes.

> The extension's interface is in Turkish. Button and menu names are given below in Turkish, with their meaning in parentheses.

## First Installation

1. Get the `.zip` file of the latest version: download it from the **Releases** page you were given access to, or use the file you received directly.
2. Right-click the ZIP and choose **"Extract All"**, extracting it into a folder (remember where you put the folder and do not delete it; Chrome keeps using this folder as its reference).
3. In Chrome, type the following into the address bar and press Enter:
   ```
   chrome://extensions
   ```
4. Turn on the **"Developer mode"** toggle in the top right.
5. Click the **"Load unpacked"** button that appears in the top left.
6. Select the folder you extracted in step 2 (the folder that contains the `manifest.json` file).
7. The extension appears in the list. Clicking its icon in the Chrome toolbar opens the panel at the side of the screen. If you cannot see the icon, pin it from the puzzle (🧩) button in the toolbar.

> **Note:** After installation, Chrome may show a "Disable developer mode extensions" warning bar. This is normal, does not affect how the extension works, and can be ignored.

## Taking a Screenshot

First start the test in the panel. Then use either of these:

- **The "📸 Ekran Görüntüsü Al" (Take Screenshot) button in the panel**
- **Keyboard shortcut:** `Ctrl+Shift+H` on Windows, `Control+Shift+H` on macOS (not the Command key)

Both add the currently visible part of the tab as an image to the draft you are working on.

The shortcut does not open the panel. If you press it while the panel is closed, the image is held and the extension icon shows a **1** badge; when you open the panel, the image is added to the draft. Only one image can be waiting at a time: pressing again replaces the previous one. If you close Chrome, the waiting image is deleted.

If the icon shows **!**, the screenshot could not be taken (for example on pages starting with `chrome://`). In that case, take the screenshot with your computer's screenshot tool and paste it into the panel (`Ctrl+V`, Mac: `Cmd+V`).

To change the shortcut, or to assign it if it is not set, type `chrome://extensions/shortcuts` in the address bar.

## Your Data

Everything you enter (test cases, notes, screenshots) is stored only in your own browser on your own computer. The extension does not send anything over the network, and nothing is shared with other users. The PDF is created on your computer and goes only where you save it.

## Updating

> **Important:** Always extract the new version **over the old folder**, and do **not remove** the extension from Chrome. Chrome identifies the extension by the folder it is in. If you load it from a different folder or remove the extension, your ongoing test session will be lost.

> **If you are upgrading from version 0.1.0:** The old version did not save the session. **Export** your ongoing test **to PDF** before updating.

1. Get the new ZIP the same way as in step 1 of the first installation and extract all of its files into the folder you used during the first installation. If asked, choose **"Replace the files"**. The folder's name and location must stay the same.
2. Go to `chrome://extensions`.
3. Click the **⟳ (Reload)** button on the extension's card.
4. Close the panel and open it again.
5. Check the shortcut on the `chrome://extensions/shortcuts` page. Chrome may keep the old shortcut setting after an update; if the keys above are not assigned, assign them manually.

If you accidentally moved the folder, put it back **in its old location with its old name** before removing the extension, then click **⟳ (Reload)**.

## Troubleshooting

- **What if I see a warning like "This extension may contain malware"?** This is the standard warning Chrome shows for all unpacked extensions from sources other than the Web Store. Since you control the extension's source, you can ignore it.
- **The side panel does not open:** Make sure you clicked the extension icon and that the extension is "On" (blue toggle) on the `chrome://extensions` page.
- **Screenshot / clipboard paste does not work:** The browser may show a prompt asking for clipboard access; choose "Allow".
