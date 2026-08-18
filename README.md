# xacheng1996.github.io — personal academic website

A single-file, dependency-free static site (no Jekyll build step). Academic style,
light/dark theme, responsive.

## Files

```
index.html          ← the entire site (HTML + CSS + a little JS, all inline)
.nojekyll           ← tells GitHub Pages to serve files as-is (skip Jekyll)
images/bio.jpg      ← your profile photo (carried over from the old site)
images/teasers/     ← ADD THESE: one teaser figure per paper (see below)
files/cv.pdf        ← ADD THIS: your CV. The "CV" button in the top bar links here.
```

## Scope of the publications list

The Publications section shows **only your first-author papers** (8 of them). Co-authored
work is intentionally omitted and pointed to via a "full list on Google Scholar" note at
the bottom of the section. To surface a co-authored paper too, copy a `<div class="pub">`
block from `index.html` into the right year.

## Teaser figures

Every listed paper has a teaser-figure box. Until you add an image it shows a clean
"TEASER" placeholder (never a broken image); drop a PNG into `images/teasers/` with the
matching filename and it appears automatically. Expected filenames (also in
`images/teasers/README.txt`):

| Paper | File |
|---|---|
| Fair Deepfake Detectors Can Generalize (NeurIPS 2025) | `fair-deepfake-generalize.png` |
| Social Debiasing for Fair Multi-modal LLMs (ICCV 2025) | `social-debiasing-mllm.png` |
| Towards Generalizable Deepfake Detection / PRR (ACM ToMM) | `primary-region-regularization.png` |
| Diffusion Facial Forgery Detection (ACM MM 2024) | `diffusion-forgery-detection.png` |
| Sample Less, Learn More (ACM MM 2023) | `sample-less-learn-more.png` |
| Voice-Face Homogeneity Tells Deepfake (ACM ToMM 2023) | `voice-face-homogeneity.png` |
| Multi-Relation Extraction / GAME (IEEE TBD 2022) | `multi-relation-extraction.png` |
| Audio-driven Talking Video Frame Restoration (IEEE TMM 2021) | `audio-driven-restoration.png` |

Roughly 4:3 (e.g. 800×600) looks best; the box scales any image to fit without cropping.
The image is also a clickable link to the paper.

## Deploy to GitHub Pages

Your site lives in the repo `xacheng1996/xacheng1996.github.io`. Replace its contents
with this folder:

```bash
# from inside a clone of xacheng1996.github.io
# (back up the old Jekyll files first if you want to keep them)
cp -R /Users/harry/Desktop/xacheng1996-website/. .
git add -A
git commit -m "Redesign: clean single-file academic site"
git push
```

GitHub Pages redeploys automatically in ~1 minute. Because `.nojekyll` is present,
Pages serves `index.html` directly — no build, nothing to break.

> **Add your CV:** drop your CV PDF at `files/cv.pdf`. Until you do, the CV button
> 404s. If you'd rather not have a CV button, delete the `<a class="cv" ...>CV</a>`
> line in `index.html`.

## How to maintain it

Everything is plain HTML in `index.html`, grouped into clearly-labeled sections.

- **Add a news item** — copy one `<li>` inside `<ul class="news">` and edit the date/text.
  Add a `<span class="award">…</span>` for a highlight.
- **Add a publication** — copy one `<div class="pub">…</div>` block inside the right
  `year-block`. Each block has a `<a class="pub-teaser">` (figure + placeholder) and a
  `<div class="pub-body">` (title/authors/meta/links); point the teaser `<img src>` at a
  new file in `images/teasers/`. Wrap your own name in `<span class="me">Harry Cheng</span>`
  for the bold-underline. Add `class="pub selected"` to feature a paper in a highlighted
  card. Venue tag = `<span class="venue">`; ranking = `<span class="ccf a">` (gold, CCF-A)
  or `<span class="ccf">` (CCF-B/C).
- **Colors / fonts** — edit the CSS variables in `:root` (and `:root[data-theme="dark"]`)
  at the top of the `<style>` block. The accent is `--accent`.

## Preview locally

```bash
cd /Users/harry/Desktop/xacheng1996-website
python3 -m http.server 8000
# open http://localhost:8000
```
