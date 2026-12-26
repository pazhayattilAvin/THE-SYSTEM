# THE SYSTEM

[Open THE SYSTEM](https://the-system-p9u0.onrender.com) · [Daymark on its own branch](https://github.com/pazhayattilAvin/THE-SYSTEM/tree/habit-wheel)

THE SYSTEM is a personal dashboard for daily tasks, workouts, nutrition, health and finances. The calendar counts local dates from 1 January 2027. Before that date it shows a countdown. The day count then continues without a fixed end date.

## Screenshots

These captures show the local web app with a fresh browser profile.

| Player status | Daily quests | Training |
| --- | --- | --- |
| ![Player status and level](docs/screenshots/status.jpg) | ![Daily checklist](docs/screenshots/quests.jpg) | ![Workout settings and energy estimate](docs/screenshots/training.jpg) |

## Try a daily check-in

1. Open **Quests** and complete a task, then return to **Status**.
2. Log an exercise in **Training** and record meals under **Nutrition**.
3. Use **Analytics** to review activity. **Finance** tracks income and expenses.
4. Use **Focus** for timed sessions and **Calendar** for date-specific notes.

## Run the interface

From the main branch, run `python -m http.server 8000` and open [localhost:8000](http://localhost:8000). The page loads [app.js](app.js) directly.

## Data and mentor access

The app saves records in browser local storage. Clearing site data removes them. A static server can display the interface, but AI replies require a backend at `/api/mentor`. The request includes the question, selected role and a summary of app data. Use sample entries when demonstrating the app.
