# Installation

The plugin requires

<details>

<summary>Connection to <strong>MySQL/MariaDB</strong> database, only one table is managed.</summary>

```yml
database:
  url: ""
  name: ""
  username: ""
  password: ""
  webhook-table: "discord_webhook"
```

</details>
<details>

<summary>DiscordSRV plugin <strong>v1.29.0</strong></summary>

> *https://github.com/DiscordSRV/DiscordSRV* \
> *https://modrinth.com/plugin/discordsrv* \
> *https://www.spigotmc.org/resources/discordsrv.18494/*

</details>
<details>
<summary>A connector plugin that uses the <strong>API module</strong></summary>

> Developing guide is yet to be writted, for now please refer to the main implementation on our fork of Plot-System.
 

<h2>Plot-System Legacy V4.2.X</h2>

Branch: https://github.com/ASEAN-Build-The-Earth/Plot-System/tree/legacy/4.2.X \
Release: https://github.com/ASEAN-Build-The-Earth/Plot-System/releases/tag/v4.2.1

<h2>Plot-System V5</h2>

Branch: https://github.com/ASEAN-Build-The-Earth/Plot-System \
Release: *ETA*

</details>

> [!NOTE]
> Although this plugin is fully dependent from the main Plot-System plugin, it is entirely built on top of its event system. \
> The plugin MIGHT be merge to Plot-System but that will probably be a new branch for it.

## Plugin Setup

After installing the plugin and successfully connected to DiscordSRV, \
a slash command will be added to the main guild configured by DiscordSRV.

<a name="setup-help"></a>
**`/`setup help**

Check error and warnings if the plugin is ready

<a name="setup-webhook-channel"></a>
**`/`setup webhook** `channel` `name`

Setup the main webhook to track plot status in a forum channel

<a name="setup-showcase-channel"></a>
**`/`setup showcase** `channel` `name`

Setup the webhook to showcase plot in a forum channel

---

# Configuration

Discord webhook is required to be configured to manage a forum channel that will be used as the system's tracker. \
Required webhook can be created by running the interactive subcommand provided via `/setup`

> [!CAUTION]
> **Do not create discord webhook by yourself**, the discord bot has to own the webhook \
> in order for it to manage interactive message components.

## [/setup webhook](#setup-webhook-channel)
Run this command with a discord forum channel and provide the webhook's name.

### Forum Channel

The channel required a configured tags as provided by `config.yml`

```yml
# Values must match the exact name of the tag in discord or a snowflake ID
# Ex. "finished", "1361310076308033616"
available-tag:
  on-going: "on-going"
  finished: "finished"
  rejected: "rejected"
  approved: "approved"
  archived: "archived"
  abandoned: "abandoned"

# Accent color for each status
# Supported HEX only
embed-color:
  on-going: "#808080" # Gray
  finished: "#fdcb58" # Yellow
  rejected: "#dd2e44" # Red
  approved: "#78b159" # Green
  archived: "#55acee" # Blue
  abandoned: "#aa8ed6" # Purple
```

## [/setup showcase](#setup-showcase-channel)
This is an optional webhook which can be run to config a forum channel to showcase finished plot.

## Notifications

The plugin provide 2 type of notification system. \
To config it, please take a look at your plugin's `config.yml`

### System notifications

This is a single channel notification that will notify everything about the plugin.

```yml
# ========================
# System Notification Settings
# ========================
system-notification:
  # ========================
  # Notification Channel
  # This must be set (as a valid channel ID) to enable the notification system.
  # ========================
  channel-id: ""
```

### Plot notifications

These notification is send via the main webhook in each plot's tracking thread. \
All enabled notification will mention the plot's owner for each respective info.

```yml
# ========================
# Plot notification settings
# All the notification will ping the owner in notified plot
# Disable what is not preferred
# ========================
plot-notification:
  on-plot-created: false
  on-plot-submitted: true
  on-plot-reviewed: true
  on-plot-approved: false
  on-plot-rejected: false
  on-undo-review: true
  on-undo-submit: true
  on-plot-showcased: true
  on-plot-abandoned: false
  on-plot-inactivity: true
```

---

To check if everything is working correctly aftenamer the configurations.
1. Restart the server
2. [`/setup help`](#setup-help) in your discord server