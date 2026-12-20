# Otakio

[![CI](https://github.com/Garryth69/otakio/actions/workflows/ci.yml/badge.svg)](https://github.com/Garryth69/otakio/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/Garryth69/otakio)](https://github.com/Garryth69/otakio/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

**Manga reader for the PS Vita**: library, reader, offline downloads, `.cbz`/`.zip` import and backups.
A fork of [NOBORU](https://github.com/Creckeryop/NOBORU), with features inspired by [Mihon](https://github.com/mihonapp/mihon).

Interface in English, Portuguese (Brazil), Spanish, French, German, Italian, Russian, Japanese, Chinese (Simplified and
Traditional), Korean, Indonesian, Vietnamese, Thai, Turkish and Polish.

| | |
|---|---|
| ![LiveArea](docs/screenshots/livearea.png) | ![Library](docs/screenshots/library.jpg) |
| ![Reader settings with page colors](docs/screenshots/reader.jpg) | ![Theme picker](docs/screenshots/themes.png) |

<sub>Cover art and pages are blurred on purpose: they belong to their respective owners.</sub>

---

## Legal notice

- Otakio is **only a reader**. It does **not host, distribute or include** any manga, comics or images.
- The app **ships without content sources**. It only shows content from extension repositories that **the user chooses
  to add**, the same way Mihon/Tachiyomi work.
- This project has no affiliation with the websites, publishers or authors of the works.
- You are responsible for what you access. Support the authors: buy official releases and use official services
  (the publishers' own apps and websites, local publishers, etc.).

## Installation

1. Download `Otakio-X.Y.Z.vpk` from [Releases](../../releases) and install it with **VitaShell** (the Vita needs
   HENkaku/Ensō). Each release also lists the file's SHA-256 if you want to verify the download.
2. Open Otakio. A short setup runs on the first launch. It covers the app language, the languages you read, adult
   content, reading direction, orientation, confirm button and theme.
3. On its last screen, **Install recommended sources** adds the
   [Otakio extension repository](https://github.com/Garryth69/otakio-extensions) and installs its own sources for the
   languages you picked. You can skip this: the same option stays in **Extensions → Select (Repositories)** while
   that repository isn't added, and any other repository can be added there too.

Your data lives in `ux0:data/otakio/` and is **kept** when you install a new version on top.

## Extensions

Sources are small Lua files published in an *extension repository* (an `index.json` plus `.lua` files). The project's
repository is **[Garryth69/otakio-extensions](https://github.com/Garryth69/otakio-extensions)**, kept separate from the
app.

To add a repository on the Vita:

1. Open **Extensions** and press **Select**, or go to More → Extensions → Repositories.
2. Choose **Add repository** and type `user/repository`, e.g. `Garryth69/otakio-extensions`. A full URL to any
   `index.json` also works.
3. The **Available** tab lists the sources. **Start** switches language and **X** installs.

**Active languages** (in the setup, or More → Browse / Extensions) decide which languages appear as tabs in Extensions
and in Browse.

Each source has a status dot:
- **green** works;
- **yellow** is unstable;
- **red** doesn't work.

The status updates itself: installed sources are checked when the app starts and while you read. When the repository
publishes newer versions, the **Updates** tab tells you. A source that was removed from its repository keeps working,
but shows *Removed from repository* so you can uninstall it.

**Safety:**
- every file the official repository publishes is pinned by its SHA-256 in `index.json`, and a download that doesn't
  match is refused;
- extensions run in a sandbox: no file access, no app data, read-only settings;
- adding a third-party repository asks for confirmation.

**Manual extensions (optional):**
- copy a `.lua` extension to `ux0:data/otakio/extensions/manual/` and it loads on the next start, labelled *Manual*;
- it needs a header such as `-- @id my.source`, `-- @name My Source`, `-- @lang en`;
- the app never updates or replaces manual extensions.

Mihon-format repositories (Android APKs) can be added too. Their extensions don't run on the Vita: the app only reports
how many of those sources already have a Lua equivalent.

## App updates

Updates install **inside the app**. At startup, Otakio checks the latest version in [Releases](../../releases) and
asks whether to update. It then downloads the VPK, checks it, installs it with the system installer and restarts.
Your library and settings are kept.

- **More → About → Check for app updates at startup** turns the automatic check off.
- **More → About → Check for app updates** checks by hand at any time.
- If the install can't be done inside the app, the VPK is left in `ux0:data/otakio/vpk/` to install with VitaShell.

## Features

- Library with categories, filters and new-chapter checks.
- Search inside each source (**Triangle** in a catalog) and global search.
- Per-source settings (**Square** in a source): filters that are remembered, the site's address when it moves, and the
  extension's own options. Sites that move to a new domain are followed automatically once the daily check finds them.
- Each extension shows whether it works and, when it doesn't, where it stops (no chapters, images blocked...).
- Reader settings at any time (**Select** while reading): orientation, direction and scaling per manga, and page
  colors like Mihon's: background, brightness, a color filter with presets, grayscale or inverted pages.
- Webtoon (vertical) mode: the page buttons jump a page at a time, or scroll (More → Controls).
- Offline downloads; the **Downloads** tab shows the queue, everything already downloaded and the download history.
- Import your own files: copy `.cbz`, `.zip` or image folders to `ux0:data/otakio/import/`.
- Backup and restore (More → Data): library, progress, history, categories, repositories and extensions. A backup is
  also made automatically before every app update.
- Themes with a live preview.
- Import NOBORU data if `ux0:data/noboru/` exists.
- Save the current page as PNG, JPEG or WebP.
- Engine with native TLS 1.3, WebP, AVIF and GIF; compressed and reused connections; HTML read in C.
- No telemetry: nothing about you or your reading is sent anywhere.

## Troubleshooting

`ux0:data/otakio/log.txt` records extension loading, installs and errors on its own: internal errors, the last
screens opened, system crash reports and memory use. URLs lose their query strings, and e-mail and IP addresses,
tokens, cookies and passwords are removed. Attach it when you open an [issue](../../issues).

## Development

Layout:

| Folder | Contents |
|---|---|
| `source/` | the app (Lua) + `eboot.bin` (engine) + `sce_sys/` (icon and LiveArea) |
| `engine/` | patches and script to rebuild the lpp-vita engine (see `docs/ENGINE_REBUILD.md`) |
| `tools/` | VPK builder, extension catalog generator, source tester and Vita simulator |
| `docs/` | `EXTENSIONS.md` (writing a source), `ENGINE_REBUILD.md` (the engine); `AGENTS.md` at the root sums up maintenance |
| `repo/` | **not part of this repository**: a clone of the extension repository |

Commands (Python 3 + `pip install lupa pillow`):

| Command | What it does |
|---|---|
| `python tools/build_vpk.py --name Otakio-X.Y.Z.vpk` | checks the Lua syntax and builds the release VPK (no extensions) |
| `python tools/build_vpk.py --with-catalog` | test VPK with the catalog from `source/repo/` bundled |
| `python tools/tests/sim.py <scenario> [--online] [--shots 100,200]` | runs the whole app on a simulated Vita and takes screenshots |
| `python tools/run_lua.py tools/tests/test_core.lua tools/tests/test_diag.lua tools/tests/test_browselang.lua` | JSON, HTML, serialization, log cleaning and language filter tests |
| `python tools/tests/test_migrations.py` | data migration tests |
| `python tools/gen_assets.py`, `python tools/gen_buttons.py` | generate the icons, logo, LiveArea and button glyphs |

To work on extensions, clone the extension repository into `repo/`:

```
git clone https://github.com/Garryth69/otakio-extensions repo
```

Then:

| Command | What it does |
|---|---|
| `python tools/gen_repo.py --kei <dir> --noboru <dir> [...] [--probe]` | builds the `repo/` catalog from keiyoushi themes, NOBORU parsers and the native extensions in `repo/native/` |
| `python tools/probe_sources.py [--ids file]` | tests sources live and writes `repo/health.json` |
| `python tools/prune_repo.py --kei <dir>` | follows keiyoushi removals and domain changes, and drops sources dead for 90+ days |
| `python tools/trace_source.py <id>` | prints every HTTP request an extension makes |

### Releasing a new version

1. Bump `VERSION`/`VERSION_NAME` in `source/assets/libs/config.lua`: the only place the version lives
   (`build_vpk.py` derives the `param.sfo` `APP_VER` from it).
2. Add a section for the version to [CHANGELOG.md](CHANGELOG.md).
3. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`. The release workflow builds the VPK and publishes the
   release with the changelog section as its notes. Manual alternative: `python tools/build_vpk.py`, then
   `gh release create vX.Y.Z build/Otakio-X.Y.Z.vpk`.

The app compares the latest release tag with its own version and offers to download the attached `.vpk`.

### Remote settings (no release needed)

[`remote.json`](remote.json) on `main` is read by the app at every start (and kept on the memory card for offline
starts). Editing it on GitHub changes installed apps without a new version:

| Field | Effect |
|---|---|
| `userAgent` | the browser identification sent to sites (must start with `Mozilla/5.0`); update it when sites start refusing an old one |
| `imageProxy` | the image converter, `https://` with one `%s` for the escaped image address (it must accept `&w=` too, like wsrv.nl) |
| `imageProxies` | several converters in order (up to 5, same format): the app moves to the next one when the one in use fails 4 times in a row. Keep `imageProxy` equal to the first, for 1.1.5 |
| `disabledExtensions` | extension ids whose sources are switched off, for one that misbehaves |
| `notice` | `{"id": "...", "until": "YYYY-MM-DD", "text": {"English": "...", "PortugueseBR": "..."}}`: shown once to every user |

Wrong values are ignored, never applied (`tools/tests/test_remoteconfig.lua` checks the published file too).

### Unattended maintenance

The extension repository runs on its own:
- **daily health check:** tests every source, records domain moves and refreshes the README;
- **weekly sync:** follows keiyoushi (new domains after a live probe, removals), adds new keiyoushi sources that pass a
  live test, takes keiyoushi's fixes for sources that don't work (kept only when a live test does better) and drops
  sources down for 90 days (at most 8 a week).
  It commits to `main`, but holds every removal back when there are more than 8, or when the keiyoushi clone looks
  broken;
- **status issue:** a pinned issue, *Catalog status*, is rewritten every week and whenever a robot fails. A keepalive
  commit stops GitHub from switching the schedules off after 60 quiet days.

Dependabot's updates (the pinned actions in all three repositories, the Python packages of the tools) merge themselves
when CI passes, major versions too; the catalog's CI dry-runs the robots' tools first. Site themes that change can be
fixed for every installed app through **engine patches** in the catalog, without a new version (see AGENTS.md).

## Contributing

Bug reports, source fixes, new sources and translations are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
Security problems: please report them privately, as described in [SECURITY.md](SECURITY.md).

## License

**GPLv3** ([LICENSE](LICENSE)), the same license as NOBORU, which Otakio was forked from. Anyone distributing the VPK must
also make the source code available, including the engine changes.

**Engine source:** `eboot.bin` is lpp-vita with Otakio's changes (TLS 1.3, WebP, AVIF, GIF, image conversion, shared
and compressed connections, an HTML parser in C, a font cache). The changes are in
[`engine/patches/`](engine/patches) and, as commits, in the fork
[Garryth69/lpp-vita](https://github.com/Garryth69/lpp-vita) (branch `otakio`, see its `BUILDING.md`).

The theme engines in `source/assets/libs/engines.lua`, `engines_extra.lua` and `engines_intl.lua` adapt to Lua the theme
logic of [keiyoushi/extensions-source](https://github.com/keiyoushi/extensions-source), licensed under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Credits

- **Author:** Garryth69, with AI assistance (Claude, by Anthropic).
- **NOBORU** by [Creckeryop](https://github.com/Creckeryop): the original reader and engine fork.
- **Engine:** [lpp-vita](https://github.com/Rinnegatamante/lpp-vita) (Rinnegatamante), VitaSDK, vita2d (xerpi),
  LuaJIT, curl, OpenSSL, libpng, libjpeg, libwebp, libavif, dav1d and stb_image.
- **Source themes:** the [Mihon](https://github.com/mihonapp/mihon) community and [keiyoushi](https://github.com/keiyoushi).
- **Logo title font:** [Fredoka](https://github.com/hafontia/Fredoka-One), SIL Open Font License 1.1.
- Full list of components and licenses: [NOTICE.md](NOTICE.md).
- **Original NOBORU translations:** SamuEDL, theHeroGAC, Rinnegatamante, Samilop Iter, lukrynka and rutantan.
