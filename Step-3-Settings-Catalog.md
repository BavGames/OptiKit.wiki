# Step 3: Settings Catalog

Every row in the menu is one **Data Asset** under `/OptiKit/Catalog/` (43 shipped -
full list in the [Settings Reference](Settings-Reference)). The menu self-assembles
from whatever assets exist: one tab per category, one row per definition, sorted by
the sort-order fields. No widget or code work, ever.

Enable *Show Plugin Content* in the content browser filter to see `/OptiKit/`.

<!-- shot: a DA_Ok* setting Data Asset open in the details panel, /OptiKit/Catalog folder visible in the content browser next to it -->
<img width="983" height="620" alt="image" src="https://github.com/user-attachments/assets/96f424f3-aea0-43c1-a54c-c2efe3206c6e" />

## Remove a setting

Delete its Data Asset (or move it outside the scan paths). The row disappears; if a
category loses all definitions, its tab disappears too. Run
**Tools → OptiKit → Check Settings Catalog** afterwards - it flags leftovers such as
another row's edit condition pointing at the deleted id.

<img width="983" height="751" alt="image" src="https://github.com/user-attachments/assets/cc74c24a-f329-4a20-991a-39c06e42dcbd" />

## Rename / re-word a setting

Open the Data Asset:

- **Display Name** - the row label
- **Description** - the description panel text
- **Category Label** - the tab caption (the lowest-sort-order definition of a
  category that fills it wins)
- Option rows: each option's **Label** is what the selector shows

All of these are localizable texts ([Step 7](Step-7-Localization)).

## Move / reorder settings

**Category Id** decides the tab, **Sort Order** the position inside it,
**Category Sort Order** the tab order. Ids stay stable - saved player values follow
the setting, not its position.

## Add a setting

Covered in [Step 6: Your Own Settings](Step-6-Custom-Settings) - one Data Asset plus
one Blueprint event.

## Scan paths

**Project Settings → Plugins → OptiKit → Definition Scan Paths** lists the content
roots scanned at startup (`/OptiKit` by default). Add your own root (e.g.
`/Game/Settings`) for your assets; remove `/OptiKit` entirely if you want to ship an
exclusively custom catalog.

## Value ranges and formatting

Float/Int definitions expose **Min/Max/Step**, **Display Fraction Digits** and
**Value Format Text** (`{0}%`, `{0}°`). **Edit Condition** disables a row while
another setting has (or lacks) a value - e.g. subtitle size while subtitles are off.
**Requires Confirmation** puts the row behind the countdown dialog;
**Requires Restart** shows the restart notice after a change.

Next: [Step 4: Key Rebinding & Controls](Step-4-Key-Rebinding)
