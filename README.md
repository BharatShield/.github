# BharatShield/.github

This repository exists for exactly one reason: **it holds the organisation profile**.

GitHub renders [`profile/README.md`](./profile/README.md) at
[github.com/BharatShield](https://github.com/BharatShield) — the page a visitor sees before
they open any repository. That is the only file here with a public effect.

## Where everything else lives

| What | Where |
| :--- | :--- |
| **Website** — mission, architecture, contributors | <https://bharatshield.github.io/> ([repo](https://github.com/BharatShield/bharatshield.github.io)) |
| **Specification** — design, decisions, tasks, traceability | [`BharatShield/docs`](https://github.com/BharatShield/docs) |
| **Code** | the eleven module repositories, linked from the profile |

## What is in here

| Path | Purpose |
| :--- | :--- |
| `profile/README.md` | The organisation profile. Keep it short — it is an introduction, not a duplicate of the website |
| `profile/CONTRIBUTORS.md` | Repository record of the charter volunteers; the published version is on the site |
| `profile/archive/` | **Deprecated.** The superseded "Bharat Shield V2" whitepaper and SRS, kept for historical reference. Do not build from them |
| `profile/*.png` | Organisation mark — 640 px for the profile, and the master asset |
| `LICENSE` | MIT |

## Notes for maintainers

- **GitHub Pages is deliberately disabled on this repository.** The site is published from
  `bharatshield.github.io`. Turning Pages back on here would create a second site that
  drifts from the first.
- **Nothing in `profile/archive/` should be edited or linked from current documents.** It
  records a plan that has been replaced.
- **The profile is an entry point, not a manual.** When something belongs in the
  specification or on the site, link to it rather than restating it here — the same rule
  the specification itself follows.
