# AGENTS.md

## Project Goal

Build a simple Resume + Portfolio website that is easy to host on GitHub Pages.

Primary goal: clear, fast, readable, and easy to update.

## Default Stack

Use plain static files unless the user asks for a framework:

- `index.html`
- `styles.css`
- `script.js` only when interaction is needed
- `assets/` for images, PDF resume, icons, and screenshots

Do not add React, Next.js, Tailwind, build tools, package managers, or extra dependencies unless there is a real need.

## Design Direction

- Professional, clean, modern resume site.
- First screen should show name, role, short summary, contact links, and resume download.
- Sections: About, Skills, Experience, Projects, Education, Contact.
- Mobile-first and responsive.
- Keep text easy to scan.
- Use accessible contrast, semantic HTML, alt text, and keyboard-friendly links/buttons.

## Content Rules

- Keep copy concise.
- Prefer real achievements and measurable results.
- Projects should include: title, short description, tech used, link/demo if available.
- Do not invent work history, companies, certificates, or metrics.
- If information is missing, leave clear placeholders like `TODO: add project link`.

## GitHub Pages Target

The site should work by opening `index.html` directly and by publishing the repository with GitHub Pages.

Recommended deployment:

1. Push to GitHub.
2. Go to repository Settings.
3. Open Pages.
4. Select branch `main` or `master`.
5. Select root folder `/`.

## Coding Rules

- Smallest working change wins.
- Reuse existing files and styles before adding new ones.
- Avoid unnecessary abstractions.
- No generated boilerplate that is not used.
- Keep filenames simple and lowercase where possible.
- Test by opening the page locally after changes.

