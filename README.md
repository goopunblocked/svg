# Goop

Goop is a single, self-contained file. Fonts, styles, scripts and the AI runtime are
all built in.

| File | What it is |
| --- | --- |
| `index.svg` | Goop. This is what https://cdn.jsdelivr.net/gh/goopunblocked/svg@main/index.svg serves. |
| `Goop.svg` | The same file as `index.svg`, under the name some links use. |
| `index.html` | The same Goop as a regular web page, for hosts that serve HTML. |
| `manifest.webmanifest`, `icon.svg` | Let people install `index.html` as an app (Chrome/Edge: Install Goop). Upload them next to `index.html`. |
| `s3/` | The two extra files that go in the Amazon S3 bucket (see below). |

Open the `.svg` link directly in a browser tab. In an `<img>` tag its scripts don't run.

## Where the rest of Goop lives

Chat, staff ranks, pictures, the Discord bridge, Goop's Wisp, Movies, Music, Manga
and GoopBlox run on Render from the
[`unicyclevryt-tech/goop-backend`](https://github.com/unicyclevryt-tech/goop-backend)
repository. Its `RENDER-SETUP.md` lists the settings and staff keys.

## Amazon S3

Goop's web browser loads two pages from the S3 bucket behind the scenes, even when
Goop itself is opened from jsDelivr. Upload these to the top level of the bucket:

- `index.svg` and `index.html` from this folder (the current Goop),
- `s3/Goop.svg`: the browser runtime. Opened directly, it sends people to `index.svg`.
  It is **not** the same file as `Goop.svg` above.
- `s3/nosw.html`: the backup browser page.

## Updating

1. Replace `index.svg`, `Goop.svg` (a copy of `index.svg`) and `index.html` with the
   new build.
2. Push to `main`. jsDelivr caches `@main` for up to about a day. To refresh it now,
   open https://purge.jsdelivr.net/gh/goopunblocked/svg@main/index.svg (and the same
   with `Goop.svg`).

Older source files (`app/`, `tools/build.py`, the old `site/` and a copy of the
backend) were removed because they were out of date: building from them would have
undone later changes. They are still in the Git history.
