<div align="center">

<img src="docs/banner.svg" alt="CanvasKeep: Preserve the canvas. Keep the memory." width="100%">

# CanvasKeep

**Preserve the canvas. Keep the memory.**

*A private, offline-first home for your child's artwork — every crayon, every grade, every year.*

![PWA](https://img.shields.io/badge/PWA-installable-9B5DE5?style=flat-square)
![No tracking](https://img.shields.io/badge/tracking-none-4ECDC4?style=flat-square)
![Works offline](https://img.shields.io/badge/works-offline-FFD166?style=flat-square)
![Free forever](https://img.shields.io/badge/free-forever-FF6B6B?style=flat-square)

</div>

---

## The fridge can only hold so much.

Every parent knows the feeling. A stack of papers on the counter. A drawer of dried-out finger paintings. A photo on your phone that you'll *definitely* go back and label later. (You won't.)

Years from now, your kid will ask: *"Mom, do you still have that dragon I drew in kindergarten?"*

CanvasKeep is the answer.

---

## A museum for your kid's art. Right on your phone.

Snap a photo. Pick the child. Done.

CanvasKeep does the rest — calculating their age and grade from the date, organizing by child, and presenting each piece in a dark, gallery-quality **Studio** mode that makes a crayon dinosaur look like it belongs at the MoMA.

Because it does.

<div align="center">

<img src="app/icon-192.png" alt="" width="80" height="80" style="border-radius:18px;margin:20px">

</div>

---

<div align="center">

<img src="docs/how-it-works.svg" alt="Snap a photo, pick the child, watch it shine" width="100%">

</div>

## What it does

🎨 **Capture in seconds.** Take one photo or a whole stack, or split one photo into many. Your gallery starts empty — one tap on **Add First Artwork** and you're off.

👧 **Organized around your kids.** Add each child once with their birthday and current grade. CanvasKeep figures out their age and grade for every piece automatically.

🏛️ **Studio mode.** A dark, ambient gallery view where each piece sits in a glowing purple frame with a museum plaque underneath. Swipe through the years. It is, frankly, beautiful.

📅 **Timeline that grows with them.** From "scribbled at 2" to "watercolor at 14" — every piece in context.

💾 **Yours. Forever.** Everything stays on your device. No cloud upload, no account, no algorithm deciding what's worth keeping. Save a backup file whenever you want and restore it on any phone.

🌐 **Works offline.** Drop it on your home screen and use it on a plane, at the cabin, anywhere. Install once, runs forever.

🌗 **Dark luxury or warm cream.** Two themes, both polished. Switch instantly.

---

## Why I built this

I'm a dad. My son's preschool sent home thirty pieces of art last semester. Thirty. I kept the best three and felt like a monster about the rest.

There had to be a better way than "decide right now, in this moment, which of your child's creations is worth saving forever." So I built one. Take the photo. Toss the paper (or don't — but you *can*). The memory is preserved either way.

CanvasKeep is one of a small family of free tools I build at **LAZLAB Creations**, alongside jVox, a free communication app for non-verbal kids that started with my own son. This one started with the recycling bin.

---

## The studio

This is where CanvasKeep stops being a utility and starts being magical.

Tap **Studio** and the chrome falls away. The lights go down. Each piece of art appears in a softly glowing purple frame against deep midnight. Below it, a museum-style plaque with the child's name, their age and grade at the time, and any notes you saved.

Swipe left, swipe right. Years of work, presented like it deserves to be.

Show it to your kid on their 18th birthday. I dare you not to cry.

---

## Privacy, plainly

- **Nothing leaves your device.** Photos, names, birthdays, notes — all stored locally in your browser.
- **No account. No login. No email collection.**
- **No analytics, no ads, no tracking pixels.** Open the network tab and check. (Web fonts from Google Fonts on first load are the only outbound request, and they're cached forever after.)
- **Back up anytime.** Your data is yours. One tap saves a backup file with every child and photo; "Restore From Backup" brings it all back on any phone.

---

## Install it

Open CanvasKeep in any modern mobile browser. Tap your browser's **share** menu, then **Add to Home Screen**. That's it. From there it launches like any other app — full screen, no browser UI, works offline.

On desktop, Chrome and Edge will show an install icon in the address bar. Same idea.

---

## Also included

- 📤 **Share or print** any piece as a picture card
- 🎬 **Slideshow mode** for birthdays and family gatherings, with Cast to TV where the browser supports it
- 🖼️ **Year-end memory book** as a PDF
- ✂️ **Background removal** so a photo of a piece on the kitchen floor looks frame-ready

---

## Live links

- Landing page: https://johnlaz.github.io/canvaskeep/
- App: https://johnlaz.github.io/canvaskeep/app/

## Repo layout

```
/index.html        landing page
/README.md         this file
/docs/             README visuals (banner.svg, how-it-works.svg)
/app/index.html    the app (single file)
/app/manifest.json install info and store screenshots
/app/sw.js         offline support (cache name matches the version in Settings)
/app/icon-192.png  app icon (192, maskable-safe)
/app/icon-512.png  app icon (512, maskable-safe)
/app/shot-*.png    store screenshots
/app/samples/      optional sample artwork (loaded only if you tap "Load Sample Artwork")
```

## AI and models

None. CanvasKeep has no AI features, no API keys and no model list.

## Deploy and update

Push to `main`; GitHub Pages serves it. When you change the app, bump `APP_VERSION` in `app/index.html` and `CACHE_NAME` in `app/sw.js` together so installed copies pick up the update.

## Changelog

- **1.4.0** Grade drop-down that advances each August, reconnects unlinked artwork, Google Drive restore, simpler Add Art, gallery and Settings cleanup, search and date fixes.
- **1.3.1** Flattened the repo (icons, manifest, stray files), accessibility labels, README cleanup.
- **1.3.0** Optional sample artwork, plain-language Backup / Restore, store screenshots, landing page and docs refresh.
- **1.2.0** Empty first-run gallery with "Add First Artwork", normal back-button behavior, service worker update fix, icon corners filled.

---

## Built with

CanvasKeep is a single-file HTML progressive web app. No React build, no npm install, no server. View source and read the whole thing — it's all right there.

Design system: **Lazzaro Standard** — dark luxury with grape `#9B5DE5`, coral `#FF6B6B`, sky `#4ECDC4`, sun `#FFD166`, on warm cream `#FFF9F0`. Fonts: **Fredoka One** for display, **Nunito** for everything else.

---

<div align="center">

### Save your children's art.
### Not the clutter.

**CanvasKeep** — a project of LAZLAB Creations

*Made for parents. By a parent. With love.*

</div>
