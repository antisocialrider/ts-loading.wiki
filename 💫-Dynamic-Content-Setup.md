The Dynamic Content Panel (located on the top-left of the loading screen) provides live, interactive information pulled from various sources. Its visibility can be toggled via the main settings menu.

## Latest Announcements (Discord Integration)

This module displays the most recent message from a specified Discord channel, including rich embeds and correctly rendering role mentions.

### Configuration (`config.lua` excerpt)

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
```

### Discord Bot Setup Requirements

For the Discord integration to work correctly, your Discord Bot **must** meet the following criteria:

1.  **Create a Bot:** Go to the [Discord Developer Portal](https://discord.com/developers/applications), create a New Application, and then navigate to `Bot` -> `Add Bot`.

2.  **Bot Token:** Copy your `botToken` from the bot's page. **Keep this token strictly private! Do not share it.**

3.  **Privileged Gateway Intents:** Under your bot's settings in the Developer Portal, enable the **`MESSAGE CONTENT INTENT`**. This is crucial for your bot to be able to read message content and embeds. Without this, messages will appear blank.

4.  **Invite Bot to Your Server:** Invite the bot to your Discord server using its OAuth2 URL. Ensure it has the necessary permissions in the channel you're trying to fetch messages from:

    * `View Channel`

    * `Read Message History`

    * `Send Messages` (if you want the bot to also be able to send messages, though not required for this loading screen feature).

5.  **Get Channel ID:** In Discord, enable Developer Mode (User Settings -> Advanced). Right-click the desired channel and select `Copy ID`.

6.  **Get Guild ID:** Right-click your Discord server icon and select `Copy ID`.

## Rule Showcase

This module presents your server's rules in an organized, accordion-style format, allowing users to expand categories to view details.

### Configuration (`config.lua` excerpt)

```lua
Config.DynamicContent = {
    -- ...
    RuleShowcase = {
        enabled = true,
        order = 20,
        title = 'Server Rules',
        rules = {
            {
                category = "General Conduct",
                details = {
                    "Rule 1: Be respectful to all players.",
                    "Rule 2: No spamming or excessive CAPS.",
                    "Rule 3: English only in main chat."
                }
            },
            {
                category = "Roleplay Guidelines",
                details = {
                    "Rule 4: Always stay in character (IC).",
                    "Rule 5: No VDM/RDM. Value your life.",
                    "Rule 6: Combat logging is strictly forbidden."
                }
            },
            {
                category = "Vehicle & Property",
                    details = {
                    "Rule 7: No abusing vehicle physics.",
                    "Rule 8: Respect private property boundaries."
                }
            }
        }
    },
    -- ...
}
```

Customize the `category` and `details` for each rule section to fit your server's rules.

## Social Media Feeds

Connect with your community! This module displays clickable links to your various social media platforms with appropriate icons.

### Configuration (`config.lua` excerpt)

```lua
Config.DynamicContent = {
-- ...
SocialMediaFeeds = {
    enabled = true,
        order = 30,
        title = 'Connect with Us!',
        feeds = {
            { type = 'discord', url = '[https://discord.gg/yourinvite](https://discord.gg/yourinvite)', text = 'Join our Discord', icon = 'discord' },
            { type = 'twitter', url = '[https://twitter.com/yourhandle](https://twitter.com/yourhandle)', text = '@YourServer', icon = 'twitter' },
            { type = 'youtube', url = '[https://www.youtube.com/yourchannel](https://www.youtube.com/yourchannel)', text = 'Our YouTube Channel', icon = 'youtube' },
            { type = 'tiktok', url = '[https://www.tiktok.com/@yourhandle](https://www.tiktok.com/@yourhandle)', text = 'Follow us on TikTok', icon = 'tiktok' },
            { type = 'instagram', url = '[https://www.instagram.com/yourhandle](https://www.instagram.com/yourhandle)', text = 'Instagram', icon = 'instagram' },
            { type = 'twitch', url = '[https://www.twitch.tv/yourchannel](https://www.twitch.tv/yourchannel)', text = 'Watch us on Twitch', icon = 'twitch' },
            { type = 'kick', url = '[https://kick.com/yourchannel](https://kick.com/yourchannel)', text = 'Follow us on Kick', icon = 'kick' },
        }
    }
}
```

* **`type`**: A unique identifier for the platform (used internally).

* **`url`**: The full URL to your social media page/invite.

* **`text`**: The display text for the link.

* **`icon`**: A keyword (`discord`, `twitter`, `youtube`, `tiktok`, `instagram`, `twitch`, `kick`) to use the built-in SVG icon.