Each design remembers its own settings, but a new design starts from the defaults. To reuse a setup, save it on the **Saved Projects** tab (after Lid). It always lists all **5** slots, each shown with its name and the date it was saved, or as **Unused**.

| Button (on each slot) | What it does |
| --- | --- |
| Save | Saves every setting in the dialog, including both compartment layouts and the lid label, into that slot. You are asked for a name, and a used slot asks before it is replaced. |
| Load | Fills the whole dialog with that saved project. Nothing is built until you preview or press OK. Greyed out on an unused slot. |
| Delete | Empties that slot (asks first). Greyed out on an unused slot. |

Saved projects are kept on your computer, not in a design, so you can load one into any design. They live in `%APPDATA%\ParametricStorageBox\saved_setups.json` (on a Mac, `~/Library/Application Support/ParametricStorageBox/`; versions before 1.11.0 used a `ToolboxDesigner` folder, which is still read until you save), outside the add-in folder, so updating the add-in doesn't remove them. Copy that file to move your saved projects to another computer.
