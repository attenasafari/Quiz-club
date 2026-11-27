# Quiz Club

Short, playful quiz game — daily tables, five-question rounds, and friend challenges.

## Stack

- Next.js (App Router) + TypeScript + Tailwind CSS v4

## Run locally

```bash
npm install
npm run dev
```

Dev server: [http://127.0.0.1:3847/Quiz-club/](http://127.0.0.1:3847/Quiz-club/)

```bash
npm run build
```

`output: "export"` writes a static site to `out/`.

## Deploy

Pushes to `main` run [`.github/workflows/pages.yml`](.github/workflows/pages.yml), which builds the static export and deploys it with the official GitHub Pages actions.

Live: [https://attenasafari.github.io/Quiz-club/](https://attenasafari.github.io/Quiz-club/)

One-time setup in the GitHub repository:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Quiz Club home |
| `/explore` | Search, categories, saved quizzes |
| `/category/[id]` | One category |
| `/quiz/[id]` | Quiz detail |
| `/play/[id]` | Five-question round |
| `/results/[id]` | Score and share |
| `/challenge` | Friend challenges and rankings |
| `/leaderboard` | Sample weekly board |
| `/profile` | XP, streak, achievements, history |
| `/settings` | Guest name, timer, reset |

Atena’s case-study portfolio: [atena-safari-portfolio](https://attenasafari.github.io/atena-safari-portfolio/).
