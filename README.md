# Kindle Wallpaper Converter

Resize photos and illustrations to PNGs that fit your Kindle's screen. Presets cover Paperwhite, Basic, Oasis, Voyage, Colorsoft, Scribe, and older Kindles including the Keyboard and DX. The converter runs offline in your browser and keeps images on your device.

1. [Download `index.html`](https://raw.githubusercontent.com/Kareemss/kindle-wallpaper-converter/main/index.html) and open the saved file in a modern browser.
2. Choose your **Kindle model**. If it isn't listed, choose **Custom dimensions** and enter the screen's width and height in pixels (up to 4096 per side).
3. Choose an image. Use **Fill screen** to crop and adjust its position, or **Keep the whole image** to add white margins.
4. Choose **Grayscale** for photos, **16 shades of gray** for a reduced palette, or **Pure black and white** for line art. Adjust the slider to taste.
5. Click **Download Kindle PNG**. The PNG uses the dimensions shown below the preview. Copy it to the folder selected in KOReader's screensaver settings.

You can also clone this repository and open `index.html` directly. No build, server, or dependencies are required.

The presets use the dimensions KOReader can draw to. For example, the 12th-generation Paperwhite uses [1272 × 1696](https://github.com/koreader/koreader/issues/14436), and the 7-inch Colorsoft reports [the same framebuffer size](https://github.com/koreader/koreader/issues/14135).
