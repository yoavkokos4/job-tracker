# Job Tracker

A simple board for tracking job applications, in a single `index.html` with no libraries and no account.
Your data stays in your browser.

**Live:** https://yoavkokos4.github.io/job-tracker/

| Light | Dark |
|---|---|
| ![Job Tracker, light mode](docs/screenshot-light.png) | ![Job Tracker, dark mode](docs/screenshot-dark.png) |

## Features
- **Needs attention:** a list at the top of follow-ups that are due or overdue, and applications that have sat in "Applied" for 10+ days with no update. Mark one done, snooze it 3 days, or set a reminder for 7 days.
- **Follow-up dates:** set an optional "follow up on" date for any job. Cards show how long ago you applied and when the follow-up is due.
- **Five columns:** Wishlist, Applied, Interview, Offer, Rejected. Move a card with the arrow buttons. Jobs with the nearest follow-up come first in each column.
- **Fit score:** rate each job 1–10. It shows on the card, and higher-fit jobs sort first after anything with a follow-up date.
- Add, edit and delete jobs, with a link and notes. Moves, deletes and imports can all be undone.
- Search by company or role (press `/` to jump to it).
- **Export and import** your jobs as a JSON file, so you can back them up or move them to another browser.
- Automatic light and dark mode. Works with the keyboard and screen readers.

## Run it
Open `index.html` in a browser. There is nothing to install.

## Notes
Jobs are saved in the browser's localStorage, so they stay on the device and browser you used.
The design follows the Linear style from the [StyleSeed](https://github.com/bitjaru/styleseed) skill.
