# Sunny - Romantic 3D Memory Experience

A two-page browser experience for turning photos or MP4 videos into a romantic 3D memory with background music and WhatsApp replies.

## Pages

- `index.html` - Upload page
  - Select one or multiple photos.
  - Drag and drop files.
  - Preview selected photos.
  - Upload an MP4 video.
  - Open the display page.
- `display.html` - Display page
  - Romantic 3D photo animation.
  - Photo slideshow.
  - MP4 preview.
  - Background music.
  - Video recording/download.
  - Quick replies and custom text replies through WhatsApp.
- `l.html` - Legacy redirect page.

## Run Locally

Use a local web server so browser storage and page navigation work reliably.

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000/index.html
```

## Music

The display page currently expects:

```text
loveaudio.mp3
```

Place your music file in the same folder as `display.html`, or update the `<audio>` source in `display.html`:

```html
<audio id="music" src="loveaudio.mp3" loop preload="auto" hidden></audio>
```

The existing `I-love-you.mp3` file can also be used by changing `loveaudio.mp3` to `I-love-you.mp3`.

## WhatsApp Reply

Replies open WhatsApp for:

```text
+91 1234567890
```

The number is configured in `display.html` in the `wa.me` URL.

## Browser Support

For the full 3D experience, use a recent version of Chrome, Edge, Firefox, or Safari. Older browsers use a simpler photo preview where supported.

## Files

- `index.html` - Upload and preview interface.
- `display.html` - 3D display, music, recording, and replies.
- `I-love-you.mp3` - Existing music file.
- `Hack any.mp4` - Existing MP4 sample.
- `l.html` - Legacy redirect.
