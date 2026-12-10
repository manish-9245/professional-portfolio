---
title: "FaceFrame"
title_accent: "Frame"
kicker: "Project · Computer Vision"
tagline: "A free, open-source Mac app that sorts event photos and videos by the people in them, entirely on your own machine, so every guest can find their own pictures."
description: "FaceFrame groups the faces in a local folder or public Google Drive link into per-person galleries using InsightFace, with selfie search and static per-person site export, and nothing uploaded."
role: "Solo builder"
status: "Open source"
type: "Desktop app"
tags: "Computer Vision, Python, Open Source"
date: "2026-12-10"
image: "https://faceframe.buildwithmanish.com/og.png"
repo: "https://github.com/manish-9245/faceframe"
links: "Live site|https://faceframe.buildwithmanish.com/; Download for Mac|https://faceframe.buildwithmanish.com/download/mac"
tech: "Face analysis|InsightFace (SCRFD detection, ArcFace embeddings); Video|ffmpeg; Acceleration|CoreML (Apple Neural Engine), CUDA or CPU fallback; Language|Python 3.10+; Distribution|macOS .dmg, shell installer, Docker"
application_category: "MultimediaApplication"
---
Event photographers and videographers usually hand over one huge shared folder. Finding yourself in it means scrolling through hundreds of frames. FaceFrame takes that folder, groups the faces by person, and gives each guest a gallery of their own photos and videos.

## What it does

- Takes a local folder or a public Google Drive folder link, with no sign-in or API key.
- Groups faces by person, with guards against splitting one person into several groups and a review list for uncertain matches.
- Lets you merge, rename, hide and undo groupings in the interface.
- Finds every photo of a person from a selfie or a live camera.
- Exports a static website per person, or a zip of sites, that you can host on Cloudflare Pages, Netlify or Vercel. A "Link to Drive" option loads images from the shared folder instead of copying them.

## How it runs

Everything runs locally. The server binds to 127.0.0.1, so the photos are never uploaded anywhere. Detection uses SCRFD and matching uses ArcFace embeddings from InsightFace, and ffmpeg handles video. On Apple Silicon it uses CoreML and the Neural Engine, with CUDA or CPU as fallbacks.

## Try it

Download the macOS app (Apple Silicon, macOS 12 or later) from the [FaceFrame site](https://faceframe.buildwithmanish.com/), or install from the terminal or with Docker. The code is MIT licensed on [GitHub](https://github.com/manish-9245/faceframe).
