# Tahoe Board

<p align="center">
  <img src="docs/logo.png" width="160" alt="Tahoe Board logo">
</p>

> The iOS keyboard look, finally on Android.

<p align="center">
  <a href="https://github.com/Coopsec161/TahoeBoard/releases"><img src="https://img.shields.io/github/v/release/Coopsec161/TahoeBoard?style=flat-square" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-3fb2f0?style=flat-square" alt="License"></a>
  <a href="https://keyboard.futo.tech"><img src="https://img.shields.io/badge/Requires-FUTO%20Keyboard%20v0.1.30%2B-8ab4f8?style=flat-square" alt="FUTO Keyboard"></a>
</p>

**Tahoe Board** is a custom theme for [FUTO Keyboard](https://keyboard.futo.tech) that brings the Apple "Tahoe" aesthetic to Android. It started with a simple frustration: there was no keyboard that truly captured the iOS look, so I built one myself using FUTO's theme tools.

FUTO Keyboard is a free, open-source, privacy-first keyboard for Android. Tahoe Board pushes its theming system to recreate the clean Apple look: iOS-style colors, key styling and custom-drawn key icons.

## Screenshots

![Tahoe Board in use](screenshots/Screenshot_20261130-142342.png)

## Installation

**Requirements:** [FUTO Keyboard](https://keyboard.futo.tech) v0.1.30 or newer (the version that introduced ZIP theme loading).

1. Download `TahoeBoardTheme.zip` from this repository (click the file, then the download icon).
2. Open FUTO Keyboard settings: long-press the comma key on the keyboard, or open the FUTO Keyboard app from your launcher.
3. Go to **Themes** and tap the **+** button.
4. Tap **Load ZIP Theme**.
5. Pick the ZIP you downloaded. **Tahoe Board** now appears in your theme list: tap it to apply.

## Custom icons

Tahoe Board ships with hand-crafted, iOS-style icons for the keys that support icon replacement: the emoji picker, shift, return/enter, backspace, globe (language switch) and microphone. They were drawn from scratch as smooth, transparent PNGs sized for FUTO Keyboard's icon slots (360 x 360 px). The source files live in [`assets/icons/`](assets/icons/).

## Inspiration

The reference look that inspired the theme:

![The reference that inspired Tahoe Board](docs/reference.jpg)

## Repository structure

```
TahoeBoardTheme.zip      The theme, ready to import into FUTO Keyboard
assets/icons/            Custom 360 px key icons (transparent PNG)
docs/logo.png            Project logo (shown at the top of this README)
docs/reference.jpg       The reference look that inspired the theme
docs/social-banner.png   Link preview / social media banner
screenshots/             Screenshots of the theme in use
LICENSE                  CC BY-NC-SA 4.0 license text
```

## Making changes

The theme was built with FUTO's theme maker. Want to tweak it?

- FUTO's advanced [Theme Editor](https://keyboard.futo.tech/theme-editor/) lets you edit colors, icons, fonts and key shapes in the browser.
- The [advanced theming docs](https://docs.keyboard.futo.tech/theme/advanced) explain the `theme.txt` format and options.

Pull requests and ideas are welcome.

## License

This project is released under the [CC BY-NC-SA 4.0 License](LICENSE). In short: you are free to share and adapt Tahoe Board for **non-commercial** purposes, as long as you give credit and release adaptations under the same license. Selling it, or versions of it, is not permitted.

Apple, iOS and related marks are trademarks of Apple Inc. This is an independent fan-made theme, not affiliated with or endorsed by Apple. FUTO Keyboard is a product of FUTO; this theme is also unofficial.
