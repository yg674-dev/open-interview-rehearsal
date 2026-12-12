# PM Interview Rehearsal

An open-source practice room for senior product manager and AI PM interviews. The site embeds 16 original practice cases with sample answers, clarifying questions, follow-ups, and links to their public sources.

## Use it

- [Desktop and automatic device detection](https://yg674-dev.github.io/open-interview-rehearsal/)
- [Mobile mode](https://yg674-dev.github.io/open-interview-rehearsal/mobile.html)
- [Single-file HTML](index.html). Download and open it to browse the question bank and reference material offline.

Desktop Chrome can capture audio from a selected browser tab when tab audio is shared. On phones, open the HTTPS site in Safari or Chrome and allow microphone access when starting a recording. When question recording ends, the browser transcribes the recorded audio, searches the embedded knowledge base, and opens the closest matching practice answer. You can also choose a saved audio file or correct the transcript and search again. The first transcription downloads a Whisper model over the network; audio is processed in the browser. Recordings are available for playback and download.

After transcription, the studio can generate a new answer from the question and relevant knowledge while showing any matching reference answer immediately. Desktop Chrome uses its built-in model where available. On compatible phones, enable the local generator first. It requires WebGPU with shader-f16 support and downloads a roughly 480 MB model on first use. If generation is unavailable, the studio can prepare a prompt to copy to an AI service of your choice. Desktop Chrome also supports model-based review. Browsing the built-in answers and using the site require no account.

## Source and license

For product design questions, the app applies the Design a Product framework in both recommended answers and feedback. It first scores behavioral segments on TAM, frequency, and spend, then scores the selected segment’s pain points on affected users, severity, and the gap in existing solutions. Each round multiplies three 1–5 scores. A framework selector lets you override automatic detection.

The app is a single HTML file with embedded question and knowledge data. Study cases are original practice examples based on linked public sources. Source material retains its original licensing. The project code and original practice materials are available under the [MIT License](LICENSE).
