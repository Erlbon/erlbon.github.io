# erlbon.github.io

This is the source of [erlbon.github.io](https://erlbon.github.io/), the website for Erlbon's free, open-source programs.

## Pages

| Page | What it is about | Source of the program |
|---|---|---|
| [Front page](https://erlbon.github.io/) | A short introduction, and a card for each project | |
| [How the tools fit together](https://erlbon.github.io/together/) | One comic, from download to phone | |
| [Contact](https://erlbon.github.io/contact/) | Questions, bug reports and security problems | |
| [Dossier](https://erlbon.github.io/dossier/) | A dual-pane file manager | [dossier](https://github.com/Erlbon/dossier) |
| [The Redactor Tools](https://erlbon.github.io/redactors/) | The page for the five Redactor apps | |
| [The ƆBZ Redactor](https://erlbon.github.io/cbzredactor/) | Metadata of comics | [cbzredactor](https://github.com/Erlbon/cbzredactor) |
| [The ƎPUB Redactor](https://erlbon.github.io/epubredactor/) | Metadata of ebooks | [epubredactor](https://github.com/Erlbon/epubredactor) |
| [The ɯP3 Redactor](https://erlbon.github.io/mp3redactor/) | Tags of music | [mp3redactor](https://github.com/Erlbon/mp3redactor) |
| [The Ʌideo Redactor](https://erlbon.github.io/videoredactor/) | Metadata of video | [videoredactor](https://github.com/Erlbon/videoredactor) |
| [The Ⅎolder Redactor](https://erlbon.github.io/folderredactor/) | Markdown notes for folders | [folderredactor](https://github.com/Erlbon/folderredactor) |
| [Local databases](https://erlbon.github.io/databases/) | Offline databases for the Redactor Tools | |
| [Pluteus](https://erlbon.github.io/pluteus/) | A light book, comic and music server | [pluteus](https://github.com/Erlbon/pluteus) |
| [Pluteus compared](https://erlbon.github.io/pluteus/compare/) | Pluteus beside other servers | |
| [Accipio](https://erlbon.github.io/accipio/) | A download manager for Windows | [accipio](https://github.com/Erlbon/accipio) |
| [Roda](https://erlbon.github.io/roda/) | A desktop for Windows | [Roda](https://github.com/Erlbon/Roda) |
| [Roda: privacy](https://erlbon.github.io/roda/privacy/) | Privacy statement for signing in with Google | |
| [Ianitor](https://erlbon.github.io/ianitor/) | Rescue tools for Windows, on a USB stick | [Ianitor](https://github.com/Erlbon/Ianitor) |
| [Ianitor: history and roadmap](https://erlbon.github.io/ianitor/history/) | How the tools are chosen, and the plans | |

[KinderkopjeDB](https://erlbon.github.io/kinderkopjedb/) has its own site, from [its own repository](https://github.com/Erlbon/kinderkopjedb).
The front page links to it.

## How the site is made

- The site is plain HTML and CSS. There is no build step. GitHub Pages serves the files from `main`.
- Each page is an `index.html` in its own folder. The stylesheet is `assets/style.css`.
- The icons are copies from the repository of each project. If a project changes its icon, copy it here again.

## Change a page

1. Edit the `index.html` of the page.
2. Open the file in a browser to check it.
3. Push to `main`. GitHub Pages publishes the change in one or two minutes.

## Add a project

1. Make a folder with an `index.html`. Copy `dossier/index.html` as the template.
2. Add a card on the front page.
3. Add a link to the "More from Erlbon" lists of the other pages.
4. Add a `<url>` to `sitemap.xml`.

`CLAUDE.md` has all the rules for the site.
