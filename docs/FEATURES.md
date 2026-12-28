# What the app can save

[Project overview](../README.md) · [Known limitations](ROADMAP.md)

| Source | Options for compatible public posts |
| --- | --- |
| YouTube and Shorts | MP4 video or MP3 audio, with language selection when available |
| Instagram | Video, audio from supported videos, single photos and individual images from supported photo carousels |
| X | Video, audio from supported clips and individual photos |

The app analyzes one shared link at a time. A recognized domain alone cannot tell the app whether the post is accessible or which formats it contains. The app respects sign-in requirements and DRM restrictions.

## Before saving

- **Calidad preferida** sets a preference among available formats. A higher resolution depends on the source.
- **Tamaño estimado** changes with resolution, audio language or MP3 quality. When size data is missing, the app may estimate from bitrate and duration or omit the estimate.
- **Descargado** appears when a matching local file is still accessible. A new copy requires confirmation. MP4, MP3 and individual images are tracked separately.

## During and after a transfer

A notification provides a stop action. The app checks available space during processing and reserves 100% for a completed save. With gallery saving enabled, videos appear under `Movies/Fer Feroz`.

The interface supports light and dark themes. Remembered preferences exclude the shared URL. The separate duplicate check uses a local fingerprint and the saved file's Android content URI. Moving the file or clearing app data can prevent a match.
