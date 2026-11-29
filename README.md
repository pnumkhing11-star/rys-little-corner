# RY's Little Corner · มุมเล็กๆของ RY

A free, standalone static website for focus time, creative prompts, daily activities, and tiny skill challenges.

## Features
- Custom countdown timer and configurable Pomodoro cycles.
- Drawing prompts for people, animals, objects, and places, with watercolor, colored-pencil, and line-art options.
- Writing prompt generator for genre, theme, ending, mood, and key events.
- Chinese / English language picker with small practice missions.
- Daily activity picker across drawing, fiction writing, reviewing lessons, and language learning.
- 30 small skill challenges.
- Recent prompt history and Pomodoro preferences saved in this browser using localStorage.

## Run locally
Open `index.html` in a modern browser. Or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Free hosting
This repository is configured for GitHub Pages using GitHub Actions. In the repository settings, open **Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow publishes this site automatically when changes are pushed to `main`.

## Privacy
No account, server, database, or API key is required. Timer settings and history stay in this browser's localStorage. Google Fonts are loaded externally when online; local system fonts are used as fallbacks.
