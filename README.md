# Job Tracker

A simple board for tracking job applications, in a single `index.html` with no libraries and no account.
Your data stays in your browser.

**Live:** https://yoavkokos4.github.io/job-tracker/

| Light | Dark |
|---|---|
| ![Job Tracker, light mode](docs/screenshot-light.png) | ![Job Tracker, dark mode](docs/screenshot-dark.png) |

## Features
- Five columns: Wishlist, Applied, Interview, Offer, Rejected. Move a card with the arrow buttons.
- Summary cards for total jobs, applied, interviews and offers.
- Add, edit and delete jobs, with a link and notes. Delete and Clear all can be undone.
- Search by company or role (press `/` to jump to it).
- Export your jobs as a JSON file.
- Automatic light and dark mode. Works with the keyboard and screen readers.

## Run it
Open `index.html` in a browser. There is nothing to install.

## Notes
Jobs are saved in the browser's localStorage, so they stay on the device and browser you used.
The design follows the Linear style from the [StyleSeed](https://github.com/bitjaru/styleseed) skill.
