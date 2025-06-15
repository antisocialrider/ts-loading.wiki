## ⚙️ Configuration (`config.lua`)

The `config.lua` file is your primary point for customizing the loading screen's behavior and content.

```lua
Config = Config or {}

Config.CountRefreshTime = 30 -- in seconds. How often to refresh player count.

Config.ServerConnectingMessage = 'Welcome to ${serverName}, ${playerName}!' -- Message template for the server welcome.

-- [[ Modular Server Info Panel Configuration ]] --
-- This section configures the modules for the top-right panel.
-- Supported 'type' values: 'welcome', 'playerCount', 'discordLink', 'websiteLink', 'customText'.
Config.ServerInfoModules = {
    {
        type = 'welcome',
        enabled = true, -- Set to true to display.
        order = 10, -- Order of appearance (lower numbers first).
        panelMessageTemplate = 'Hello, %s / %s' -- %s is replaced by player and server name.
    },
    {
        type = 'playerCount',
        enabled = true,
        order = 20,
        prefix = 'Players: ' -- Optional: Custom text prefix.
    },
    {
        type = 'discordLink',
        enabled = true,
        order = 30,
        url = 'https://discord.gg/yourdiscordinvite', -- REPLACE THIS.
        text = 'Join our Discord'
    },
    {
        type = 'websiteLink',
        enabled = false,
        order = 40,
        url = 'https://www.yourserverwebsite.com', -- REPLACE THIS.
        text = 'Our Website'
    },
    {
        type = 'customText',
        enabled = true,
        order = 50,
        message = 'Thank you for joining!',
        style = 'italic' -- Optional: 'small', 'bold', 'italic'.
    },
}

-- [[ Dynamic Content Panel Configuration ]] --
-- This section configures the modules for the Dynamic Content Panel on the left side.
Config.DynamicContent = {
    guildId = 'YOUR_DISCORD_GUILD_ID_HERE', -- **REQUIRED**: Your Discord Server ID (Guild ID) for fetching roles.
    
    -- News/Announcements Feed Module
    NewsFeed = {
        enabled = true,
        order = 10,
        title = 'Latest Announcements',
        botToken = 'YOUR_DISCORD_BOT_TOKEN_HERE', -- **REQUIRED**: Replace with your Discord Bot Token.
                                                    -- Bot needs MESSAGE CONTENT INTENT enabled and read permissions.
        channelId = 'YOUR_DISCORD_CHANNEL_ID_HERE', -- **REQUIRED**: Replace with the Discord channel ID for announcements.
        messageLimit = 1, -- How many recent messages to fetch (only the most recent will be displayed).
        refreshInterval = 300000, -- How often to refresh news in milliseconds (e.g., 5 minutes = 300000). Set to 0 to disable dynamic refresh.
        messageTemplate = '📢 %s', -- Template for displaying the message. %s will be replaced by the message content.
        errorFallbackMessage = 'Could not load announcements. Check Discord config.'
    },

    -- Rule Showcase Module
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

    -- Social Media Feeds Module
    SocialMediaFeeds = {
        enabled = true,
        order = 30,
        title = 'Connect with Us!',
        feeds = {
            { type = 'discord', url = 'https://discord.gg/yourinvite', text = 'Join our Discord', icon = 'discord' },
            { type = 'twitter', url = 'https://twitter.com/yourhandle', text = '@YourServer', icon = 'twitter' },
            { type = 'youtube', url = 'https://www.youtube.com/yourchannel', text = 'Our YouTube Channel', icon = 'youtube' },
            { type = 'tiktok', url = 'https://www.tiktok.com/@yourhandle', text = 'Follow us on TikTok', icon = 'tiktok' },
            { type = 'instagram', url = 'https://www.instagram.com/yourhandle', text = 'Instagram', icon = 'instagram' },
            { type = 'twitch', url = 'https://www.twitch.tv/yourchannel', text = 'Watch us on Twitch', icon = 'twitch' },
            { type = 'kick', url = 'https://kick.com/yourchannel', text = 'Follow us on Kick', icon = 'kick' },
        }
    }
}
```