Bloom — Local Offline Copy
==========================

Open index.html directly in any modern browser (double-click it). No internet
connection, local web server, or install is required.

Everything the page uses is embedded inside index.html:
  - Layout CSS and Google Fonts (woff2)
  - All images, icons, and preview audio
  - The complete Bloom visualizer / synth / MIDI export JavaScript and its modules
  - The 9 preset categories and all presets

What was removed / disabled for local-only operation:
  - Google Fonts remote CSS, preconnects, and all external URLs
  - Fathom analytics, PostHog (including beacon captures), Facebook Pixel
  - All /api/* signup, checkout, and download endpoints (fetch stubbed locally)
  - External links, sponsor slots, and site navigation (neutralized to #)
  - Site metadata / OG URLs / JSON-LD that point to bpmcalc.com

FL Studio exports (in the toolbar next to "Copy Link" / "Export 9:16"):
  - FL Studio .WAV : offline-renders the current preset and selected timbre
    (Supersaw, Strings, Organ, Glass) to a 44.1 kHz 16-bit stereo WAV,
    including the pitch glides and reverb tail. Drag it into the Playlist.
  - Chords .MID   : downloads the chord MIDI directly (120 BPM). "Use in DAW"
    also downloads this directly with no email gate. Import via Channel rack
    > File > Import MIDI, or drag onto the Channel rack.
  - Keys .TXT     : lists every stage's note names, keys (A-G), MIDI numbers,
    bar/second positions, hold and glide times, and FL Studio import notes.
    Standard MIDI cannot encode the pitch glides; the .WAV preserves them.

Verified in Chromium with the DevTools network log: zero external requests;
only the local file document and inline data: URIs load. Playback, presets,
timbre switching, WAV/MIDI/keys export all work offline.

Helper files in this folder (page.html, _astro/, fonts/, audio/, images/,
sponsors/, favicon.*, logo.png, apple-touch-icon.png) are the raw downloaded
source assets used to build index.html; they are not loaded by index.html.
