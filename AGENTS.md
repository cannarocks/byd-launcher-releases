# AGENTS.md

Instructions for AI agents (and people) who write in this repository. It is the **public shop window** of Cannarocks Launcher: the source code lives in a separate private repository (`cannarocks/byd-launcher`), here there are only the README, the release notes and the APKs attached to GitHub Releases.

## Language

- **English only**, everywhere in this repository: README, CHANGELOG, release notes, commit messages, release titles.
- The app's interface is in **Italian**. When you name a button or a screen, write the English meaning first and the on-screen Italian label in italics in brackets: Settings → Info → Updates (*Impostazioni → Info → Aggiornamenti*).

## Audience and tone

- Readers are BYD Seal U owners, not developers. Write what changes for them in the car, not how it was built.
- Confident and warm, plain words, short sentences. Promotional is fine; exaggeration is not.
- Every claim must be **true for the version being released**. No figures you can't back up (CPU, battery, speed), no "the first", "the best", "the only".
- Experimental features are marked *(experimental)* until they are tested in the car.

## Never write

- Internal test details: HAL ids or method names, logcat lines, feature ids, recording file names, "to verify in the car" lists, dates of test drives.
- Personal data: the author's email, licence plate, addresses, photos of the street or the house (camera frames included).
- The BYD logo or anything that looks like official BYD material. "BYD", "Seal U" and "DiLink" are named only to state compatibility, and the disclaimer at the end of the README stays.
- Privacy promises stronger than the truth. Today: no account and no data collected by the launcher itself; Mapbox receives the position for search and routes, and anonymous usage data under its own terms; GitHub is contacted to check for updates. Update this wording if the code changes.

## Files

| File | What it is |
|---|---|
| `README.md` | The landing page. Update it when a feature is added, removed or leaves *experimental*. |
| `CHANGELOG.md` | One short section per version, newest first: `## <version> · <short title>`, two or three sentences, a link to the full notes. |
| `notes/v<version>.md` | The release notes shown on the GitHub release **and in the car** (the publish script puts the first 600 characters, without Markdown, in `update.json`). Lead with what matters most. |
| `assets/` | Images for the README. Renders and screenshots of the launcher only; no BYD logo, no real camera frames. |

## Release notes for a new version

1. Start from the internal notes of the private repo (`releases/v<version>/RELEASE.md`), keep only what a driver notices, and rewrite it in English for this audience.
2. Group by what the user sees: The dashboard, Navigation and music, Trips, Climate, Cameras, Reliability, Before you install. Skip empty groups.
3. Fixes are written as the new behaviour ("The temperature moves one degree per tap"), not as the old bug.
4. Write `notes/v<version>.md`, add the section to `CHANGELOG.md`, update the README if needed.
5. Publish from the private repo with `.\tools\release.ps1 -Publish`: it refuses to run without `notes/v<version>.md` and creates the GitHub release with the APKs, the notes and `update.json`.

## Feature requests and bug reports

- They arrive as GitHub issues through the forms in `.github/ISSUE_TEMPLATE/` (`feature request`, `bug`); ideas planned by the author also carry `roadmap`.
- Reply in English, thank first, then say plainly what happens: planned, needs data from the car, or not possible (and why, in driver's words: "the car doesn't share that information with the screen").
- Never promise dates. When a release ships a request, link the issue from the release notes and close it with a link to the release.
- Keep the README's "What's next" list in step with the open `roadmap` issues.
- Remove licence plates, addresses or photos of where people live from issues, and say why.
- Questions, tips and photos go in **Discussions**; move an issue there when it is a question, not a request or a bug. New releases can be announced in the Announcements category with a link to the release.

## Credits that must stay

The 3D model "2024 BYD Seal U DM-i" by Ddiaz Design (Sketchfab) is licensed **CC BY-NC-SA 4.0**: keep the attribution in the README footer, and don't present the app as something sold while it uses this model. Keep the other credits (Inter, map providers, Mapbox) too.
