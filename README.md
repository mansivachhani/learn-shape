# Shape & Color Safari

A playful browser game to help kids learn **shapes** and **colors** through quick rounds, voice prompts, and instant feedback.

## Live Demo

- https://learn-shape.vercel.app/

## Features

- Interactive rounds with prompts like `Find the red circle!`
- Click/tap matching shape cards
- Dynamic `Shapes Known` progress tracker for parents
- Mini shape tiles with green checkmarks for learned shapes
- Mastery celebration when all shapes are learned
- Correct/wrong feedback with animations and confetti on every guess
- Adaptive practice queue that brings missed shapes back for review
- Learning Coach with shape facts and practice guidance
- Optional hints that highlight the correct answer and adjust scoring
- Saved safari progress with `Continue Safari` and `Start Fresh` options
- Restored score, streak, best streak, and level across sessions
- Speech synthesis prompt playback with `Hear` button
- Dark mode toggle with saved theme preference
- Responsive UI for desktop and mobile
- Attractive start screen with animated `Start Safari` button
- Compact responsive controls: `Hear`, `Restart`, and `Next Round →`

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript

No build tools or dependencies required.

## Run Locally

From the project folder:

```bash
python3 -m http.server 4173
```

## Gameplay

1. Click `Start Safari`.
2. Listen to or read the clue.
3. Use `Hear` or `Use Hint` when needed.
4. Tap the matching color + shape card.
5. Watch the matching shape receive a green checkmark.
6. Missed shapes return in future rounds for extra practice.
7. Continue until all nine shapes are mastered.

## Shapes

The game currently covers nine unique shapes:

- Circle
- Square
- Triangle
- Star
- Diamond
- Oval
- Rectangle
- Hexagon
- Pentagon

## Progress & Learning Support

- `Shapes Known` tracks unique shapes answered correctly, independent of color.
- Each mastered shape receives a green checkmark in the progress card.
- Missed shapes are added to a retry queue and return in later rounds.
- The Learning Coach shows shape facts and identifies the current practice focus.
- Progress is saved locally in the browser so families can continue later.
- `Start Fresh` clears the saved safari and begins a new learning journey.

## Project Structure

- `index.html` - complete app (markup, styling, logic)
- `README.md` - project documentation
- `vercel.json` - Vercel static deployment configuration

## Customization

You can update these in `index.html`:

- `SHAPES` array to add/remove shape types
- `COLORS` array to change color palette
- `SHAPE_FACTS` to update Learning Coach content
- scoring/level logic in `onTileClick()` and `newRound()`
- speech rate/pitch in `speak()`
- saved progress behavior through `SAVE_KEY` and `localStorage`

## Notes

- Voice depends on browser and OS speech synthesis support.
- Best experience with sound enabled.
