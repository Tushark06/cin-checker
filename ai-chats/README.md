# AI chats

This file is a summary of the working chat used to build this project.
It is not a verbatim transcript, and there is no public share link for
that chat, so none is claimed here.

## My role and how I used AI help

I led this project. I decided to start early instead of leaving it for
the deadline day, I decided what the page should and should not do,
and I checked the final page before it went live. I used AI as a
helper for parts of the build, mainly to speed up writing and checking
the code, but the decisions, scope and final approval were mine.

- First I understood the problem myself: a CIN is a 21-character
  company ID that hides six parts, and my page had to explain those
  parts and catch wrong numbers clearly.
- I asked whether the page alone would be enough to get selected. The
  honest answer was no: the page has to work, but how I steered the
  work and how I explain it in my video also count. So I kept the
  build simple enough to explain in my own words.
- I chose plain HTML, CSS and JavaScript in one file over React.
  Reason: the page has one job, so a single file is faster to finish,
  easier to host anywhere, and easier for me to walk through on video.
- Scope I decided for the page:
  - Decode a CIN into its six parts: listing status, industry code,
    state, year of incorporation, ownership type, registration number.
  - Validate it and give clear errors: what is wrong, where, and how
    to fix it (wrong length, bad first letter, non-digit industry or
    registration parts, fake state code, future year, unknown
    ownership code).
  - One-click examples, including Reliance and FileSure's own CIN.
  - Copy the result as text, or copy a share link that opens the page
    with that CIN already checked.
  - Forgiving input: lowercase, spaces and hyphens are cleaned up, and
    a CIN pasted inside a paragraph is found automatically.
  - Company age from the incorporation year, and reference tables for
    state, industry and ownership codes.
- I made sure the check logic could be tested on its own. It was
  tested against valid CINs (Reliance, FileSure, the brief example, a
  lowercase-with-spaces version, one hidden in a paragraph) and
  invalid ones (too short, fake state code, future year, wrong first
  letter, letters where digits belong, unknown ownership code, empty
  input). All 13 tests passed.
- I kept an honest limit in the page footer: this checker does not
  check the official MCA register and uses no MCA data. A CIN that
  passes here is well-formed, not proof of a real, active company.
- Before publishing, I reviewed the page and approved two small fixes:
  sloppy duplicate ownership codes were removed from the reference
  table, and the result wording was changed from "looks genuine" to
  "looks valid", because the page cannot prove a company is genuine.
- I also approved making the page live and publishing the public repo.
