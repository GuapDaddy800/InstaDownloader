# InstaDownloader

An open-source Chrome extension for downloading authorised Instagram photos, videos, reels, stories, highlights and carousel media. Runs locally using your existing browser session. No Python, FFmpeg or external server required.

## Features
- Download buttons beside post controls.
- Separate current-slide and entire-carousel downloads.
- Story and Highlight download button.
- Original media URLs when available; real-time video recording fallback when unavailable.
- Download subfolders, username organisation and duplicate prevention.

## Installation
1. Download and extract the source ZIP (or clone this repository).
2. Open `chrome://extensions` and enable Developer mode.
3. Select **Load unpacked** and choose the folder containing `manifest.json`.
4. Refresh Instagram.

## Browser compatibility
Version 1.2.5 was tested by the project owner in Chrome and Vivaldi. Chrome is recommended: video Highlights were reported to download immediately in MP4 format. Vivaldi may require real-time recording and produce WebM instead. Other Chromium browsers have not been verified.

## Usage and limitations
Click the download icon on a post, reel, story or Highlight. For carousels, use the separate button to download all items. Configure folders and duplicate handling using the toolbar popup. Custom folders are relative to the browser download directory; enable Ask where to save for other locations.

If an original video URL is unavailable, the Highlight recording fallback may ask for confirmation. Keep the Highlight open while recording. Native MP4 encoding is preferred, with WebM as a compatibility fallback. Recording may reduce quality and audio capture depends on the browser. Recorded files use the browser default download location. Instagram interface changes, expired media URLs and missing metadata may prevent downloads. Only save content you are authorised to save. No password collection or access bypass. This is an unofficial extension, not affiliated with Instagram or Meta.

## Licence
MIT — see [LICENSE](LICENSE). Inspired by [Instaloader](https://github.com/instaloader/instaloader), independently implemented in JavaScript.
