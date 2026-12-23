# RoyalsMS HP Settings Optimizer

A free, static MapleRoyals AutoHP/AutoMP and potion-efficiency calculator.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.

## Features
- Standard HP and Magic Guard HP/MP calculations.
- Optional Hyper Body (+60%, with the workbook's 30,000 resource cap).
- Boss thresholds and custom damage threshold.
- Potion recovery and efficiency for all 11 listed potions.
- Editable boss thresholds and one unified potion price list.
- Local browser saving and settings export/import.

Potion efficiency compares nominal potion recovery against its price. Fixed-recovery potions use their listed recovery amount; percentage potions use the effective maximum HP or MP for the relevant resource. Boss reference suggestions update from the current character inputs and selected options.


## Version 3 interface updates
- Boss selector is positioned above character resource inputs.
- Magic Guard displays Maximum HP and Maximum MP side by side.
- Tick recommendation cards include the top suggested potion and omit the maximum-resource-used line.
- Potion Recommendations show the top two applicable potions first, with the remaining list expandable.
- Boss reference is titled All Boss Setting Recommendations and displays numeric tick values without a Tick prefix.
