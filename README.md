# Maths bingo (GCSE resit)

A single-page classroom bingo game for GCSE maths resit learners. Open `index.html` in any browser — no install needed.

## How to play
1. Pick a topic from the **Topic** dropdown (or *Mixed*). 25 answers appear on the board.
2. Students choose **10 of the 25 answers** and write them on their card (or tap 10 on screen if playing on their own device).
3. Press **Start calling questions**. Each question appears in the big panel; press **Reveal answer** when ready, then **Next question**.
4. When a student shouts bingo, press **Bingo!** for a fanfare and confetti. (A student playing on their own screen triggers it automatically when all 10 of their answers are called and crossed off.)
5. Every question asked is added as a numbered bubble in the **Questions asked** panel. Tap a bubble (or **Show all answers**) to check a student's bingo; tick **Highlight called answers** to mark them on the board.

## Printable cards
Press **Print cards** to make a class set from the current game's 25 answers. Choose how many cards (up to 60) and either:
- **10 empty boxes**, with all 25 answers listed so students choose their own, or
- **10 answers already filled in**, a different random set on each card.

Cards print 3 to a sheet of A4. Opened directly in a browser, **Print** prints them. In the hosted (Claude artifact) version, use **Download printable cards** to save an HTML file that opens the print window. Pressing New game deals new answers, so print the cards after choosing the topic and before starting the game.

Keyboard: `N` / `→` next question, `A` reveal answer.

Topics are grouped by area in the dropdown. Choose one narrow subtopic, *All …* for a whole area, or *Mixed (all topics)*:

- **Number:** order of operations (BIDMAS) · negative numbers · multiplying and dividing · factors, multiples and primes · decimals
- **Fractions, decimals and percentages:** fractions of amounts · converting fractions, decimals and percentages · adding and subtracting fractions · multiplying and dividing fractions · simplifying and equivalent fractions · mixed numbers and improper fractions · percentages of amounts · percentage increase and decrease · one amount as a percentage of another
- **Ratio and proportion:** simplifying ratios · sharing in a ratio · direct and inverse proportion · speed, distance and time · converting units
- **Algebra:** simplifying expressions · substitution · solving linear equations · expanding brackets · factorising · sequences
- **Geometry and measures:** area and perimeter · angle facts · angles in polygons · volume · Pythagoras' theorem · circles (in terms of π)
- **Probability and statistics:** averages and range · probability
- **Powers, roots and rounding:** squares, cubes and roots · index laws · rounding · estimation · standard form

Each subtopic has a question generator, so every game uses fresh numbers. Each game deals 25 questions whose answers are all different. To add a subtopic, add a generator function to the `AREAS` object in `index.html`. It should return `[question, answer]`, or `null` to skip a bad roll.
