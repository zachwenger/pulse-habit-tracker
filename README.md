<div align="center">

# `● PULSE`

**The hunter habit tracker. Your habits are quests, and you only rank up when one becomes a real habit.**

[**Try it live →**](https://zachwenger.github.io/pulse-habit-tracker/)

<img src="screenshots/home.jpg" width="300" alt="PULSE home screen with a weekly boss and quests"> &nbsp; <img src="screenshots/status.jpg" width="300" alt="Hunter status with the Orc Warlord boss fight">

</div>

---

A lot of habit apps are bloated or want a subscription, so I built my own. It opens fast, works offline, and keeps your data on your phone.

This repo is the showcase and the live build. The source code is private. If you're hiring or just curious, email me and I'll walk you through it.

## What it does

- **Tells you when it's actually a habit:** a quick trial every two weeks tracks how automatic it feels. Once it sticks, you conquer it and it comes off your list
- **Weekly gates:** 12 bosses from a goblin to a dragon. Every quest you do is a hit
- **Ranks worth chasing:** conquer real habits to go from E to S. Each rank unlocks a color, an XP boost, rest days and a bigger emblem
- **Unbroken, the rank you can lose:** it sits above S, and you only keep it by beating 3 of every 4 weekly gates
- **Share cards:** beat a boss and post it. Made on your phone, and it never shows your habit names
- **You vs last week:** a race against your own score, not strangers
- **Not into games?** One switch turns it into a plain tracker
- **Works around real life:** daily or a set number of days a week, and you pick when your day ends
- **Four kinds of habits:** once a day, a set number of times a day (3x, 5x, whatever), amount goal (pages, oz, minutes), and one and done
- **Fits your screen:** rows tighten up on their own so a normal list needs no scrolling
- **Hard to mess up:** a finished habit locks until midnight, every tap has an undo, and you can reset today
- **A graph for every habit:** streaks, a 30-day trend, best weekdays, and a 12-month grid
- **Your look:** themes, custom colors, text size, reduced motion, higher contrast
- **Backup and restore** to a file you own

## How I built it

- Plain HTML, CSS and JavaScript. No framework.
- The bosses are original art, drawn in code as SVG
- Installable web app with a service worker, so it works with no signal and updates itself
- A release script strips and compresses my source into the build you see here

## Security and privacy

I study cybersecurity, so I treated this like a real target even though it's a small app.

- **No server, no account, no tracking.** Habits live in your browser's storage. The only outside request is Google Fonts.
- **Hash-locked scripts:** the browser only runs the exact code I shipped, so injected scripts get blocked
- **Attack tested:** I fill every saved value with hostile junk and check that nothing runs
- **User text is escaped** before it reaches the page, to block script injection
- **Saved data is checked on every load.** Bad entries get repaired or dropped, and sizes are capped
- **Backups are checked** before a restore can touch anything

Found a security problem? Email `zachwenger.dev@gmail.com` with `[PULSE security]` in the subject.

## Put it on your phone

Open the [live app](https://zachwenger.github.io/pulse-habit-tracker/), tap Share, then **Add to Home Screen**.

---

<div align="center">

Built by [Zach Wenger](https://github.com/zachwenger) · © 2026, all rights reserved

</div>
