# Xindong Sanchuanyi (Heart Choice)

An interactive campus romance visual novel prototype — your first week of university, three people you keep running into, and 18 choices that decide who you walk toward.

| Start | Mid-game | Ending |
| --- | --- | --- |
| ![Start screen](screenshots/start.png) | ![Mid-game choice](screenshots/midgame.png) | ![Ending card](screenshots/ending-luran.png) |

## Features

- **Full story arc in one file** — prologue, three chapters, and a finale covering the first week of the semester, from the chaotic first day to the school festival.
- **18 choice points** — every scene ends in a three-way choice; a progress bar tracks your place in the story.
- **Affection system** — three love interests (Lu Ran, the basketball captain; Shen Mo, the quiet top student; Gu Yanxi, the drama-club president) each have a live affection score shown as hearts.
- **Route lock + ending thresholds** — a key choice locks your route; a character ending requires affection ≥ 45 with a lead of at least 5 over the runner-up, so scattered choices have real consequences.
- **4 endings** — one per love interest, plus an independent "your own spotlight" ending for players who choose no one.
- **Exportable ending card** — your ending is rendered as a shareable card and can be downloaded as a PNG.
- **Personalized text** — enter your name at the start and it is woven into the story and your ending card.
- **Zero dependencies** — a single self-contained HTML file with inline CSS and JavaScript; no build step, no assets, works offline.

## How to play

Open `index.html` in any modern browser and tap "开始开学第一天" (Start your first day). A full run takes about 8–12 minutes. It also works as-is on GitHub Pages.

## Tech

- Single-file HTML/CSS/JavaScript.
- Story data, scoring, and ending logic are plain JS structures; the ending card PNG is drawn with Canvas 2D.
- Responsive, mobile-first layout (max width 560px) with serif typography for a novel-like reading feel.

## License

[MIT](LICENSE)
