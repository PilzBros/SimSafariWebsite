# SimSafari Website Archive

This repo has an unofficial recreation of the Maxis SimSafari pages from 1997 to 2000. We rebuilt the pages from Internet Archive (Wayback Machine) captures.

| Site | Host | Original site | Official dates |
| --- | --- | --- | --- |
| `simsafari` | [simsafari.pilzbros.com](https://simsafari.pilzbros.com) | `maxis.com/games/simsafari/`, with the copies on `simweb.maxis.com` and `ftp.maxis.com` | June 1997 to 2000 |

Maxis developed SimSafari. Electronic Arts owns Maxis. Electronic Arts and Maxis do not host or endorse this archive.

## What the site shows

- The Internet Archive kept only a small part of the old pages. Most of the recovered content is text. Most images are lost.
- Each page shows its latest real capture from the official dates. Redirect and error captures are not real pages.
- The PAGE HISTORY bar below the archive notice gives each distinct older capture of a page. The home page has 5 versions, from June 1997 to April 2000. Two of these versions are from the Maxis mirror hosts `ftp.maxis.com` and `simweb.maxis.com`.
- The 2000 home page had a Flash menu. The Internet Archive did not keep it. In its place, the page shows a menu that we made, with the label MENU (NOT ORIGINAL). The **ALL PAGES** button in the archive notice also opens a list of each recovered page.
- The Jungle Jargon game was a Java applet. The Internet Archive did not keep it.
- The pages keep their original addresses, for example `/games/simsafari/screens.html`. The home page `/` sends the visitor to `/games/simsafari/`.
- An image that the Internet Archive did not keep shows as a plain box with its alt text. [MISSING.md](sites/simsafari/MISSING.md) lists each lost image and page.
- The domain `simsafari.com` was only a parked domain. This archive does not use it.

## Repo layout

```
social-preview.png       repo picture and share image (1280 x 640), from the leopard and jeep art
kit/                     pinned copy of WaybackSiteKit (do not edit)
sites/
  simsafari/
    site.toml            settings of the site
    layouts/             home page redirect and 404 page
    static/social-preview.png  share image for search engines and social sites
    static/              recovered files, at their original paths
    captures/            each distinct capture of each text page, unchanged
    versions.json        the version list of each page
    manifest.json        original address, capture time and SHA-256 of each file in static/
    cdx/                 saved capture index (CDX) of the site
    MISSING.md           content that we could not recover, and why
    known_missing.txt    links that the link check accepts as known gaps
```

## Build

You need Python 3.11 or later and Hugo 0.131.0 or later.

1. Go to the root of the repo.
2. Do this command:

   ```bash
   bash kit/build.sh simsafari
   ```

3. The output is in `sites/simsafari/public`.

> **WARNING:** Do not deploy the output of Hugo alone. That output does not have the archive notice, the PAGE HISTORY bar or the latest captures.

## Cloudflare Pages

| Setting | Value |
| --- | --- |
| Project name | `simsafari` |
| Build command | `bash kit/build.sh simsafari` |
| Build output directory | `sites/simsafari/public` |
| Environment variables | `HUGO_VERSION=0.131.0`, `PYTHON_VERSION=3.11` |
| Build watch paths | `sites/simsafari/*`, `kit/*` |
| Custom domain | `simsafari.pilzbros.com` |

## Get the data again

The kit README tells how to get the captures. These are the steps for this site:

1. Set `WSK_RAW_STORE` and the NordVPN service credentials.
2. Do these commands:

   ```bash
   bash kit/wsk.sh cdx simsafari
   bash kit/wsk.sh download simsafari --mime any --status 200,301,302
   bash kit/wsk.sh make_versions simsafari
   bash kit/wsk.sh place simsafari
   bash kit/wsk.sh requisites simsafari
   bash kit/wsk.sh download simsafari --mime any
   bash kit/wsk.sh place simsafari
   ```

## Commit rules

Install the commit hook one time in each clone:

```bash
bash kit/install_hooks.sh
```

The hook refuses a commit message with a `Co-Authored-By` line, a task tracker issue name or the name of an AI tool.

## Rights

SimSafari is a trademark of Electronic Arts Inc. The recovered pages, images and files belong to their owners. This repo keeps them only to preserve the old website.
