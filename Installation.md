## 1. Get the files

Either way works:

- **ZIP:** on the [repository page](https://github.com/Hyperion-3D-Labs/ParametricStorageBox), click **Code › Download ZIP**, then unzip it somewhere permanent. Fusion loads the add-in from that folder every time it starts.
- **Git:** `git clone https://github.com/Hyperion-3D-Labs/ParametricStorageBox.git`

## 2. Add it to Fusion

1. In Fusion, open **Utilities › Add-Ins** (Shift+S) and go to the **Add-Ins** tab.
2. Click the green **+** and select the **`ParametricStorageBox`** folder *inside* the download. Don't pick the outer `ParametricStorageBox-main` folder from the ZIP or the repo root: Fusion needs the folder name to match the add-in.
3. Click **Run**. Tick **Run on Startup** if you want it loaded every time.

## 3. Open it

**Solid › Create › Parametric Storage Box.** The version is shown in the add-in list and in the dialog's **Fit** box.

## Updating

Download the ZIP again and replace the old files (or `git pull`). Then in Shift+S select **ParametricStorageBox**, click **Stop**, then **Run**. Fusion keeps the old version loaded until you do.

## Upgrading from Toolbox Designer (before 1.11.0)

In Shift+S, select **ToolboxDesigner**, click **Stop**, and remove it with the **−** button. Then add the new `ParametricStorageBox` folder as in step 2. Boxes built with the old version can still be edited, and your saved projects carry over.
