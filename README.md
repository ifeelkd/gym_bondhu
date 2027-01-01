# Gym Bondhu

A lightweight, single-file personal workout planner built for mobile and desktop. No backend, no accounts, no build step—just open `index.html` and start training.

## Features

- **Personalized setup**: Answer a quick set of questions about your goal (`muscle`, `fat loss`, `strength`, `general fitness`, or `Hyrox`), experience level, weekly schedule, session length, equipment, muscle focus, and joints to go easy on.
- **Today view**: Log sets, record working weights (saved locally per exercise), swap exercises through available alternatives, and reset a session if needed.
- **Built-in rest timer**: Starts automatically after logging a set, with `+15s`, `Skip`, and gentle vibration on supported devices when rest ends.
- **Week view**: See your full weekly split at a glance along with estimated hard sets per muscle group.
- **Dark mode & persistence**: Follows system preference with a persistent light/dark toggle. All preferences, logs, and weights are stored in `localStorage`.

## Run locally

Open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
python -m http.server 8000
```

## License

MIT
