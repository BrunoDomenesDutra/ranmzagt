# 5. Keyboard shortcuts

| Shortcut | Default | What it does |
|---|---|---|
| Select area | `Numpad7` | Opens the selector to choose where the screen capture text is; removes the added areas |
| Add area (up to 5) | no key | Adds one more area to screen capture, without removing the others (see [step 2.6](/en/Manual/quick-setup.md)) |
| Clear areas | no key | Removes all screen capture areas |
| Translate (paragraph mode) | `Numpad8` | Captures and translates joining nearby lines into a block — dialogues |
| Translate (line mode) | `Numpad9` | Captures and translates each line on its own — menus and lists |
| Translate with AI Vision (paragraph mode) | `Numpad5` | Same as `Numpad8`, but sending the image to the AI (see section 8) |
| Translate with AI Vision (line mode) | `Numpad6` | Same as `Numpad9`, but sending the image to the AI (see section 8) |
| Retranslate (no cache) | `Numpad4` | Repeats the last translation without using saved translations (see below) |
| Clear overlay | `NumpadDecimal` (numpad decimal) | Hides the screen capture translation |
| Toggle subtitles | `Numpad0` | Turns on continuous automatic translation (see section 9) |
| Select subtitle area | `Numpad1` | Chooses where the game subtitle is |
| Move the subtitle | `Ctrl + Numpad1` | Shows where the subtitle translation appears, to drag it with the mouse (see section 9) |
| Show/hide the selected areas | `Numpad2` | Shows the outline of the configured areas |
| Show/hide floating toolbar | `NumpadSubtract` (numpad minus) | Opens or closes the floating button toolbar (see section 3) |

> **Retranslate (`Numpad4`).** Every translation is saved in the profile, and the same text does not go to the API again: it comes out instantly and at no cost. The downside is that, if the AI translated something wrong, the mistake comes back every time the text shows up. `Numpad4` repeats the last translation, in the same mode (paragraph, line or Vision), without looking at what is saved, and the new translation replaces the old one. It works on screen capture translations, by shortcut or by the floating toolbar; Subtitle Mode is not included.

All of them can be changed in **General › Shortcuts** — pick another key and, if you want, combine it with Ctrl/Alt/Shift. If you choose a **letter or a number** from the top row, you **must** use at least one modifier (Ctrl, Alt or Shift), so it does not get in the way of the game's normal controls (which use WASD and slots 0–9 all the time). Numpad, F1–F12 and the navigation keys work on their own — the **Digits** and **Navigation** groups help people on laptops without a numpad.

<p align="center"><img src="media/en/geral-atalhos.png" alt="General › Shortcuts tab" width="820"></p>

> **Shift with a numpad key does not work.** With NumLock on, Windows turns Shift + numpad key into the navigation key (Shift + Numpad7 becomes Home), and the shortcut does not fire. Combine numpad keys with Ctrl or Alt.

> Shortcuts only work when the game window is in focus (that is, when the Ranmza GT settings window is not in the foreground). This way you can type normally in the settings fields without triggering commands by accident.

---
