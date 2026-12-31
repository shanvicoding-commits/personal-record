# 🦋 My Little World

> A scrapbook-style vision board, daily tracker and journal for a full year.

One HTML file. No account, no server, no build step.

## ✨ Features

| Section | What you can do |
|---|---|
| **Vision board** | Add goals with photos, a reason why, and a progress slider |
| **Daily trackers** | Log DSA practice, Instagram, reading and water |
| **Daily review** | Record mood, wins, lessons, gratitude and tomorrow's focus |
| **Priorities and habits** | Tick off your top 3 and your own habit list |
| **Year view** | See your streak, a calendar of the year and past reviews |
| **Backup** | Download your journal and restore it later |

## 🎯 Daily targets

| Tracker | Target |
|---|---|
| DSA practice | At least 1 hour |
| Instagram | No more than 1 hour |
| Reading | No more than 1 hour |
| Water | 8 glasses |

Time and water are entered by hand. To change a target, edit the `TRACK` list in `index.html`.

## 🚀 Getting started

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Then open `index.html` in your browser. In VS Code you can also use the **Live Server** extension.

## 📖 Daily routine

1. **Morning:** write your top 3 priorities.
2. **During the day:** tap the trackers as you go.
3. **Night:** fill in your review (about 5 minutes).

## 🌐 Publish with GitHub Pages

1. Open your repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. Your site appears at `https://<your-username>.github.io/<your-repo>/`.

On a free GitHub account, the repository must be public.

## 🔒 Your data

- Entries and photos are stored in your browser's `localStorage`. The site does not upload them.
- Data does **not** sync between browsers or devices. Use **Download backup** and **Restore backup** to move it.
- Clearing site data erases your journal, so back up regularly.
- Never commit your backup file. `.gitignore` already excludes `vision-backup*.json`.
- Browser storage is limited (often around 5 MB), so a large number of photos can fill it. If the page says "Not saved", download a backup and remove some photos.

## 🛠️ Built with

HTML, CSS and JavaScript, with inline SVG stickers and Google Fonts.
