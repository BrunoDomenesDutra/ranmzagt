# 7. Making translation look like the game

In **Overlay › Capture**, in the **Text** card:

<p align="center"><img src="media/en/captura-texto.png" alt="Text card, in Overlay › Capture" width="720"></p>

- **Font**: choose among the fonts in the `fonts/` folder, next to the program, **every font installed in Windows** or the system default (Arial). The preview just below shows how it looks. To use a new font, install it in Windows or put the file in the `fonts/` folder and open the program again.
- **Text color**: white by default; change it to match the game palette.
- **Font size** and **Line height**: adjust so the text is readable and well spaced.
- **Auto-fit** (on by default): shrinks the font until the translation fits where the original text was. When off, a translation longer than the original spills past that spot and may cover nearby text. Tip: with Auto-fit on, keep the **Font size** high — the program finds the largest size that fits by itself.

In the **Background and Outline** card:

<p align="center"><img src="media/en/captura-fundo.png" alt="Background and Outline card, in Overlay › Capture" width="720"></p>

- **Background**: draws a dark box behind the text (with adjustable opacity), to keep it readable over any scenery.
- **Outline**: draws a border around the letters, with adjustable thickness and color — it can be used on its own or together with the background.
- **Glass effect**: instead of the dark box, it blurs the game image behind each block, like frosted glass. Over browser videos and many games, the blur shows the scene from a moment earlier and refreshes from time to time, for example on each new translation. It sits right below *Show background* and only turns on with the background on. *Background opacity* also applies to it: higher values look darker and show less blur. When Inpaint rebuilds the background, the glass does not show. On slanted text, the dark box shows instead of the glass. On Windows 11 the box has rounded corners; on Windows 10, square ones.

## How long translation stays on screen

In **Display**, choose how long the screen capture translation stays visible after it shows up: 1 minute (default), 2, 5, 10 minutes or *Never*, which keeps the translation on screen until you clear it or translate again. To remove it sooner, press the clear shortcut or translate again.

The same card has **"Hide the translation from recordings and streams"**: when on, the translation stays on your screen normally, but does not show up for capture programs. Useful for recording the game without the translation on top. It only applies to screen capture.

<p align="center"><img src="media/en/captura-exibicao-duracao.png" alt="Display card, in Overlay › Capture" width="820"></p>

> It only works with programs running **ON THIS PC** (OBS, Game Bar, NVIDIA ShadowPlay, etc). Recording with a capture card, the translation shows anyway — Windows is the one hiding the window, and what goes out through the video cable is the whole screen.

---
