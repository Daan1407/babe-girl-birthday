# For My Babe Girl — Dharinhy

A romantic, mobile-friendly birthday website built with plain HTML, CSS and JavaScript. It is ready to publish with GitHub Pages.

## Preview locally
1. Extract this ZIP.
2. Open `index.html` in Chrome, Edge, Safari or Firefox.
3. Tap the envelope to enter. Tap the music button to start the original ambient melody.

## Add your photos permanently
The website includes an in-page photo preview control, but previews selected from your device are temporary. To publish photos so Dharinhy can see them:
1. Create a folder named `images` beside `index.html`.
2. Copy your photos into it, for example `memory-1.jpg`, `memory-2.jpg`, `memory-3.jpg`.
3. In `index.html`, find the `<div class="memories" id="memoryGrid">` section.
4. Replace the three placeholder `<div class="memory">...</div>` cards with this pattern (change filenames and captions):

```html
<div class="memory">
  <img src="images/memory-1.jpg" alt="Our favourite moment">
  <div class="memory-caption">A moment to keep</div>
</div>
```

Repeat for each photo. Use JPG, PNG or WebP files and keep filenames simple.

## Personalise your story and letter
Open `index.html` in VS Code and search for:
- The four relationship timeline entries (15 October 2024, 15 January 2025, 25 April 2025, and 15 July 2025)
- `My dearest Dharinhy`
- `Yours, Dhanesh`
- `surpriseMessage`

Replace the sample text with your real memories and words. The page already includes a complete starter letter and surprise note; make them sound like you.

## Publish free with GitHub Pages
1. Sign in or create an account at https://github.com/.
2. Click **New repository**.
3. Name it `babe-girl-birthday`.
4. Set it to **Public** (GitHub Pages is available for public repositories on GitHub Free).
5. Click **Create repository**.
6. On the repository page, choose **Add file → Upload files**.
7. Upload `index.html`, `README.md`, and your `images` folder if you have added photos. You can upload the extracted contents, not the ZIP itself.
8. Click **Commit changes**.
9. Open **Settings → Pages**.
10. Under **Build and deployment**, choose **Deploy from a branch**.
11. Select branch **main** and folder **/(root)**, then click **Save**.
12. Wait a few minutes. GitHub will show the published URL in the Pages section. It will look like:
   `https://YOUR-USERNAME.github.io/babe-girl-birthday/`

## Important
- The music is an original ambient melody generated in the browser. It starts only after she taps the music button because browsers block autoplay.
- Google Fonts are loaded from the internet; the page still works with fallback fonts if they are unavailable.
- Do not upload private or sensitive photos unless you are comfortable with them being publicly accessible. A public GitHub Pages site can be viewed by anyone with the link (and may be indexed).
- The birthday date shown is 7 December 2004. Change the footer if you prefer a different display.
