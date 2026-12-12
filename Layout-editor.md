The **Layout** tab holds the editor. Pick **Base** or **Tray** at the top. Each one starts as a single compartment. Under the editor are the [label settings](Labels) shared by every compartment. The top row, **Build preview once: Complete | Base only | Tray only**, builds the whole box or just the base or tray.

![layout editor](https://raw.githubusercontent.com/Hyperion-3D-Labs/ParametricStorageBox/main/ParametricStorageBox/wiki/figures/layout_editor.svg)

*Split the selected compartment, then drag across neighbours to merge them back into one rectangle.*

| Action | How |
| --- | --- |
| Select | Click a compartment. Its size in mm is shown under the picture (inside the walls and dividers). |
| Resize | Type a new width and/or depth next to **Selected**, then click **⏎** (or press Enter in the box). The divider beside the compartment (right or front side first) moves, and so does every compartment along that divider. Greyed-out sizes span the whole tray; split first. Neighbours can't go under 5 mm. |
| Split | **Vertical** puts dividers front-to-back, making side-by-side compartments. **Horizontal** puts dividers side-to-side, making front and back compartments. “into” sets how many (2–6). |
| Merge | Drag from one compartment to another. Everything inside the dashed rectangle becomes one compartment; the rectangle grows to take in any compartment it only partly covers. |
| Reset | Back to a single compartment. |
| Label | Label style and text for the selected compartment (new compartments start with None). **Apply to all** gives every compartment in this layer the style picked in the dropdown; each keeps its own text. See [Labels](Labels). |
| Pocket depth | How deep the compartment is: `full`, or a depth in mm for a shallower pocket (for small parts). Not the label. |
