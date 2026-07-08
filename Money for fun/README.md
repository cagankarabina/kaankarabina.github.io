# Kaan Karabina — Portfolio Website

A clean, single-page portfolio/introduction site for **Kaan Karabina**, Senior Structural Engineer
(Melbourne, Australia), built from research on his public LinkedIn profile.

## Tech stack

- Plain **HTML5**
- **Tailwind CSS** via the official CDN build (`cdn.tailwindcss.com`) — no Node/npm or build
  step required. Just open `index.html` in a browser or deploy the folder as-is.
- Vanilla **JavaScript** (no framework, no dependencies) for the mobile menu, dark/light mode
  toggle, scroll-based navbar, scrollspy, and scroll-reveal animations.
- A hand-drawn inline SVG illustration (bridge + drone) instead of a profile photo.

## File structure

```
Money for fun/
├── index.html              # All page content/sections
├── assets/
│   ├── css/style.css        # Custom CSS that complements Tailwind
│   ├── js/script.js         # Menu, theme toggle, scrollspy, reveal animations
│   └── img/                 # Empty — reserved for a future profile photo, see below
└── README.md
```

## Content sections

`Hero` → `About` → `Experience` (career timeline) → `Expertise` → `Speaking & Recognition` →
`Contact` → `Footer`. All copy is based on information published on Kaan's LinkedIn profile
(`https://www.linkedin.com/in/kaan-karabina-3a4484176/`), including his roles at Rockfield
Technologies, Sterling Infrastructure and the Department of Transport (Victoria), and his 2024
speaking appearance at the Australian Small Bridges Conference.

Details that could **not** be verified (e.g. university, formal certifications) were deliberately
left out rather than guessed.

## About the photo

LinkedIn blocks automated/unauthenticated access to profile images, so the real photo could not be
fetched programmatically. The hero section currently uses a custom bridge + drone illustration
instead. If you'd like to add the real photo later:

1. Save the photo from LinkedIn (right-click → *Save image as…*).
2. Add it to `assets/img/` (e.g. `assets/img/profile.jpg`).
3. Ask to have it wired into the hero/about section, or replace the illustration `<svg>` block in
   `index.html` with an `<img>` tag pointing at that file.

## Using the `folio-tailwind` template you mentioned

That folder lives outside this project (`Desktop/folio-tailwind-1.0.0`) and, for safety, tools used
to build this site cannot read files outside the project directory. If you'd still like this site
restyled to match that exact template:

1. Copy/move the `folio-tailwind-1.0.0` folder into this project folder (`Money for fun`), **or**
2. Add it as a second root folder in Zed (File → Add Folder to Project).

Once it's inside the project, the content built here can be transplanted into that template's
markup/styling.

## Customizing content

Everything lives in `index.html` as readable sections with HTML comments (`<!-- ============
SECTION ============ -->`). Colors and fonts can be tweaked in the `tailwind.config` block near the
top of `<head>`, and animation/reveal behavior lives in `assets/css/style.css` and
`assets/js/script.js`.

## Deploying

No build step needed. Options:

- Drag the `Money for fun` folder into [Netlify Drop](https://app.netlify.com/drop).
- Push it to a GitHub repo and enable **GitHub Pages**.
- Any static host (Vercel, Cloudflare Pages, S3, etc.) will work as-is.
