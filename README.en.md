<p align="right"><a href="https://github.com/al8bright/al8bright/blob/main/README.md" lang="ko">한국어</a> · <b>English</b></p>

# Ethan · Full-stack developer

I lead the software team at a dental implant manufacturer, where I design, build and run our ordering and HR systems.
Outside work, I run a travel magazine about Daegu and build the online store for my family’s peach farm.

[Blog](https://socialofpeach.com/en) · [About](https://socialofpeach.com/en/about) · [Motion lab](https://socialofpeach.com/en/lab/motions)

## 29 drafts and nothing to read

The first version of [**Taste of Daegu**](https://tasteofdaegu.com/en) had recommendations, notifications and a help desk. I hadn’t published a single article.

For the second version, I started with **an editor for writing articles in Korean**. Two weeks later, the magazine went live. By the end of launch day, readers could browse 16 features in Korean, English, Japanese and Traditional Chinese.

[How I rebuilt Taste of Daegu with Next.js, FastAPI and PostgreSQL](https://socialofpeach.com/en/posts/taste-of-daegu-from-idea-to-launch)

## Try these in your browser

- [**Social of Peach Lab**](https://socialofpeach.com/en/lab) lets you compare animations and layouts, then copy an AI prompt describing the example you like.
- [**flask-starter**](https://github.com/al8bright/flask-starter) is a Flask and PostgreSQL template with login and an admin dashboard. I used it to build the [demo site](https://flask.socialofpeach.com/en/demo), where you can post a notice and pin it without signing in.

## When AI agents agree

In [**hermes-slack**](https://github.com/al8bright/hermes-slack), I share the roles I designed for ten AI agents and how I connected Hermes Agent to Slack.

Four agents recommended a gradual move from Flask to FastAPI. Oscar, the designated skeptic, pointed out that none had checked the code or traffic. [The team put the migration on hold and approved a benchmark](https://github.com/al8bright/hermes-slack/blob/main/docs/02-kanban-workflow.md#견제가-실제로-작동했다).

I also asked Claude, Codex and agy to review my blog twice each. I checked the findings myself and wrote up [what all six reviews flagged and what only Claude caught](https://socialofpeach.com/en/posts/claude-codex-agy-site-analysis).

## Desktop tools

- [**btterm**](https://github.com/al8bright/btterm) · Enable Bash or Zsh integration in this SSH client and the SFTP pane follows you when you `cd` in the terminal.
- [**jamak_converter**](https://github.com/al8bright/jamak_converter) · I’m building an app that creates Korean subtitles for Japanese videos. Speech recognition and translation run locally by default. Switching translation models reuses the cached transcript.
- [**audio-converter**](https://github.com/al8bright/audio-converter) · Preview which files the app will convert or copy before a batch job. It supports MP3, M4A, OGG, FLAC and WAV.
- [**video-converter**](https://github.com/al8bright/video-converter) · Convert videos to H.264 MP4 with NVIDIA CUDA and NVENC. The app falls back to the CPU if GPU acceleration fails.
- [**utube-downloader**](https://github.com/al8bright/utube-downloader) · Search YouTube for music and download selected tracks in batches as MP3, FLAC or MP4.

## Design decisions in private projects

I built all three with Python and FastAPI on the server and React and TypeScript in the browser.

- **Peach farm store** · Different varieties ripen at different times, so the store lets us set a separate shipping date for each parcel in an order.
- **Self-service photo booth** · If the connection drops, the browser stores the photos and retries the upload when it reconnects. Guests scan a QR code to view their photos.
- **AI work log** · If a summary includes a number missing from the original notes, the app moves that item to a review queue.

## Systems I’ve built at work

- **Collaboration** · I built an interactive org chart, WebRTC video calls, WebSocket chat and single sign-on across internal services.
- **Legal research** · I used Gemini and Vertex AI to build a retrieval-augmented generation (RAG) assistant that answers questions with references to statutes and case law.
- **Infrastructure** · I set up server redundancy and backups in a Proxmox virtualization environment.

<details>
<summary><b>Experience</b></summary>
<br>

| Period | Company | Role |
|---|---|---|
| 2021.07 – now | Dental implant manufacturer | Team Lead, Software Team |
| 2018.07 – 2021.07 | Public-sector SI company | Web Developer |
| 2015.12 – 2018.03 | Industrial equipment R&D company | Software Engineer, R&D Lab |
| 2012 – 2015 | Web agencies, e-commerce startup, IT services | Web Developer |

</details>
