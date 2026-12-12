*Hinge / latch*

Every hinge and latch is held together by a bolt. Pick the **Bolt** size and **Bolt length**; all the other hinge and latch sizes scale from the bolt (M3 × 30 reproduces the original X1/P1 toolbox). Each hinge/latch pair takes 3 bolts: the hinge, the latch pivot, and the catch the latch hooks onto.

![hinge top](https://raw.githubusercontent.com/Hyperion-3D-Labs/ParametricStorageBox/main/ParametricStorageBox/wiki/figures/hinge_top.svg)

![hinge](https://raw.githubusercontent.com/Hyperion-3D-Labs/ParametricStorageBox/main/ParametricStorageBox/wiki/figures/hinge.svg)

![latch](https://raw.githubusercontent.com/Hyperion-3D-Labs/ParametricStorageBox/main/ParametricStorageBox/wiki/figures/latch.svg)

*True scale for the default M3 × 30 bolt. Top: what Bolt length covers. Middle: the two knuckle types. Bottom: the latch hooks over the catch bolt on the lid and pivots on the bolt in the base.*

| Setting | What it does |
| --- | --- |
| Hinge/Latch count | How many hinges along the back; the front gets the same number of latches. 0 = automatic (2 for boxes under 260 mm wide, otherwise 3). |
| Hinge height | Height of the hinge pin above the bottom of the base. This is the seam where the base meets the lid, so it sets how tall each half is. See [Height](Height) for its limits. |
| Inset from ends | Distance from each end of the box to the outer hinge/latch (see Box size, top view). |
| Bolt | M2.5, M3, M4 or M5. Sets the knuckle size and the holes, scaled from the X1/P1 toolbox. The arms (the base's hinge knuckles and the latch knuckles on base and lid) are tap-drill size, 3.3/4 × d, so the bolt cuts its own thread. The parts that turn on the bolt (the lid's hinge knuckle and the latch) are 0.3 mm bigger so they swing freely. M4: 3.3 / 3.6 mm (the X1 uses 3.3 / 3.5); M3: 2.47 / 2.77 mm. |
| Bolt length | Each hinge/latch is exactly this long, so a bolt of this length passes right through. Too short and there's no room for the lid knuckle; the add-in rejects it. |
| Generate latch part | Puts a latch at every latch position. They are copies of one component, so editing one updates all of them. |
| Latch snap | How much the hook pinches the catch bolt before it clicks over. More = firmer, but harder to open. |
| Latch thumb tab | Length of the lever above the hook. |

### Joints: open it in Fusion

The lid is joined to the base by a rotating joint on the hinge axis (**Lid hinge**), and each latch by one on its pivot bolt (**Latch 1 pivot**, …). The base is grounded. Drag the lid or a latch to swing it, or right-click the joint in the browser › *Drive Joints* to type an angle. Each joint stops at 0° (closed) and 180° (fully open). Flip the latches out before you open the lid. The tray has a **Tray slide** joint: it only moves side-to-side (to the right, seen from the front), staying level, from its home position out until it is clear of the box, so you can see the base compartments. It cannot go past home.

### Bolt holes print round

The bolt holes lie on their side when printed, so their tops would sag. Each hole gets a small 45° point on top (a “teardrop”) that prints without sagging; the bolt still threads into the round part. The point is on the side that faces up when printed: up for the base, and up for the lid once it's flipped onto its top.
