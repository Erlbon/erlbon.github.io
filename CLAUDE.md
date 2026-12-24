# erlbon.github.io

This is the public landing and SEO site for Erlbon's projects. It is plain static HTML and CSS, with no build step and no JS framework. GitHub Pages serves it as it is from `main`.

The front page is generic: a short intro and one card per project. The Redactor family has its own hub at `/redactors/`. Every app has its own sub-page, except KinderkopjeDB.

The projects:

- **Dossier**: a file manager. Page `dossier/`.
- **The Redactor family**: cbzredactor, epubredactor, mp3redactor, videoredactor and folderredactor.
- **Pluteus**: a library server. Page `pluteus/`.
- **Accipio**: a download manager. Page `accipio/`, added 2026-11-04.
- **Roda**: a desktop shell for Windows, an Apache-2.0 fork of Cairo Desktop. Page `roda/`, added 2026-12-05. It has had releases since 2026-12-07, so the page has a download button and a `downloadUrl`. Screenshots follow from the VM rounds.
- **Ianitor**: rescue tools for Windows. Pages `ianitor/` and `ianitor/history/`. The front page and `sitemap.xml` do not have it yet.
- **KinderkopjeDB**: a cycling data tool. The live app is the project repo's own Pages site at `/kinderkopjedb/`. So this repo has no page for it, and the front-page card links straight there. Its icon file and its `data-app` value keep the old name, `kinderkopje`.

## Commands
- Preview: open `index.html` (or any `<app>/index.html`) directly in a browser. No server or build is needed.
- Deploy: `git push` to `main`. Pages redeploys within a minute or two, with no manual step.

## Layout

| Path | What it is |
|---|---|
| `index.html` | the generic front page |
| `together/` | how the tools fit together |
| `contact/` | the contact page |
| `dossier/`, `accipio/` | one page each |
| `pluteus/`, `pluteus/compare/` | Pluteus, and its comparison with other servers |
| `roda/`, `roda/privacy/` | Roda, and the privacy statement for signing in with Google |
| `ianitor/`, `ianitor/history/` | Ianitor, and its history and roadmap |
| `redactors/` | the Redactor family hub: formats, what the apps share, sources, data licences |
| `cbzredactor/`, `epubredactor/`, `mp3redactor/`, `videoredactor/`, `folderredactor/` | one page per Redactor |
| `databases/` | the local databases of the Redactors |
| `assets/style.css`, `assets/img/` | the stylesheet, the icons and `screenshots/` |
| `robots.txt`, `sitemap.xml` | for search engines |

### Names and the mark
- The front page's headliner (its header wordmark) is "ErlBon Software Repository", **on the front page only**. It is the owner's choice (2026-11-30, replacing "RIL HUMIN TOOLZ").
- Everything else uses "Erlbon": titles, descriptions, Open Graph, structured data, the other pages' headers and every link text. Erlbon is the GitHub handle, and also the author in the JSON-LD.
- Every page's header starts with the erlbon mark, `assets/img/erlbon-solid-white.svg`, in place of the old bar. It is the white solid form because the site is dark only.
- The hub pages (front, `redactors/`, `together/`, `databases/`) use the erlbon favicon: `erlbon.ico` plus `erlbon-favicon.svg`, which turns white on a dark browser theme. App pages keep their app icons.
- The mark's files are copied from the erlbon-brand repository and edited only there.

## Domain notes
- **SEO on each page:** a unique `<title>`, meta description and canonical link, Open Graph and Twitter card tags, and a JSON-LD `SoftwareApplication` block.
- **The JSON-LD block has:** name, alternateName, description, url, `downloadUrl` pointing at `.../releases/latest`, operatingSystem, offers price 0, and author. The author is `{"@type":"Person","name":"Erlbon","url":"github.com/Erlbon"}`: the GitHub handle, not the owner's real name or email.
- **A project with no usable release** has no `downloadUrl` (Ianitor now: its latest release on GitHub is a tools release).
- **Wordmarks:** each Redactor's branded name uses a stylized "turned letter" wordmark (e.g. ƆBZ, ƎPUB) that is not plain ASCII. Every page also repeats the plain keyword form ("CBZ", "EPUB", "MP3", "video") in title, description and body, so text search does not rely on the glyph alone.
- **Theme:** a dark "redacted document" theme. Each app's own brand color, sampled from its icon, is applied per page through `data-app` on `<body>` (for example `cbz`, `epub`, `mp3`, `video`) and CSS custom properties.
- **The text is hand-written summary copy**, not generated from each app's README. It does not update itself when an app changes, and it can drift.
- **Icons:** each app's `assets/icon.png` is copied in by hand from that app's own repo, not referenced live. Recopy it here if an app's icon changes.
- **Contact text:** the text between `erlbon-contact:start` and `erlbon-contact:end` comes from the erlbon-brand repository. Never edit it here.
- **When to update:** update a project's page when that project is **released** (versions, download, what it can do), not during feature work. Verify every claim against the project's own README and release notes.
- **Dossier screenshots** are made from sample folders and a made-up Home page, with no real drives, servers or devices. Regenerate them from a Dossier checkout with a script that sets up sample data, never from a real profile.

### Add a new project
1. Make a new folder with an `index.html`. For a program that is not a Redactor, copy `dossier/index.html` or `pluteus/index.html` as the template.
2. Add a card on the front page.
3. Add a pill in the "More from Erlbon" lists of the other pages.
4. Add a `<url>` in `sitemap.xml`.

### Add a Redactor
1. Copy a Redactor sub-page.
2. Add a card and a table row on `redactors/index.html`.
3. Add the sibling pills on the other Redactor pages.

## Family conventions that apply here
- **Text:** all visible text follows [STYLE.md in Erlbon/.github](https://github.com/Erlbon/.github/blob/main/STYLE.md).
- **Sync first** (see below): other sessions may edit this repo too.
- **Landing page honesty:** the Formats and feature claims on each app's page must match that app's real menu actions and file-picker filters, not what the underlying library could do in theory. This has been wrong in both directions before: a claimed capability that was never wired into the GUI, and a real shipped feature that was missing here. Verify against the app's own repo before describing what it does.
- **Rules that do not apply:** version-bump, progress-feedback, promote-to-redactor_common, and cross-platform. This repo has no `APP_VERSION`, no per-book loops and no shared library dependency, and it is not a desktop app.

### Sync first
Other Claude sessions, sometimes on other machines, edit these repos at the same time.

1. Before editing, and again right before every `git push`, run `git fetch origin -q; git status --porcelain -b`.
2. Confirm that you match origin and that the tree is clean.
3. Fast-forward if behind. Resolve if diverged.

Full family conventions: `.claude/skills/redactor-conventions/SKILL.md` in [redactor_common](https://github.com/Erlbon/redactor_common).
