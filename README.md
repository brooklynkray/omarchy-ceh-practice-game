<h1 align="center">CEH Practice</h1>

<p align="center"><b>Revision as a fighting game. You against the exam.</b></p>

<p align="center"><a href="https://brooklynkray.github.io/omarchy-ceh-practice-game/"><img src="docs/fight.png" alt="A question opening with FIGHT! and two health bars, you against the exam" width="100%"></a></p>

<h3 align="center"><a href="https://brooklynkray.github.io/omarchy-ceh-practice-game/">▶ Play it now, free, in your browser</a></h3>

A practice quiz and mock exam app for the **EC-Council Certified Ethical Hacker (CEH v13)** exam, organised by the 20 official modules.

All the questions are original study questions with explanations, written for revision. They are **not** real exam questions or braindumps.

| Pick your fight | Every answer explained |
|---|---|
| ![The menu: quick quiz, module drill, mock exam](docs/menu.png) | ![A correct answer with its explanation](docs/question.png) |

## Features

- **Quick quiz:** 20 random questions, with the answer and explanation shown after each one
- **Module drill:** every question from one module
- **Mock exam:** timed, with flagging and free navigation, and no answers until you submit
- **Review mistakes:** go over the questions you last got wrong
- **Progress:** accuracy for each module, saved in your browser
- **Arcade style:** fighting-game health bars (you against the exam), combos, K.O. screens and hacker ranks
- **Music:** five original loops made live in the browser: Grime (140 BPM eskibeat), UK Drill, 2-Step Garage, Jungle and an Arcade fighting-stage track. It opens on Grime; press N to switch tracks or turn the music off.

## Run it

Use the link above, or keep your own copy. It runs in any modern browser, on Linux, Windows or macOS, with nothing to install. Download the ZIP (green **Code** button → **Download ZIP**), unzip it, and open `index.html` in your browser.

On **Omarchy**, install it into Game Vibes:

```bash
omarchy games vibes install https://github.com/brooklynkray/omarchy-ceh-practice-game
```

## Controls

| Key | Action |
| --- | --- |
| ↑ ↓ / W S | Move |
| A–D / 1–4 | Answer |
| Enter / Space | Choose, next question |
| ← → | Previous / next (mock exam) |
| F / S | Flag / submit (mock exam) |
| Esc | Pause / back |
| M | Sound on or off |
| N | Change music track |
| ? | Help |

## Adding questions

The questions live in `questions-*.js` files. Each module's questions are one `addQuestions(module, [...])` call with entries in this form:

```js
["Question text?", ["Correct answer", "Wrong", "Wrong", "Wrong"], "Explanation."]
```

Always write the correct answer first, because the app shuffles the options. Keep the wrong answers believable and about as long as the right one, so length never gives it away. Add new questions to the end of a module's list, so saved progress stays valid. A new file also needs a `<script src>` line in `index.html`.

## Status

300 questions across modules 1–5 and 7–20. Module 6 (System Hacking) has no questions yet, so contributions for it are welcome.

This is an independent study project. It isn't affiliated with or endorsed by EC-Council.

## Licence

[MIT](LICENSE). Use it, change it and share it.
