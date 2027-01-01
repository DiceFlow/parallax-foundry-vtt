# Parallax for Foundry VTT

Paint hills, cliffs, and slopes onto an existing map, then see the terrain shift in perspective as you pan. Parallax works on the standard top-down canvas with Hex and Square grids. No separate 3D scene is needed.

**Supports Foundry VTT v13 and v14.** Version 1.0.0 was tested on 13.351 and 14.369. Bring your own scene with a background map. Start in a copy of a scene before using Parallax at the table.

## 1. Install Parallax 1.0.0

Once the release is public, paste `https://github.com/DiceFlow/parallax-foundry-vtt/releases/download/v1.0.0/module.json` into **Setup → Add-on Modules → Install Module → Manifest URL**.

For manual installation:

1. Download **parallax.zip** from the GitHub release page. Use the named asset, not GitHub's auto-generated **Source code (zip)**.
2. On the machine hosting Foundry, extract the included folder into the Foundry User Data directory. The final layout should be       `Data/modules/delitto-terrain-2d/module.json`.
3. Restart Foundry. Open a World as GM, then go to **Game Settings → Manage Modules**. Enable **Parallax** and click **Save Module Settings**.

If you use a hosted Foundry service, follow its process for uploading a custom module. See [Foundry's Module Management guide](https://foundryvtt.com/article/modules/) for help locating the install options. The manifest will become publicly installable when both the repository and the v1.0.0 release are public.

## 2. Paint your first hill

![Diagram with three panels: open Terrain 2.5D, paint Height 2.0 with the Round brush, and save and pan to inspect the raised terrain.](docs/quick-start.svg)

1. Open a scene as GM, select **Token Controls** in the left toolbar, then click **Terrain 2.5D**. This opens the **Elevation Editor**.
2. Choose the **Round brush**. Start with **Height 2.0**, a **Soft edge**, and a brush size of about 1–2 grid cells. Drag across the map to paint. **Height 0** is flat; **4** is the highest setting. These values are visual terrain levels, not feet.
3. Click **Save terrain**, close the editor, and pan across the hill. If the terrain looks flat after closing, make sure **Display settings → Show on the map after saving** is checked and **Show Elevation** is active before saving again.

## 3. Shape and check the terrain

| Tool | What to do |
| --- | --- |
| **Round brush / Square brush** | Drag to paint. Increase **Fade** for a gentler edge, or use the **Hard edge** preset for a sharp boundary. |
| **Outline & fill** | Click three or more corners, return to the starting ring or press **Enter**, then use **Fill outline** if the outline has not already been applied. Press **Esc** to cancel an unfinished outline. |
| **Gradient → Slope** | In **Outline & fill**, set **Low height** below **Height**. Mark high-side and low-side corners using **High point** and **Low point**, then close the outline and apply the slope. |
| **Overlay** | Choose **Labeled Overlay**, **Grid labels**, **Contours**, or **Off**. With labeled editing active, click a green point, enter **Point height**, and click **Set height**. Zoom in for finer points. |
| **Inspect / pan** | Pan without painting. Hold **Alt** to preview the flat map temporarily. |
| **Hide Elevation** | Flattens the preview while keeping the editor overlay available. Saving with elevation hidden keeps the floor flat without erasing your work. Use **Show Elevation → Save terrain** to bring it back. |

While brushing, hold **Shift** to paint height 0, use **[** and **]** to change brush size, or **Ctrl+Z** to undo. For a gentler in-game view, start with **Display settings → Parallax → Subtle** and **Relief → Subtle**.

## Before running a session

Check the raised area in both GM and player views. Lighting and third-party weather or Region effects may not match the raised surface. Parallax does not bundle sample maps.
