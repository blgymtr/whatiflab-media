<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="What If Lab media"></p>

**English** · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md)

# What If Lab media

Video hosting for the @whatiflab.science reels. The repository serves 22 short MP4 videos from the `v/` folder through GitHub Pages, so that they can be fetched by direct URL.

**Live site:** https://blgymtr.github.io/whatiflab-media/

## Why it exists

Publishing a reel to Instagram through an automated flow needs the video to be reachable at a public direct URL. A free static host solves that: each finished video is committed to this repository and served by GitHub Pages. The repository is that storage for the @whatiflab.science reels.

## What it does

- Serves 22 short vertical MP4 videos from the `v/` folder, each fetchable by a direct URL.
- Names the files with a running number and a topic, for example `01_moon-disappears.mp4`, `02_black-hole.mp4` and `22_magnetic-field.mp4`.
- Holds a one-line placeholder page (`index.html`) so the site root resolves.

## What it is good for

- Handing a public video URL to an Instagram publishing step.
- Keeping an archive of the finished "what if" science reels.
- Reusing the same files elsewhere, since each one has a stable address.
- Quickly checking which topics have already been published, using the numbered file names.

## Ideas for future work

- Add a manifest file (for example JSON) that maps each file to its caption, topic and publication status.
- Add poster images so a video can be previewed without downloading it.
- Replace the placeholder page with an index that lists the videos.
- Add a small script that checks every file in `v/` is a playable MP4 of the expected size.
- Add a simple scheme for versions, in case a video is re-rendered and the URL must stay the same.
- Document the naming rule and how new videos are added.

## How it looks

![Frames from six What If Lab videos](docs/images/contact-sheet.png)

*One frame from each of six videos (01_moon-disappears, 02_black-hole, 05_earth-stops, 12_hole-through-earth, 17_earth-rings, 22_magnetic-field): a "What if" question as a title with a simple illustration below.*

## Contents

- `index.html`: a one-line placeholder page
- `v/`: the MP4 videos (22 files, numbered and named by topic, about 170 MB in total)

This repository holds media files only. There is no code, no personal data and no keys.
