<p align="center"><img src="screenshots/banner.png" alt="FormatFactory, a video, audio and image converter"></p>

# FormatFactory: video, audio and image converter for Linux

FormatFactory converts video, sound and pictures on the Linux desktop. Drop files or a whole folder, choose what
they should become, and press Convert. Every choice stands beside your files, and the small jobs around them
(trim, join, compress, GIF, subtitles and many more) have a page of their own.

<p align="center">
  <a href="https://snapcraft.io/formatfactory"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://flathub.org/apps/com.ktechpit.formatfactory"><img src="screenshots/badges/flathub.png" alt="Get it on Flathub" height="56"></a>
  <a href="https://github.com/keshavbhatt/formatfactory-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
</p>

<!-- screenshots:lead:begin -->
![Convert video, sound and pictures](screenshots/store/01-convert.png)

<p align="center">Every file and every choice in one window: format, quality or size, and where it goes.</p>
<!-- screenshots:lead:end -->

## Install

```sh
sudo snap install formatfactory
```

or

```sh
flatpak install flathub com.ktechpit.formatfactory
```

Start it from the applications menu, or run `formatfactory`. To convert files on a USB drive with the snap, allow it
once: `sudo snap connect formatfactory:removable-media`.

### AppImage

For a distribution without snap or Flatpak, download `formatfactory-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/formatfactory-packaging/releases/latest), then:

```sh
chmod +x formatfactory-*-x86_64.AppImage
./formatfactory-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update itself: download the
new file when a release appears.

## Features

- **Video converter:** MP4, MKV, WebM, MOV, AVI and more, in H.264, H.265, AV1 and VP9, with more than 120 ready presets
  for phones, TVs, consoles and websites.
- **Audio converter:** MP3, M4A, FLAC, WAV, OGG, Opus and more, also straight from a video.
- **Image converter:** JPEG, PNG, WebP, AVIF, TIFF, and HEIC photos from phones, with their date and place.
- **Make files smaller:** by quality or to a size you name, and see 10 seconds of the result first.
- **Edit:** trim, crop, rotate, speed, light and colour, sound, subtitles, logo.
- **Tools:** join, split, GIF, skip the silences, steady, blur an area, side by side, slideshow, contact sheet, clean up
  the sound, check files, remove private details.
- **Many files at once:** whole folders, with the time left, pause and resume.
- **Yours alone:** files stay on your computer, and originals are never replaced.

<!-- screenshots:begin -->
| | |
|---|---|
| ![A tool for every small job](screenshots/store/02-tools.png)<br>Tools for one job at a time, with only the choices each one needs. | ![Trim with the picture in view](screenshots/store/03-trim.png)<br>Trim exactly to the frame, or at the nearest clean point without any loss. |
| ![Cut the pauses out of any video](screenshots/store/04-silences.png)<br>Skip the silences: pauses are found, and cut out or played faster. | ![See what each file became](screenshots/store/05-finished.png)<br>The results, each with its old and its new size. |
| ![Light and colour, before and after](screenshots/store/06-light.png)<br>Light and colour in the editor, here in the light theme. | |
<!-- screenshots:end -->

## Help

Questions and problems: [issues](https://github.com/keshavbhatt/formatfactory-packaging/issues) or the
[contact page](https://ktechpit.com/USS/public/contact.php). What changed: [CHANGELOG](CHANGELOG.md).

## Licence

FormatFactory is proprietary software, see [LICENSE](LICENSE).
