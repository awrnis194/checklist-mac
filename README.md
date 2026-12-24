# Checklist for Mac

**A daily checklist where the sky shows your progress.** In the original theme, the sun starts at first light and has fully risen once everything's done.

![Checklist with the Butterfly Nebula theme](assets/butterfly-nebula.jpg)

## What it does

- Shows one day at a time, next to a calendar of how each day went
- Handles repeating tasks and streaks, and brings over unfinished tasks with one click
- Fixes typos as you finish a word, but only when there's no real doubt. ⌘Z takes a correction back, and it never makes that one again
- Has keyboard shortcuts for everyday actions, plus a command-line tool
- Needs no account and never connects to the internet. Your list is a file on your Mac

## 58 themes

They're live scenes that move slowly, or not at all if you'd rather.

| Golden Hour | Northern Lights | Event Horizon |
|---|---|---|
| ![Golden Hour](assets/golden-hour.jpg) | ![Northern Lights](assets/northern-lights.jpg) | ![Event Horizon](assets/event-horizon.jpg) |
| **Cassini** | **Opal** | **Sapphire** |
| ![Cassini](assets/cassini.jpg) | ![Opal](assets/opal.jpg) | ![Sapphire](assets/sapphire.jpg) |
| **Tokyo Rain** | **Moon Jelly** | **Sakura** |
| ![Tokyo Rain](assets/tokyo-rain.jpg) | ![Moon Jelly](assets/moon-jelly.jpg) | ![Sakura](assets/sakura.jpg) |

*All screenshots use made-up tasks.*

## How it's made

- SwiftUI and Metal, about 9,100 lines of Swift with no dependencies
- A shader draws the scenes on the graphics card and stops drawing once nothing is moving
- The shader keeps the light down wherever there's text. Tests measure the finished picture of every theme to make sure you can read it
- When autocorrect isn't sure, it asks the language model built into macOS, so nothing you type leaves the Mac
- 73 tests

## Status

Version 1.3, in active development. There's no public download yet. It needs macOS 26 or later and Apple silicon.

You can try the older web version at **[checklist-app.pages.dev](https://checklist-app.pages.dev)**. It uses sample tasks, and your changes stay in your browser.

The source code is private.

---

The Butterfly Nebula theme is made from NASA's Astronomy Picture of the Day for February 1, 2004, ["M2-9: Wings of a Butterfly Nebula"](https://science.nasa.gov/image-article/apod-2004-february-1-m2-9-wings-of-a-butterfly-nebula/). Photo: B. Balick (University of Washington) et al., WFPC2, HST, NASA.
