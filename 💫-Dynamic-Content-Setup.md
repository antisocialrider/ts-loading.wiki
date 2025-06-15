# Dynamic Content Setup

The Dynamic Content Panel (located on the top-left of the loading screen) provides live, interactive information pulled from various sources. Its visibility can be toggled via the main settings menu.

## Latest Announcements (Discord Integration)

This module displays the most recent message from a specified Discord channel, including rich embeds and correctly rendering role mentions.

### Configuration (`config.lua` excerpt)

To enable and configure the Discord Announcements, update the `Config.DynamicContent.NewsFeed` section in your `config.lua`:

```lua
Config.DynamicContent = {
    guildId = 'YOUR_DISCORD_GUILD_ID_HERE', -- **REQUIRED**: Your Discord Server ID (Guild ID).
    -- ...
    NewsFeed = {
        enabled = true,
        order = 10,
        title = 'Latest Announcements',
        botToken = 'YOUR_DISCORD_BOT_TOKEN_HERE', -- **REQUIRED**: Replace with your Discord Bot Token.
        channelId = 'YOUR_DISCORD_CHANNEL_ID_HERE', -- **REQUIRED**: Replace with the Discord channel ID.
        messageLimit = 1,
        refreshInterval = 300000,
        messageTemplate = '📢 %s',
        errorFallbackMessage = 'Could not load announcements. Check Discord config.'
    },
    -- ...
}