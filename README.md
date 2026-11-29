# Dynamic Portfolio Website — GSAP Showcase

A fully self-contained, high-performance portfolio built from the *GSAP x Webflow* interactive showcase. Neo-brutalist editorial design, scroll-driven animations, kinetic tech ticker, flip project cards, journey roadmap, services grid and contact section — all in one `index.html`.

**Default identity:** Kartik Pareek (AI/ML Engineer & Creative Developer). Everything is editable — name, links, projects, timeline, services and contact email are plain HTML text.

---

## Run it

Open `index.html` directly in any modern browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`.

---

## Customizing for your own portfolio

All content lives in `index.html` — search for these markers:

| What | Where |
|---|---|
| Name, title, meta tags | `<title>` + `<meta>` block at the top |
| Logo badge | `.logo-banner-w` in the nav |
| Hero headline & subtext | `data-hero="title"` / `data-hero="par"` |
| Tech ticker | `.kinetic-group` rows inside `.kinetic-hero-stage` |
| About flower cards | `.flower-cards-layer` |
| Projects | `.flip-list-w` `<li>` items — image in `Project Images/`, link in `.flip-visit-btn` |
| Journey timeline | `.j-milestone` cards inside `#scrolltrigger` |
| Services | `.service-card` blocks inside `#services` |
| Social links | `.social-neo-card` anchors in `#contact` |
| Contact email | `mailto:` inside the form's `onsubmit` |
| Footer name/tagline | `#marquee` footer section |

### Auto-showing GitHub projects

The projects grid has a built-in script that fetches **all public repos** from a GitHub user and appends a card for any repo not already listed. To point it at your account, edit the `USER` variable in the script at the bottom of the `#flip` section:

```js
var USER = "your-github-username";
var PROFILE_REPO = "your-github-username"; // excluded from the grid
```

New repos you push will appear automatically — no code changes needed. Each card gets a generated banner (language-colored); drop a real screenshot at `Project Images/<repo-name>.png` and update the card's `img src` if you want custom art.

### Project images

Cards use `aspect-ratio: 389/193` (~2:1). PNG or SVG both work. Keep text inside the center-safe area.

---

## Files

```
├── index.html                  # The portfolio (default entrypoint)
├── resume.html                 # Resume stub page
├── original.html               # Pristine GSAP x Webflow showcase (reference)
├── Gsap X Webflow.html         # Original exported source
├── Gsap X Webflow_files/       # Fonts, plugins, video, textures (local, offline-ready)
├── assets/                     # Favicon, OG image, tech icons
├── Project Images/             # Project card artwork (SVG banners + screenshots)
└── scratch/                    # Dev scratch files (safe to delete)
```

## Credits

Built on the *GSAP x Webflow* showcase by Off Brand — GSAP, ScrollTrigger, SplitText, ScrollSmoother, Flip, InertiaPlugin and Lenis smooth scroll powers all animations.
