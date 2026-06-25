# 🌸 Our Love Story — Romantic Website

A single-page, premium romantic website built with pure HTML, CSS, and JavaScript (no frameworks). Falling cherry blossoms, a love-story timeline, photo gallery with lightbox, a live "together for" counter, love notes, flip-card reasons, a memory carousel, typewriter quotes, a surprise button, and a floating music player.

## 📁 Files in this folder

```
index.html       → the page structure (all sections)
style.css         → all styling, animations, colors, responsiveness
script.js         → all interactivity (counter, gallery, carousel, etc.)
README.md         → this file
```

Everything is self-contained — no build tools, no npm install, no frameworks. Just these 3 files (plus this readme) is the whole site.

---

## 🚀 How to publish it on GitHub Pages (free hosting)

1. **Create a new repository** on GitHub (e.g. `our-love-story`). Keep it **Public** (GitHub Pages on a free account needs a public repo).
2. **Upload these files** into the root of that repository:
   - `index.html`
   - `style.css`
   - `script.js`
   - (and any photos / mp3 you add — see below)

   Easiest way: on the repo page, click **"Add file" → "Upload files"**, drag in this whole folder's contents, then **Commit changes**.
3. Go to **Settings → Pages** (left sidebar).
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` (or `master`) and folder `/ (root)`. Click **Save**.
6. Wait 1–2 minutes, then refresh that Settings → Pages screen. GitHub will show you a live URL like:
   ```
   https://yourusername.github.io/our-love-story/
   ```
7. Open that link — your site is live! Share it with her. 💌

That's it — no other setup needed.

---

## 💝 How to personalize it (do this before sharing!)

### 1. Change the "together since" date
Open `script.js`, near the very top:
```js
const START_DATE = new Date(2023, 0, 14, 18, 30); // <-- change me!
```
Format is `new Date(YEAR, MONTH_INDEX, DAY, HOUR, MINUTE)`.
⚠️ Month is **zero-indexed**: January = `0`, December = `11`.
Example — March 5, 2024 at 7:00 PM → `new Date(2024, 2, 5, 19, 0)`.

### 2. Add your real photos
Right now the **Timeline** and **Gallery** sections use placeholder boxes so the site works immediately. To use real photos:

- Put your image files in this same folder (e.g. create a `photos/` subfolder and drop images in: `photos/1.jpg`, `photos/2.jpg`, etc.)
- In `index.html`, find a placeholder like:
  ```html
  <div class="t-image-placeholder">
    <span>📷 photo of the day we met</span>
  </div>
  ```
  Replace it with:
  ```html
  <img src="photos/1.jpg" alt="The day we met" style="width:100%; border-radius:18px;">
  ```
- For the **Gallery grid**, the 20 tiles are generated automatically in `script.js`. Easiest approach: replace the `galleryCaptions` array's entries with captions, and inside the loop that builds `.ph-inner`, swap the placeholder `<span>` markup for an `<img src="photos/${i+1}.jpg">` tag. (Ask me and I can wire this up directly if you tell me your photo filenames.)

### 3. Add your own background song
- Find a song you both love, export/save it as an `.mp3` file.
- Rename it to `our-song.mp3` and place it in this same folder (next to `index.html`).
- The floating music player at the bottom-left will play it automatically when she presses ▶.
- (Only use music you have the rights to use/share.)

### 4. Edit the words
Everything is plain text inside `index.html` — headline, subheadline, timeline captions, love notes, reasons, footer message — search for the text you want to change and type your own. The romantic quotes and memory-carousel captions live in the `QUOTES` and `MEMORIES` arrays at the top of `script.js`.

### 5. Colors / fonts
All colors are defined once at the top of `style.css` under `:root { ... }` — change `--rose-pink`, `--gold`, etc. and the whole site updates everywhere.

---

## 🛠 Notes

- Fully responsive — works on phones, tablets, and desktops.
- Includes a dark "evening mode" toggle (top-right moon/sun icon).
- Respects users' reduced-motion accessibility settings.
- No external JS libraries — everything is hand-written vanilla JS for full control and zero dependencies.

Made with ❤️ — good luck, and congratulations on your love story.
