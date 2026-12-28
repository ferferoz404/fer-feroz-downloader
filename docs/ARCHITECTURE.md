# From a shared link to a saved file

[Project overview](../README.md) · [Features](FEATURES.md)

## Input and UI state

Android delivers shared text to MainActivity through ACTION_SEND. The same activity handles new links while the screen is open. StartViewModel exposes state through StateFlow. Compose renders the preview, available choices and progress. Changing the link cancels outstanding analysis.

## Analysis

The app checks the host when resolving Instagram share links. It reads metadata before downloading video, keeps media descriptors in memory and limits concurrent preview requests. Supported photo posts have an image selection path separate from video processing.

## Transfer and conversion

DownloadService runs a single foreground transfer. The app uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/) for extraction and processing. For separate YouTube tracks, the app can download audio and video concurrently and switch to sequential transfers under memory pressure. Progress uses track sizes when known.

## Storage and recovery

The app stages files in private storage. MediaStore keeps the destination pending until the write completes. If the process exits during a save, the app checks its recorded pending entry and temporary files on the next launch. This lets it clean up unfinished work while preserving completed downloads.

## Device testing

Development tests on an OPPO Reno6 Lite covered link sharing, previews, original audio selection, cancellation and recovery after a forced close. The private build targets ARM64 devices running Android 10 or later. Device coverage remains limited.
