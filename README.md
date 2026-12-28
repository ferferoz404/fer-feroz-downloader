# FER FEROZ // DOWNLOADER

[Leer en español](README.es.md) · [Features](docs/FEATURES.md) · [Architecture](docs/ARCHITECTURE.md) · [Roadmap](docs/ROADMAP.md) · [Changelog](CHANGELOG.md)

![Fer Feroz Downloader Android Edition, showing the Spanish interface and pink progress dial](assets/banner.webp)

**Personal Android project · v1.0.0 · Android 10+ · ARM64 · Spanish UI**

I built Fer Feroz Downloader to save public media I have permission to download. I can share a link from Instagram, YouTube or X, preview the available media and choose what to keep on my phone.

This repository documents the project. The source code and APK remain private.

## Two themes, one workflow

| Downloading a video | Ready to analyze a link |
|:---:|:---:|
| <img src="assets/screenshots/dark.png" width="255" alt="Dark theme showing the first of two YouTube tracks at 50 percent"> | <img src="assets/screenshots/light.png" width="255" alt="Light theme with a link field, MP4 and preferred quality controls"> |

*Screenshots from development builds on an OPPO Reno6 Lite. The cover is a product illustration.*

1. Share a supported link through Android or tap **Pegar** to paste one.
2. Tap **Analizar** to see a preview, available formats and an estimated size when the source provides enough information.
3. Choose MP4, MP3 or an individual photo where available. Tap **Descargar** to save it or **Detener** to cancel an active transfer.

## When “best quality” chose the wrong voice

One Spanish YouTube Short looked perfect in my gallery. When I turned up the volume, I heard an English dub. It had a higher bitrate than the original recording.

I changed the selection order to prefer the original track when the source identifies it. If the source offers multiple languages, I can choose one before downloading. That decision now applies to both MP4 and MP3.

## Engineering notes

I used Kotlin and Jetpack Compose for the app, with assistance from OpenAI Codex during development and debugging. A foreground service manages transfers. The phone runs yt-dlp and FFmpeg locally and saves completed files through Android MediaStore.

The app connects to the source platforms and their media hosts. It has no ads or app analytics. Supported formats vary by post. Some Instagram photo links still fail analysis. See the [known limitations](docs/ROADMAP.md) for details.

---

**Fernando Miranda Medina · Fer Feroz**  
[GitHub](https://github.com/ferferoz404) · [X](https://x.com/fer_feroz_404) · [Telegram](https://t.me/ferferoz404)
