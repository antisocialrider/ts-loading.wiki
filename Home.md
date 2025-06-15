# TS-Loading - A Feature-Rich FiveM Loading Screen

TS-Loading is a highly customizable and interactive loading screen resource for FiveM, designed to enhance the player's waiting experience. It features dynamic audio visualization, themeable UI, customizable information panels, and integrates with external services like Discord for a live content experience.

---

## 📖 Table of Contents

* [Configuration](https://github.com/antisocialrider/ts-loading/wiki/%E2%9A%99%EF%B8%8F-Configuration)
* [Customization](https://github.com/antisocialrider/ts-loading/wiki/%F0%9F%8E%A8-Customization)
* [Dynamic Content Setup](https://github.com/antisocialrider/ts-loading/wiki/%F0%9F%92%AB-Dynamic-Content-Setup)
* [Installation](https://github.com/antisocialrider/ts-loading/wiki/%F0%9F%9A%80-Installation)
* [Troubleshooting](https://github.com/antisocialrider/ts-loading/wiki/%F0%9F%9B%A0%EF%B8%8F-Troubleshooting)

---

## ✨ Features

* **Dynamic Audio Visualizer:** Experience real-time audio reactions with multiple visualizer styles.
    * **Visual Styles:** Choose from pre-defined visualizers such as `Bars`, `Ember`, `Circular`, and `Pulse`.
* **Theme & Styling System:** Fully customizable color palettes that affect both the UI and the visualizer itself.
    * **Built-in Themes:** Comes with `Black & White` (default), `Ember`, `Sunset Glow`, `Forest Night`, `Cyber`, `Retro Wave`, `Minimalist Gray`, `High Contrast`, `Vibrant Pop`, and `Earthy Dawn`.
    * **CSS Variables:** Easily adjust UI and visualizer colors through CSS variables defined by the active theme.
* **Background Options:** Set static background images or use dynamic theme colors that pulsate with the audio's bass.
* **File-Based Audio Playback:** Enjoy background music while loading.
    * **Custom Audio Files:** Configure your own `.mp3` files to play from a pre-defined list.
    * **Playback Controls:** Play, pause, skip forward/backward tracks, and adjust volume using intuitive on-screen controls.
    * **Equalizer (EQ):** Fine-tune the audio experience with a 5-band equalizer (Bass, Low-Mid, Mid, High-Mid, Treble) and a reset option.
* **Loading Progress Display:** Keep players informed with a dynamic loading status text and a progress bar that animates to show loading progress.
* **Customizable Server Info Panel:** A dedicated panel (top-right) to display essential server information.
    * **Togglable Visibility:** Easily hide or show the panel via a checkbox in the settings menu.
    * **Modular Content:** Configure various module types:
        * `Welcome` message (shows player/server name).
        * `Player Count` (displays current online players).
        * `Discord Link` (clickable link with icon).
        * `Website Link` (clickable link with icon).
        * `Custom Text` (for custom announcements or messages).
* **Dynamic Content Panel:** A versatile panel (top-left) for engaging content.
    * **Togglable Visibility:** Hide or show the panel via a checkbox in the settings menu, with state saving.
    * **Integrated Modules:**
        * **Latest Announcements (Discord Integration):** Pulls the most recent message directly from a configured Discord channel, displaying full message content, rich embeds, and correctly rendering role mentions (`@RoleName`) with their colors.
        * **Rule Showcase:** Presents server rules in an organized, accordion-style format, categorizing rules for easy readability.
        * **Social Media Feeds:** Displays clickable links to your various social media platforms (Discord, Twitter, YouTube, TikTok, Instagram, Twitch, Kick) with appropriate icons.
* **External Shutdown:** Supports external control for shutting down the loading screen.
