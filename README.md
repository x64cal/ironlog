# 🏋️ Ironlog

A private, open-source training and nutrition log. 💪 Protein, bodyweight, lifts, and habits in one place, saved on your own device. No account, no tracking, no server. Built for the phone, works anywhere a browser does.

### ▶️ **[Open the live app](https://x64cal.github.io/ironlog/)**

---

## ✨ What it does

- 📊 **Today** — a protein scoreboard against your goal, daily habit toggles (creatine, gym, stretch, sleep, caffeine), and a 4-week grid so you can see your streaks at a glance.
- 🍗 **Food** — log meals fast. Tap a saved food to re-add it, build a meal from ingredients, or scan a barcode (it remembers the macros you type for next time).
- ⚖️ **Weight** — weigh-ins with a 7-day average that smooths out water swings, a trend chart, your rate per week, and distance to goal.
- 🏋️ **Lifts** — log your top sets, get an estimated 1RM (Epley), track PRs automatically 🏆, see progress charts, and use the built-in plate loader and working-weight percentages.
- 💉 **Shots** (optional) — if you turn it on, track an injection schedule, dose, volume, and site rotation.

## 🎛️ Make it yours

Everything is set in **Settings and backup** on the Today tab:

- ✏️ Rename the app to whatever you want.
- 🌍 Switch between **lb and kg** for everything.
- 🎯 Set your calorie, protein, and goal-weight targets.
- ➕ Add or remove your own **lifts**.
- 🌙 Set when your day rolls over, so night-shift workers can count a 3 AM meal toward the right day.
- 🔁 Turn the **shots** tab on or off.

## 🔒 Your data

It lives in your browser on your device and nowhere else. Nothing leaves the page. That means it is private by default, and it also means you should **back it up** before you switch phones or clear your browser. Use the 💾 **Backup (JSON)** button to save a file, and **Restore** to load it on another device. There is also a 📄 **CSV export** if you want your numbers in a spreadsheet.

## 🚀 Run it yourself

It is a single `index.html` file with no build step and no dependencies to install. Three ways to use it:

1. ✅ **Just use the hosted one:** [x64cal.github.io/ironlog](https://x64cal.github.io/ironlog/)
2. 💻 **Open it locally:** download `index.html` and open it in any browser.
3. 🍴 **Host your own copy:** fork this repo, then turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). Your copy goes live at `your-username.github.io/ironlog`.

The only thing it ever loads from the network is the web font and, if you scan a barcode, a small barcode-reading library. Turn those off and it still works offline. 📴

## 🛠️ Tech

Plain HTML, CSS, and JavaScript in one file. Data is stored with `localStorage`. Charts are hand-drawn SVG. Barcode scanning uses the browser's `BarcodeDetector` where available and falls back to [ZXing](https://github.com/zxing-js/library). No framework, no bundler, no analytics.

## ⚠️ Notes

The shots feature and any health or training numbers are a personal log, not medical advice. Follow your own doctor's or coach's guidance.

## 📄 License

MIT. See [LICENSE](LICENSE). Built by Calvin Spear. ⚕️💻
