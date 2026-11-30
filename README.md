# Tempo

A minimalist page for daily reminders and goals with deadlines. One HTML file, no build step, no dependencies.

## Features

- **Daily reminders** with a time of day. They reset each morning and turn orange once their time has passed and they are still open.
- **Goals** with a finish date, a live countdown (days, then hours and minutes on the last day) and overdue tracking.
- **Progress** from checklist steps you add to each goal, or from the share of time used when a goal has no steps.
- **Light and dark** themes that follow your system setting.
- Your list is saved in the browser's local storage. Nothing is sent anywhere.

## Run it

Open `index.html` in a browser. That is all.

## Host it on GitHub Pages

1. Push this repo to GitHub.
2. In the repo, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. Your site appears at `https://<your-username>.github.io/<repo-name>/` after a minute.

## Notes

- Data lives in each browser's local storage, so a list does not move between devices. To add cross-device sync, point `save()` and the load step in `index.html` at a backend of your choice.
- Fonts (Inter and Space Grotesk) load from Google Fonts. Without a connection the page falls back to system fonts.

## License

MIT. See `LICENSE`.
