* **Panels (Server Info, Dynamic Content) are blank:**
    * Ensure their respective `enabled` flags are set to `true` in `config.lua`.
    * Verify that `window.nuiHandoverData.config.serverInfoModules` and `window.nuiHandoverData.config.dynamicContentModules` are correctly populated and handed over from `server.lua`.
* **Discord News/Embeds/Role Tags not showing:**
    * **`config.lua`:** Double-check `NewsFeed.enabled = true`, `botToken`, `channelId`, and `guildId` are correctly filled out and match your Discord setup.
    * **Discord Bot:** Ensure your bot is in your Discord server, has read permissions for the specified channel, and has the `MESSAGE CONTENT INTENT` enabled in its Developer Portal settings.
    * **Server Restart:** Always restart your FiveM resource after making `config.lua` or `server.lua` changes.
    * Check `server.lua` console for any `^1[TS Loading]^7` errors related to Discord API requests.
* **Audio autoplay blocked:** Browsers often block autoplay. The loading screen has a fallback that prompts the user to click to start music if blocked.
* **Social Media Feeds are blank/show "coming soon":**
    * Ensure `SocialMediaFeeds.enabled = true` in `config.lua`.
    * Verify the `feeds` array in `config.lua` is not empty and contains valid objects with `url`, `text`, and `icon` properties.
