# Installation

**English** | [Português](Instalação-PT)

## Requirements

- **Paper** server (developed and tested on Paper 26.3; `api-version: '1.21'`)
- **Java 25**
- No hard dependencies. **Optional:** GriefPrevention (claim protection), CoreProtect (block history), OpenRouter API key (only for custom AI builds)

## Step-by-step setup

1. Put `AIBuilder-1.0.0.jar` in the server's `plugins/` folder.
2. Start Paper. The plugin creates `plugins/AIBuilder/` (with `config.yml`, `languages/`, `prebuilts/`, and the in-game doc kit).
3. Configure (optional): edit `plugins/AIBuilder/config.yml`. Set `language: EN` or `PT`, then run `/builder reload`.
4. For custom AI builds, add your OpenRouter key (see below).

## AI custom builds (OpenRouter)

Edit `plugins/AIBuilder/config.yml` on your server:

```yaml
api-key: YOUR_O..._KEY      # keep private; costs apply per request (billed by OpenRouter)
model: deepseek/deepseek-v4-flash-0731
```

Then run `/builder reload` and talk to the builder in chat:

```text
/builder spawn
/builder alfred zone set1
/builder alfred zone set2
@alfred build a small stone cottage with a garden
/builder alfred yes
```

Without a key, AI chat explains how to configure one; built-in models and all other non-AI tools keep working. The `model` value is the provider's model identifier — set the exact ID available to your account. Parental controls (`parental.allowed-hours`, `parental.daily-limit`) apply only to AI requests.

## Updating

For a running Paper server, place the update JAR in the configured `plugins/update/` folder using the active JAR's filename. Paper activates it on the next normal restart. Keep one active AIBuilder JAR. Back up the current JAR, configuration, and customized language files before updating.

## Languages

`language: EN` or `language: PT` controls all plugin menus, builder submenus, chat, tooltips, confirmation buttons, native dialogs, and progress labels. On first startup the plugin creates `plugins/AIBuilder/languages/en.yml` and `pt.yml`. Edit the UTF-8 values and run `/builder reload`; preserve numbered arguments such as `{0}`. Updates add missing keys without replacing custom values. Invalid files or placeholders use bundled defaults and log a diagnostic. English command syntax is independent of translated labels; project/model IDs and player names remain data.
