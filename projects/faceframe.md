---
title: "FaceFrame"
title_accent: "Frame"
kicker: "Project · Computer Vision"
tagline: "A free, open-source Mac app that sorts event photos and videos by the people in them, entirely on your own machine, so every guest can find their own pictures."
description: "FaceFrame groups the faces in a local folder or public Google Drive link into per-person galleries using InsightFace, with selfie search and static per-person site export, and nothing uploaded."
role: "Solo builder"
status: "Open source"
type: "Desktop app"
tags: "Computer Vision, Python, FastAPI, Open Source"
date: "2026-12-10"
image: "/image/optimized/project-faceframe.webp"
repo: "https://github.com/manish-9245/faceframe"
video: "https://faceframe.buildwithmanish.com/demo.mp4"
video_poster: "/video/faceframe-demo.jpg"
links: "Live site|https://faceframe.buildwithmanish.com/; Download for Mac|https://faceframe.buildwithmanish.com/download/mac"
tech: "Face analysis|InsightFace buffalo_l (SCRFD detection + ArcFace embeddings) + ONNX Runtime; Grouping|HDBSCAN; Backend|Python 3.10+, FastAPI, SSE; Frontend|Vanilla JS, no build step; Video|ffmpeg; Acceleration|CoreML (Apple Neural Engine), CUDA or CPU fallback; Distribution|macOS .dmg, shell installer, Docker"
application_category: "MultimediaApplication"
operating_system: "macOS"
---
Photographers and videographers deliver an event as one Google Drive folder with thousands of files, and every guest wants only the ones they are in. FaceFrame takes that folder (or a local one), finds every face, groups them by person, and gives you a gallery you can browse, download by person, and share as a static website. It is built for weddings, festivals, reunions and trips.

## What it does

- Takes a public Google Drive folder link with no sign-in or API key, or a local folder.
- Groups faces by person with InsightFace embeddings and HDBSCAN, plus a quality gate, a same-frame veto and a review queue so one person is not split into two groups.
- Samples videos frame by frame, so a video shows up under every person found in it.
- Finds every photo of you from a selfie or the live camera.
- Lets you rename people, merge duplicates, mark a group "not a person" and undo.
- Downloads one file, one person or everything as a streaming zip, and exports the gallery or one site per person to host anywhere. For Drive galleries, "Link to Drive" mode renders files from Drive instead of copying them.

## Architecture

Everything runs on one machine. A small FastAPI server starts one pipeline subprocess per job, so a crashed job cannot take the app down. The pipeline fetches, scans, extracts faces, clusters and finalizes. Progress is written as JSONL events and streamed to a vanilla-JS single-page app over SSE, so the log survives restarts. Jobs are plain files under `~/.faceframe`, with no database to run.

![FaceFrame architecture: Drive link or local folder, fetch, scan, extract, cluster, finalize, job folder, FastAPI server, web app and static export](/image/optimized/faceframe-architecture.png)

Acceleration is picked at runtime: CUDA first, then CoreML on the Apple Neural Engine, then CPU. On an M-series Mac it processes about 6 files per second.

## Privacy

Photos, thumbnails, embeddings and galleries stay on your machine, and the server binds to 127.0.0.1 only. The only network calls are the one-time model download of about 300 MB and, for Drive sources, the download from Google. Face embeddings are biometric data, so if you publish a gallery of other people, tell them first.

## Limits

The static export has no selfie search, and videos show a poster frame. Tiny, blurred or turned-away faces can land in Unsorted, and recognition is not perfect, so review the duplicates panel after a big run.

## Try it

Download the macOS app (Apple Silicon, macOS 12 or later) from the [FaceFrame site](https://faceframe.buildwithmanish.com/). It is not notarized yet, so right-click and choose Open the first time. You can also install from the terminal or with Docker. The code is MIT licensed on [GitHub](https://github.com/manish-9245/faceframe).
