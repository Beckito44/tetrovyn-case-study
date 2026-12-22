<img src="assets/cover.png" width="100%" alt="Tetrovyn: WHOOP, food, gym and habits in one daily score">

# Tetrovyn

Tetrovyn is a personal dashboard that puts my WHOOP data, workouts, food, water and goals in one place and turns them into one score a day.

**Status:** live, and I'm the main user. Per-user accounts are built, and opening it to more people is next. The source is private because it's wired to my own health data.

*Every number in these screenshots is invented. None of it is my real health data.*

## The problem

WHOOP knows how I slept. A lifting app knows what I benched. A food app knows what I ate. None of them can tell me whether the things I do during the day line up with how recovered I am the next morning.

## What it does

<img src="assets/whoop-charts.png" width="100%" alt="WHOOP recovery, sleep and strain charts, plus a chart of which habits line up with better recovery">

**What moves your recovery** compares the morning after I did a habit with the morning after I skipped it, over 90 days. It needs at least four of each before it shows anything. It's a pattern in my own data and doesn't prove cause.

<img src="assets/habit-charts.png" width="100%" alt="Calendar and charts for score, habits, weight, protein and water">

- **Daily score.** A weighted average of habits, gym, food and WHOOP numbers. Anything I haven't set up is left out instead of counting as zero.
- **Gym coach.** Logs lifts and suggests the next session's weight.
- **Food logging.** Claude estimates calories and protein from a photo or a sentence. Foods I've logged before skip the AI call.
- **AI mentor.** Answers questions using that day's data, by text or voice.
- **Reminders.** Push notifications for whatever is still undone.

<img src="assets/gym.png" width="100%" alt="The gym page with set logging and a weight trend">

## How it's built

```mermaid
flowchart TD
    W[WHOOP API] --> S[Vercel functions]
    P[Phone and laptop] <--> D[Supabase]
    P --> S
    S --> C[Claude]
    S <-->|encrypted tokens| D
    T[Timer, every 15 min] --> S
    S --> N[Push reminders]
```

## Problems I had to solve

**WHOOP kept disconnecting.** WHOOP replaces the refresh token every time it's used and cancels the old one. When the tokens lived in my browser, one closed tab at the wrong moment broke the connection for good. Now they're stored encrypted on the server, and a timer refreshes them even if I don't open the app for days.

**My phone could erase my laptop's data.** The first version saved everything as one block, so whichever device saved last won. Now each change syncs on its own, and edits to the same item on two devices are merged.

**The score had to match everywhere.** The app and the reminder service both calculate it, so the rules live in one file that both of them use.

**Health data needs real locks.** Each account can only reach its own rows, signed-out visitors can't read any, and the WHOOP login uses a one-time code that expires in 10 minutes.

## Next

- Open sign-up for people outside my own account
- More automated tests. The server side has a small set and the screens are checked by a script at three sizes
- A team version where friends compare recovery across different wearables. The data parsing is written and tested, and the app isn't built

## Built with

JavaScript with no framework, Supabase, Vercel functions, WHOOP API, Claude API, web push

I built this with Claude Code. I decide what it tracks and how the score works. AI wrote most of the code.

*Tetrovyn isn't affiliated with WHOOP and doesn't give medical advice.*
