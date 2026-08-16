# 🎂 Vanshika Turns 12 — a birthday surprise website

A single-file surprise website for Vanshika's 12th birthday (19 August 2026). What's inside:

- A **countdown** that flips to "IT'S TODAY! 🎉" on the day
- A cake with **12 candles to blow out** — confetti and a little Happy Birthday tune when the wish is made
- **"Twelve Years of Vanshika"** — a photo timeline from age 1 to age 12
- **"12 Things We Love About You"**
- **A letter** from Papa & Mumma
- **Poster mode** — turns the 12 photos into a printable keepsake poster

## See it

Open `index.html` in any browser. It works straight from the file — no internet, no server, nothing to install.

## Add her photos (the important part!)

1. Open [Google Photos](https://photos.google.com) and search a year (e.g. *"2015"*), or open her album.
2. Pick **one favourite photo per year** of her life.
3. Download each one and rename them `year-01.jpg` … `year-12.jpg` (the age→year map is in [`photos/README.md`](photos/README.md)).
4. Drop them into the `photos/` folder. That's it — the site finds them automatically.

**Shortcut:** upload the photos (any names) to the Google Drive folder
**"Vanshika Birthday 2026 - Photo Timeline"** and ask Claude to pull them in,
sort them by year, rename and commit them for you.

## Make it yours

Open `index.html` and edit the **`CONFIG` block** at the top of the `<script>` section — it's clearly marked "EDIT ME". You can change:

- the caption under each year's photo
- the "12 things we love about you"
- the letter and the signature
- the rotating greetings (English / हिन्दी / Español)

## Show it to her

- **On a laptop:** open `index.html` full screen. Easiest, and completely private.
- **On a phone/tablet:** copy the whole folder (including `photos/`) onto the device and open `index.html`.
- **As a link (GitHub Pages):** repo *Settings → Pages → Deploy from a branch*.
  ⚠️ **This repository is public** — anything committed here (including photos) and any
  Pages site is visible to anyone on the internet. If you'd rather keep her photos private,
  make the repo private first (*Settings → General → Danger Zone → Change visibility*)
  or keep the photos only on your own devices.
- **On paper:** click *"Poster mode"* on the site and print — instant keepsake poster.
