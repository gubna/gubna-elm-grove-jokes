# Elm Grove Jokes 😂

388 short, clean jokes and one-liners that rotate on the **Elm Grove** Home Assistant dashboard screensaver, one every 2 minutes.

| File | What it is |
|---|---|
| `jokes.txt` | Numbered list, one joke per line, with an emoji (and the comedian's name where known) |
| `jokes.json` | Same jokes as JSON: `[{"joke": "...", "author": "..."}]`, handy for ESPHome screens, scripts or other cards |

## Using it in Home Assistant
The screensaver is a small custom Lovelace card (`custom:joke-screen-card`) on a panel view, plus an idle timer that jumps to that view after a few minutes without a touch. The card picks a new joke every 2 minutes and scales the text to fill the screen.

## Adding jokes
Add a line to `jokes.txt` in the same format (`N. Joke text 😄  — Author`), keep it short enough to read from across the room, and check it isn't already in the list.
