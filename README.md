# One year fitness plan

An installable phone app for a 52-week plan: fat loss, then muscle building. It also tracks daily career study.

**Open it:** https://ahnaf-sahriar.github.io/fitness-plan/

## What it does

- **Today:** the day's checklist, the workout with set-by-set logging and a rest timer, plus weight, steps and measurements.
- **Plan:** the 52-week roadmap. Home training (weeks 1–8), gym fat loss (9–26), then two muscle-building blocks (27–52). Every exercise has a turnable 3D figure that highlights the muscles it works.
- **Food:** a meal log with calories and protein. Daily targets come from the Mifflin-St Jeor equation.
- **Career:** daily logs for Product Management and BCS preparation, with summaries, a BCS preliminary syllabus checklist and a Pomodoro focus timer.
- **Progress:** three separate lines for how regularly you do BCS, Product Management and workouts, a day-by-day log, workouts done and missed, the weight trend, and backup.

## Install on your phone

**Android (Chrome):** open the address above, then tap **Install app** (or ⋮ → **Install app**). It opens full screen from its own icon and works without internet.

**iPhone (Safari):** open the address, then tap Share → **Add to Home Screen**.

## Your data

- Everything you log is saved only on your phone, inside the browser. Nothing you log is uploaded to this website or to GitHub.
- The app asks the browser to keep that storage when the phone runs low on space. Uninstalling the app or clearing Chrome's data for this site still deletes it.
- Back up now and then: **Progress → Copy backup** (or **Save backup file**). To restore, paste it in or choose **Restore from file**.

## Updates

When new files are pushed here, the app picks them up the next time it opens with internet. Your log is not affected.

## Changelog

### 16 Dec 2026: QA fixes
- Weights, steps and measurements typed with a comma (for example `86,5`) are now read correctly. Before, they were silently ignored.
- Career: changing the minutes or the daily goal no longer closes the keyboard or jumps the page.
- Food: tapping **Copy yesterday** twice no longer duplicates every meal.
- Focus timer: changing the minutes mid-cycle no longer changes the running cycle or the minutes it adds. If the app was closed during a cycle, the break is now timed from when the cycle actually ended.
- The phone's back button closes an open pop-up instead of leaving the screen.
- "Today" moves to the new day after midnight, and after the app has been in the background for over 30 minutes.
- Restoring a pasted backup now needs a second tap, so a log can't be replaced by accident. Added **Restore from file**.
- Bigger tap targets for the info buttons, the − and + quantity buttons and the text links. Long topics and summaries wrap instead of overflowing.
- Asks the browser not to clear the app's storage when the phone runs low on space.
