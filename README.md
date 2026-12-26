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

## Accounts and privacy

Choose **Sign up** to create a local account. Each site and browser has its own accounts. Records are encrypted in local storage using AES-GCM with a password-derived key. There is no cloud sync, password recovery or automatic backup. Clearing site data, switching browsers or losing the password can make entries unavailable. Log out on shared devices.

The reserved owner account uses server verification. The first successful owner login on the original browser migrates that app’s earlier records into its encrypted local account. Other users start with an empty profile. Local accounts cannot access the owner's AI service.

## Run locally

Use Node.js 22 or newer. Run `node server.mjs` and open [127.0.0.1:3000](http://127.0.0.1:3000). Local sign-up works without external services. Configure `APP_PASSWORD` and optionally `GROQ_API_KEY` through your host’s secret settings. Update the allowed origins in `server.mjs` for other hosts. The owner-only mentor sends questions, the selected role and a summary to the AI provider.
