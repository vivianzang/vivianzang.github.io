# Project guide

## Purpose and audience

Develop Chijing Zang's personal academic website and engineering portfolio for
both academic researchers and industrial engineering / experimental R&D audiences.
Use the HTML5 UP Editorial template as the starting point. Give hands-on
engineering, experimental platform development, and physical hardware a prominent
place alongside scientific questions, methods, and verified research outcomes.

## User-provided background

The following facts were supplied by Chijing on December 13, 2026. Confirm
time-sensitive details before changing or extending the public biography.

- Name: Chijing Zang.
- Ph.D. candidate in Chemical Engineering at the University of Minnesota.
- Research: experimental fluid mechanics, hydrodynamic interactions, and
  collective dynamics of rotating structures.
- Work includes custom experimental platform development; mechanical design and
  SolidWorks CAD; 3D printing and rapid prototyping; instrumentation and sensor
  calibration; motor control and feedback control systems; particle image
  velocimetry (PIV); physics-based modeling and numerical simulations; and MATLAB
  and Python programming.

These are areas of work, not evidence for specific performance metrics,
proficiency ratings, completed projects, or research results.

## Development approach and boundaries

- Develop incrementally, one agreed page, component, or content change at a time.
  Do not redesign or populate the whole website at once.
- Inspect relevant files and Git status before editing. Preserve existing user
  work, including untracked files; do not reset, delete, or overwrite it casually.
- Keep changes small and reviewable. Explain what changed and how it was checked.
- Prefer the existing static HTML/CSS/JavaScript structure. Introduce frameworks,
  dependencies, a build pipeline, or a CMS only when a concrete need justifies it
  and it fits the requested scope.
- Do not push to GitHub, publish, deploy, or change hosting settings without
  explicit user approval. Local preview does not authorize publication.
- The initial task authorizes inspection, local preview, and this guide only.
  The page structure below is a proposal, not authorization to implement it.

## Content integrity

- Do not invent research results, personal information, publications, dates,
  collaborators, affiliations, contact details, project images, or project claims.
- Add verified content gradually, using user-supplied material or sources that
  the user has confirmed describe their work. Do not import facts from an
  unrelated chat or researcher's website into the public site.
- Treat the template's text, contact information, social links, and stock images
  as demo material; never present them as Chijing's work or identity.
- Use authentic apparatus photos, CAD images, diagrams, and measurements when
  supplied. Label schematics, simulations, and illustrative material accurately;
  do not fabricate photographs or results to fill empty sections.
- Describe individual contributions, team contributions, experimental evidence,
  model predictions, limitations, and work in progress distinctly.
- Retain template license notices and HTML5 UP design attribution. Preserve
  appropriate credits for any third-party assets used.

## Design principles

- Reference: https://mariatatuleacodrean.github.io/ . Use its clean academic
  presentation as inspiration, without copying its biography, research, or images.
- Favor readable typography, generous whitespace, restrained color, clear
  headings, concise navigation, and a consistent page layout.
- Make scientific motivation understandable to academic visitors and practical
  design work understandable to engineering and industrial R&D visitors.
- Show engineering capabilities through verified case studies rather than skill
  ratings or unsupported promotional language.
- A future case study can explain the problem, constraints, personal role,
  design decisions, fabrication, instrumentation/control, calibration, testing,
  and supported outcomes. Include only stages for which material is available.
- Use responsive layouts, semantic headings, meaningful links, keyboard-accessible
  controls, sufficient contrast, and descriptive alternative text for images.
- Keep pages fast and maintainable; optimize supplied media and avoid decorative
  animation that distracts from technical content.

## Current template structure

- `index.html`: demo homepage with introductory banner, feature blocks, and cards.
- `generic.html`: example long-form page suitable as a future detail-page starting
  point.
- `elements.html`: component/style reference, including typography, lists, tables,
  buttons, forms, and image layouts; not intended as portfolio content.
- `assets/css/main.css`: browser-loaded compiled template styling.
- `assets/css/fontawesome-all.min.css` and `assets/webfonts/`: icon styling/fonts.
- `assets/sass/`: modular Sass sources for base styles, components, and layouts.
  The browser does not compile Sass; a future Sass change must be reflected in
  the served CSS through an explicit, documented compilation workflow.
- `assets/js/main.js`: template behavior, including sidebar and submenu handling.
- `assets/js/jquery.min.js`, `browser.min.js`, `breakpoints.min.js`, and `util.js`:
  supporting libraries and utilities. Preserve script loading order.
- `images/`: template demo images, not verified project imagery.
- `README.txt` and `LICENSE.txt`: upstream template notes, credits, and license.

Navigation and sidebar markup are repeated in the HTML pages. When an authorized
change affects shared navigation, keep the relevant pages consistent. Template
search and forms are demonstrations; no search or submission backend is included.

## Local preview and verification

Run from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ . Stop the server with Ctrl+C in its terminal. Use
another port if 8000 is occupied. No build or package installation is required to
preview the existing template. Google Fonts is an external stylesheet dependency;
offline previews may use fallback fonts.

For relevant website changes, check the affected pages in a browser, inspect
desktop and narrow layouts, exercise navigation/sidebar behavior, and check local
asset paths. Keep verification proportional to the change. Report any checks
that could not be completed; do not claim publication from a local preview.

## Preliminary information architecture (not implemented)

- **Home:** concise introduction, research focus, and a few verified highlights
  leading to research and engineering work.
- **Research:** scientific questions, experimental approaches, and supported
  findings, with links to related engineering case studies and publications.
- **Engineering Portfolio:** selected case studies of experimental platforms,
  mechanical design, instrumentation, calibration, and control as content becomes
  available. These are possible categories, not claims of completed projects.
- **Publications & Presentations:** verified citations, links, and materials.
- **About / CV:** approved biography and a user-supplied CV.
- **Contact:** verified professional contact/profile links; initially a compact
  sidebar or footer section rather than necessarily a separate page.

Avoid empty public pages and duplicated narratives. Add sections as verified
material becomes available. The recommended next increment is the homepage
introduction and minimal navigation after the user selects that scope.
