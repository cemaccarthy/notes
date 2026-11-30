# Features & Fixes for Pickup

> This is a list of the fixes and new features that are planned to get added into the webapp "Pickup". For the checklist under the heading "Current Fixes and Features", the items closer to the top are to be considered more impoerant. Under the heading "Old Fixes and Features to Be Added", the or


## Old Fixes and Features to Be Added
- [x] Remove the "CRT effect" toggle under the general tab in settings
- [x] Move the toggle "Interface sounds" to the looks tab, get rid of the general tab, and rename the looks tab to "General"
- [x] Add keyboard shortcuts for articulations
- [x] Change the shortcut for rests from `[command] + [any number key (1-7)]` to `[Z] + [any number key (1-7)]` (The command, `[command] + [3]` takes a screenshot, so it interfers with any command using `[command]` with the number keys)
- [x] Make it so that the stem direction is normal, even if other voices where used, when only one voice is present in a measure
- [x] Update the length of the barlines. They aren't exact enough
- [x] Make is so that iPhone users, the top menu bars get condensed, and they have to press a button to bring them down
- [x] Add a small button that is a painting palette, this opens up a styling pop up. From here users should see a toggle that toggles between joining beams, and splitting beams. Then bellow that there sound be three directionality specifier buttons (with icons) for joining/splitting beans to the left of the chosen note, to the right, or both. When this menu menu, everything on screen should dissapear, other than the score, the tab to the left with the other tracks, and the very top menu bar with the current tracks name. Below the very top track should be the menu where the user makes the selection for joining the beams. There should be two buttons at the bottom of the screen. In the left hand corner there should be the voices button. Here users pick for which voice do they currently want to stylize the beams. The button to the right in the corner should say "Done", and bring everything back and gets rid of the stylizing menu. 
- [x] Fix the issue where sometimes the direction of the notehead when two voices are being used is wrong. When voice one and two are being used in the same measure, voice one's stems are up, and voice two's stems are down, always. If only voice one is being used in that measure, the stem direction should be normal, and it should be based on the typical factor like where the note is placed to determine the direction of the stems, but only when it's just voice one in that measure. 
- [x] Add the keyboard shortcut `[command] + [Z]` to undo the last action. 
- [x] Fix the slurs, specifically when two or more voices are being used. 