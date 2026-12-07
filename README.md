# Reflect AI: live clothing mirror

**A browser-based "magic mirror" prototype: stand in front of your webcam and see a garment follow your body in real time.**

> The source code is in a private repository. This page describes the project, how it is built, and what it shows. I'm happy to walk through the code in an interview.

## What it does

- **Live mirror.** Uses the webcam with an explicit consent step and tracks body pose in the browser.
- **Garment overlay.** Garment photos are turned into a deformable 2.5D mesh, with separate torso and sleeve parts that follow the shoulders, arms and hips.
- **Occlusion and lighting.** On-device segmentation lets hair, face and hands pass in front of the garment, and a scene-light estimate tints and shades it to match the room.
- **Experimental 3D renderer.** A developer-only Three.js path, used to test whether full 3D is worth pursuing.
- **Private by default.** Frames and masks never leave the device and are cleared when the session ends.

## How it's built

| Area | Details |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Vision | MediaPipe Pose Landmarker and selfie segmentation (GPU with CPU fallback) |
| Graphics | Canvas/WebGL mesh warping, Three.js for the 3D prototype |
| Backend | FastAPI mock service for consented, expiring image jobs |
| Testing | Vitest and Playwright, about 300 tests |

## What I focused on

- **Real-time performance** in the browser, with throttled inference and graceful fallback when a model or the GPU isn't available.
- **Consent and privacy.** The camera starts only after an explicit opt-in, and no image is sent anywhere without a separate approval.
- **Clear limits.** The app says when it can't fit a garment instead of faking a fit.
- **Staged delivery.** The work went in sprints, each with a written handoff, test evidence and documented open questions.

## Status

Proof-of-concept prototype. It works locally with a webcam. It is not production software.
