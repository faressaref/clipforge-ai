# ClipForge AI — Automatic Editing MVP v2

A static browser-based AI clipping workflow. The app uses Gemini for video understanding and FFmpeg.wasm in the browser for rendering. It does not require Docker or a paid rendering server.

## What this build does

- Upload one local video (up to 100 MB / 10 minutes in this MVP).
- Send the video to the Gemini Files API and wait for processing.
- Use `gemini-3.8-flash` to select distinct short-form moments from the full video.
- Follow natural-language editing instructions entered by the user.
- Ask the model for clip titles, hooks, reasons, and timestamped caption segments.
- Accept image attachments as visual/brand references; the first image is used as a logo overlay (a filename containing `logo` or `brand` is preferred).
- Accept an audio attachment as background music and mix it under the original audio.
- Automatically render every selected clip in 9:16, 1:1, or original aspect ratio.
- Burn generated captions into the clip, overlay a logo when provided, and package all MP4s into one ZIP.
- Show video previews and individual MP4 download links after rendering.

## Run locally

Because this project uses JavaScript modules, serve the folder with any static HTTP server. For example, with Python installed on Windows:

```powershell
cd path\to\clipforge-ai
py -m http.server 8080
```

Then open `http://localhost:8080`.

It can also be deployed as a static Vercel project with no build command.

## Gemini API key

1. Create a key at https://aistudio.google.com/app/apikey.
2. Open Settings in ClipForge and paste the key.
3. The key is stored in `sessionStorage` for the current browser tab only.
4. The app calls the Gemini Developer API directly from the browser. It does not send the key to a ClipForge server.

The code uses `gemini-3.8-flash` for video analysis. Google offers a free tier for selected models, but quotas and model availability vary and can change. The app does not automatically switch to paid APIs or upgrade billing. If the free quota is exhausted, the request fails and the user must wait for quota reset or choose another free key/provider.

## Important limitations

- **AI analysis is cloud-based; video rendering is local.** FFmpeg.wasm uses the user's device, memory, CPU, and battery. It may be slow on phones and older computers.
- This build is an automatic editing MVP, not a finished professional editor. Vertical framing uses a center crop, not face/person tracking.
- Caption timing and wording are AI-generated and can contain mistakes. Always review the exported clips before publishing.
- Image attachments are limited to 3 MB each (up to four are sent as visual references). The first image is overlaid as the logo; other images are reference-only in this version.
- One audio attachment can be used as background music. Intro/outro video files, automatic URL ingestion, connected accounts, cloud rendering, and face tracking are not implemented yet.
- The app uses browser-side API calls. Do not deploy it as a public multi-user service with a shared key. A production SaaS needs server-side auth, per-user keys/quotas, secure storage, abuse controls, and a processing worker.
- Gemini free-tier content handling and quotas are governed by Google's current terms and pricing. Do not upload sensitive or private videos unless you are comfortable with those terms.

## No paid fallback

There is intentionally no paid provider fallback in this build. A provider switch must be configured explicitly; the app will not silently call a paid API. Rendering is performed locally and does not incur a server-rendering fee.
