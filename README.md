# Job Tracker

A simple board for tracking job applications, in a single `index.html` with no libraries and no account.
Your data stays in your browser.

**Live:** https://yoavkokos4.github.io/job-tracker/

| Light | Dark |
|---|---|
| ![Job Tracker, light mode](docs/screenshot-light.png) | ![Job Tracker, dark mode](docs/screenshot-dark.png) |

## Features
- **A calm board:** five columns (Wishlist, Applied, Interview, Offer, Rejected). Each card shows just the company, the role and its fit score.
- **One-tap move:** the → on a card moves it to the next stage. Undo is offered after every move.
- **Tap a card to open it:** see and edit the notes and link, change the status or fit, or delete it.
- **Fit score (1–10):** higher-fit jobs sort to the top of each column.
- **Try it instantly:** on an empty board, "Try with sample jobs" loads a demo pipeline (made-up companies). Clear it under **More**.
- Search by company or role (press `/` to jump to it).
- **Export and import** your jobs as a JSON file (under **More**), to back them up or move them to another browser.
- Automatic light and dark mode. Works with the keyboard and screen readers.

## Run it
Open `index.html` in a browser. There is nothing to install.

## Notes
Jobs are saved in the browser's localStorage, so they stay on the device and browser you used.
The design follows the Linear style from the [StyleSeed](https://github.com/bitjaru/styleseed) skill.
