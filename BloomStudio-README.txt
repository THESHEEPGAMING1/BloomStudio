Bloom Studio — Local Create & FL Studio Export
==============================================

BloomStudio.exe is a standalone Windows app built from your offline Bloom page.
It has no network access, no telemetry, no email gate, and no external links.

Look and feel
-------------
- Opens directly in Bloom's Create section (Explore/upsells removed).
- The "MIDI + Synth Pack ($15)" and "Plugin: Bloom VST3/AU ($29)" purchase
  pills are replaced by a welcome badge:
  "Thank you for your purchase! We're glad you're here as part of the Bloom team."
- Export buttons are styled to match Bloom (green accent, violet sample chip,
  icons, hover lift) and adapt to both themes.
- Automatically follows Windows light/dark mode (AppsUseLightTheme), including
  live changes while the app is open. The window title bar matches too.

Exporting for FL Studio
-----------------------
The FL STUDIO EXPORT bar sits above the Create workspace. It shows the
currently selected Sample / Timbre (Supersaw, Strings, Organ, Glass) from
Bloom's timbre pills.

  Export Chords + Sample -> Folder   writes everything for the current preset
  Chords (.mid + .txt)               writes only the chord files
  Sample (.wav)                      writes only the rendered audio
  Choose Folder                      picks the parent output folder once
  Open Folder                        opens the most recent export folder

The first export asks for a parent folder. Each export then creates its own
subfolder named after the preset:

  <Parent>\<Preset Name>\
      <preset>.mid                 chord notes, 120 BPM, FL Studio importable
      <preset>-keys.txt            keys (A-G), note names, MIDI numbers, bars,
                                   hold/glide times, and the timbre used
      <preset>-<timbre>.wav        44.1 kHz 16-bit stereo render of the exact
                                   Bloom sound for that timbre, with glides
      <preset>-info.txt            summary: preset, sample/timbre, tempo,
                                   duration, file list, chord progression

In FL Studio: drag the .wav into the Playlist; import the .mid via Channel
rack -> File -> Import MIDI (or drag it onto the Channel rack). Standard MIDI
cannot encode Bloom's pitch glides, so the .wav is the exact sound.

Technical notes
---------------
- Single-file .exe (~2.2 MB) using the WebView2 runtime already installed on
  Windows 11. It extracts its bundled HTML and WebView2Loader.dll to
  %TEMP%\BloomStudio_<id> on launch; your chosen parent folder is remembered
  in that directory (lastfolder.txt).
- Navigation is restricted to file:/data:/blob:/about: URIs only.
- To move the app, copy BloomStudio.exe anywhere. No installer or registry
  entries are required.
