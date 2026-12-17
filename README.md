<p align="center"><img src="docs/icon.svg" width="60" alt=""></p>
<h1 align="center">ShotSafe</h1>
<p align="center">Hide private details in a screenshot before you share it. Your image stays in your browser.</p>
<p align="center"><strong><a href="https://xyunlabs.github.io/ShotSafe/">Open ShotSafe</a></strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="CHANGELOG.md">What's new</a></p>

| Before | After · Safe mode |
| :--- | :--- |
| ![Sample contact with a fictional email and phone number](docs/before.png) | ![Export with both contact details covered in black](docs/after.png) |

## Try it with the sample

1. [Open ShotSafe](https://xyunlabs.github.io/ShotSafe/) and select **Try a sample image**. You can also paste, drop or choose a PNG, JPEG or WebP file.
2. Leave **Safe mode** on. Drag a box around the email, then another around the phone number. Leave a little space on every side. Use **Undo** if you miss an edge.
3. Choose **Review & export**. Look for repeated details and QR codes, then select **Download PNG**. Open the saved file and check it before sharing.

![ShotSafe editor showing two masks and the review button](docs/editor.png)

## What the masks do

**Safe mode is on for each new image.** The exported PNG contains opaque black pixels where you drew the boxes. The editor keeps the original available for undo until you clear the image or reload.

With Safe mode off, you can blur or pixelate areas. Text may still be readable. Turn Safe mode back on to convert all masks to black, including those in the redo history. Turning it off again won't restore the old effects.

**You choose what to cover.** The export reminder cannot spot a missed phone number, reflection or notification.

## Privacy and local use

- ShotSafe processes images locally. It has no upload step, analytics scripts or account requirement. It saves only the language preference in browser storage. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) logs visitors' IP addresses for security.
- **Remove masks** reveals the original image. **Clear image** removes the image and history from the editor. Your original file, clipboard and downloads are unaffected.
- To work offline, [save the raw HTML file](https://raw.githubusercontent.com/xyunlabs/ShotSafe/main/index.html) as `index.html` and open it in a modern browser. The [source](index.html) fits in one file. No build or server is required.
- Images must be at most 16 million pixels total and 8,192 pixels on either side. Export keeps the original pixel dimensions. Split very long screenshots into sections first.

## What's next

Ideas under consideration include zoom and pan for long screenshots, adjustable masks and on-device text detection. These features aren't in v1.1.1.

[Report a problem](https://github.com/xyunlabs/ShotSafe/issues) with your browser, device and steps to reproduce it. Use the built-in sample or fictional data for screenshots.

[MIT license](LICENSE) · [Xyun Labs](https://github.com/xyunlabs)
