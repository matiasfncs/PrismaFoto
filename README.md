# PrismaFoto
A Swedish-language photo editor that runs entirely in your browser. No uploads, dependencies or build step.

Open index.html in a modern browser. Try the illustrated demo or choose **Öppna bild** to import a local image. Adjust brightness, contrast, saturation and warmth, select a preset, rotate or mirror. **Återställ** resets edits. **Spara PNG** exports at original resolution with the selected orientation.

Supports browser-decodable still images up to 16 megapixels and 8192 pixels per side. Large exports may require substantial memory on phones. Preview is scaled to 1100 pixels. Metadata is not preserved.

## Contributing
Open a pull request describing the change and browser tested. Check that rotating the demo once exports a 900 × 1200 PNG, reset restores the original colors and orientation, and local JPG import works offline.

MIT licensed. See LICENSE.
