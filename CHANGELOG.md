# Changelog

## 1.0.1 (2026-12-14)

### Fixed
- New installs no longer stop at the start. HyperFrames no longer ships `hyperframes-core` and `hyperframes-animation`, and one-take still asked for them. It now needs only `hyperframes`.

### Changed
- HyperFrames runs at 0.10.43 (it was 0.8.223), the version its current skill describes. The starting template renders the same on both.
- SKILL.md says which instructions win where HyperFrames and one-take differ, so a run still asks its questions once and then finishes the film.
- Two build rules are written down: every tween goes on the kit's timeline, and the layout is measured once, while the timeline is built.

## 1.0.0 (2026-10-31)

The first release.

- One intake round, filled in from the repo and site, then storyboard, build, score, render, QA and a report with no more questions.
- Facts for the film (commits, span, active days, lines by language) computed from git.
- An original score on the film's bar grid, with sound effects keyed to the motion, mastered to −14 LUFS.
- One source re-laid out for 4:5, 9:16, 16:9 and 1:1, with each platform's UI bands as safe zones.
- QA on every file: size, frame rate, duration, loudness and true peak, black, frozen and silent stretches, end-card hold, text size and safe zones, plus HyperFrames lint and contrast.
- Inputs are treated as untrusted: copy and git text go into the page escaped, names that become paths are checked, GSAP and HyperFrames run at pinned versions (GSAP checked against its SHA-256), and the headless Chrome probe has a time limit. See SECURITY.md.
- `scripts/selftest.mjs` checks the toolchain and builds a file made to fail, which QA has to catch. CI runs it on every push to `main` and on pull requests.
