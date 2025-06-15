Beyond `config.lua`, you can further customize the loading screen by modifying files within the `screen/` directory:

* **`screen/manifest.json`**:
    * Defines the available visualizers, themes, background images, and audio files.
    * Sets the default active visual, theme, background, and audio track on first load.
* **`screen/visuals/`**: Add your own custom visualizer JavaScript files here.
* **`screen/colouring/`**: Add new theme palettes here. Follow the existing structure.
* **`screen/images/`**: Add new `.png` background images.
* **`screen/audio/`**: Add new `.mp3` audio files for playback.
* **`screen/style.css`**: Adjust general layout, fonts, and finer details. It heavily utilizes CSS variables (`var(--ui-...)`) defined by your active theme.
