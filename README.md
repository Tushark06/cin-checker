# CIN Checker

A single public page that takes a Corporate Identity Number (CIN) — the
21-character ID given to every company registered in India — and explains
what each of its six parts means, and whether the number looks genuine.

Built for the FileSure AI Builder Internship project.

## What it does

- Decodes a CIN into listing status, industry code, state, year of
  incorporation, ownership type and registration number, in plain words.
- Checks the number: exactly 21 characters, each part in the right form,
  a real state code, a plausible year (not in the future), a known
  ownership code. When something is wrong it says what, where, and how
  to fix it.
- One-click examples: Reliance Industries, FileSure, and a finance company.
- Copy the result as text, or copy a share link (`?cin=...`) that opens
  the page with that CIN already checked.
- Forgiving input: lowercase, spaces and hyphens are cleaned up, and a
  CIN pasted inside a paragraph is found automatically.
- Shows how old the company is, and includes reference tables for state
  codes, common industry codes and ownership types.

## How it is built

Plain HTML, CSS and JavaScript in one file (`index.html`). No framework,
no build step, no backend, no sign-in. I chose this over React because
the page has one job, and a single file is faster to finish, easier to
host anywhere, and easier to explain.

The check itself is written from scratch in this repo: the CIN is split
into its six fixed parts and each part is validated against small
hand-written tables of state, industry and ownership codes. It does not
use MCA data or any existing CIN-checker site, and it does not claim to
check the official register — a CIN that passes here is well-formed,
not guaranteed to belong to a real, active company.

## Run it

Open `index.html` in a browser, or serve the folder with any static host
(Vercel, Netlify, GitHub Pages, Cloudflare Pages).

## Try these

Valid:
- `L17110MH1973PLC019786` — Reliance Industries, listed, Maharashtra, 1973
- `U62013MH2023PTC411571` — FileSure, unlisted, software/IT, 2023
- `U65999MH2015PTC269592` — unlisted finance company, Maharashtra, 2015

Invalid, and the page should say why:
- `L17110MH1973PLC01978` — too short
- `L17110XX1973PLC019786` — XX is not a state
- `U62013MH2099PTC411571` — year in the future
- `X62013MH2023PTC411571` — first letter must be L or U
- `UABCDEMH2023PTC411571` — industry code must be digits
