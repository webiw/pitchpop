# Pitch Pop!

Sing your way through eight rings. Your voice controls how high the ball flies.

![Pitch Pop! A winged yellow ball follows a dotted path through colorful rings.](preview.png)

## Play

Download the repository, unzip it and open `index.html` in your browser. The game runs offline with no build step.

1. Select **Start singing** and allow microphone access.
2. Hold a comfortable low note. That becomes your **Do**, so leave room to sing an octave higher.
3. Sing **Do, Re, Mi, Fa, Sol, La, Ti, Do**. Keep the marker in the green zone to fly through each ring. You can hum or sing any syllable.

The yellow arc shows the time left. Tap the speaker beside the note to hear it. The timer pauses while you listen. If you miss a ring, the ball falls.

Choose **Watch demo** to hear the scale first. With **Play without mic**, drag up or down or use the arrow keys. Press **Esc** to pause or resume.

## Microphone access

Pitch Pop! processes audio in your browser. It never saves or uploads your voice. Your best score stays in the browser.

If your browser blocks microphone access for local files, serve the game from the project folder with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000` in your browser and select **Start singing**. For a hosted copy, use HTTPS.
