# Configuration

> Complete guide to configuring ClothesPlus for your server.

---

## Config File Location

All configuration files are located in: `plugins/ClothesPlus/`

| File | Purpose |
|------|---------|
| `config.yml` | Main plugin settings |
| `creator.yml` | Character creator settings |
| `guis.yml` | GUI customization |
| `mclicense` | Your license key |

---

## Main Configuration (config.yml)

### Messages & Sounds

```yaml
# Enable/disable plugin chat messages
enable-messages: false

# Enable/disable sound effects
sound: true
```

---

### Accessories Limit

```yaml
# Maximum accessories a player can wear at once
accessories_limit: 3
```

---

### Token Settings

Configure tokens per permission group for outfit system:

```yaml
token_settings:
  - group: default
    tokens: '1'
  - group: admin
    tokens: '5'
  - group: vip
    tokens: '10'
```

---

### MineSkin API

**Required** for skin generation:

```yaml
mineskin:
  api-key: "your-api-key-here"
```

Get your free API key at [mineskin.org](https://mineskin.org)

---

## Skin System Settings

### Base Skin Mode

```yaml
# true = Use base skins from base_skin folder (steve.png/alex.png)
# false = Use player's actual Mojang skin as the base
base_skin: true
```

**Recommended Settings:**

| Use Case | base_skin | Description |
|----------|-----------|-------------|
| Roleplay servers | `true` | Consistent character looks |
| Survival servers | `false` | Players keep their unique skins |

---

### Skin Tone Detection

Only works when `base_skin: false`:

```yaml
# Extracts player's skin color and applies it to body parts
# Creates natural-looking skin tones with clothing
apply_skin_tone: true
```

---

### Layer Stripping

Controls how player skins interact with clothing:

```yaml
# Strip second layer (hat, jacket, sleeves, pants) from player skins
# Prevents conflicts between player's skin overlays and ClothesPlus clothing
# Recommended: true when base_skin is false
strip_second_layer: false
```

---

### Base Skin Parts Replacement

Advanced hybrid skin mode:

```yaml
# Replace covered body parts with base skin (alex.png/steve.png)
# Only use when base_skin: false AND strip_second_layer: true
use_base_skin_parts: false
```

**How it works:**
- Player's unique features (face, uncovered areas) remain
- Covered body parts use standardized base skin
- Creates consistent overlay appearance

---

### Auto-Fit System

```yaml
# Automatically converts clothing between Steve (4px arms) and Alex (3px arms)
# true = Players can wear ANY clothing regardless of model type
# false = Players can only wear clothing made for their model
allow-auto-fit: true
```

---

### Reset to Mojang Skin

```yaml
# When player removes ALL overlays, reset to their original Mojang skin
# true = Returns to their Minecraft account skin
# false = Keeps the base skin (steve.png/alex.png)
reset_to_mojang_when_empty: true
```

---

## Cache Configuration

ClothesPlus has three independent cache systems:

### Shared Cache

```yaml
shared_cache:
  # Cache clothing combinations to disk
  # Reduces MineSkin API calls significantly
  enabled: true
```

### Creator Cache

```yaml
creator_cache:
  # Cache skin previews during character creation
  # Faster switching between options
  enabled: true
```

### Base Skin Cache

```yaml
base_skin_cache:
  # Player-specific cache for base_skin:true mode
  # Each player gets their own cache folder
  enabled: true
```

**Cache Tips:**
- Keep all caches enabled for best performance
- Clear caches with `/clothes cache clear` if you update overlays
- Caches work independently of each other

---

## NPC Preview

Settings for the `/wardrobe` preview NPC:

```yaml
npcpreview:
  # Apply slowness while viewing NPC preview
  use_slowness_effect: true
  
  # Messages shown when entering/exiting preview
  enter_message: '&fAdd in your own loading screen here!'
  exit_message: '&fAdd in your own loading screen here!'
  
  # Distance between player and preview NPC (in blocks)
  npc_distance: 7
```

---

## MySQL Database

For Velocity/BungeeCord networks:

```yaml
mysql:
  enabled: false
  host: "127.0.0.1"
  port: 3306
  database: "clothesplus"
  username: "clothesuser"
  password: "changeme"
  pool-size: 10
  use-ssl: false
```

**Setup Steps:**
1. Create database and user in MySQL
2. Set `enabled: true`
3. Enter your connection details
4. Restart server

---

## Overlay Extraction

Extract bundled overlays from plugin JAR:

```yaml
overlay_extract:
  # Set to true to extract bundled overlays on next startup
  # Automatically resets to false after extraction
  enabled: false
```

**How to use:**
1. Set `enabled: true`
2. Run `/clothes reload` or restart server
3. Overlays are extracted to `overlays/` folder

---

## Developer Options

⚠️ **Advanced settings - modify with caution**

```yaml
developer:
  # Make yourself visible in /npcpreview
  self-visibility: false
  
  # Enable detailed debug logging
  logging: false
  
  # Enable enhanced cache logging on startup
  enhanced_cache_logging: false
  
  # DO NOT TOUCH - Under development
  avatar: false
```

**When to enable logging:**
- Troubleshooting skin issues
- Debugging overlay detection
- Testing model conversion

---

## Recommended Configurations

### Roleplay Server

```yaml
base_skin: true
apply_skin_tone: false
strip_second_layer: false
use_base_skin_parts: false
allow-auto-fit: true
reset_to_mojang_when_empty: false
```

### Survival Server

```yaml
base_skin: false
apply_skin_tone: true
strip_second_layer: true
use_base_skin_parts: true
allow-auto-fit: true
reset_to_mojang_when_empty: true
```

### Network/Velocity Server

```yaml
base_skin: true
mysql:
  enabled: true
  # ... your database settings
shared_cache:
  enabled: true
base_skin_cache:
  enabled: true
```

---

## Common Configuration Issues

### Skins Not Changing

1. Check MineSkin API key is correct
2. Verify `mineskin.api-key` has no extra spaces
3. Run `/clothes cache clear`

### Clothing Looks Wrong

1. If using player skins (`base_skin: false`):
   - Set `strip_second_layer: true`
   - Set `use_base_skin_parts: true`

### Players Can't Wear Certain Clothes

1. Check `allow-auto-fit: true`
2. Verify player has overlay permissions

### Performance Issues

1. Enable all cache systems
2. Reduce `accessories_limit`
3. Set `developer.logging: false`

---

## Reloading Configuration

After making changes:

```
/clothes reload
```

**Note:** Some settings require a full server restart:
- MySQL configuration
- Overlay extraction

---

## Next Steps

- [Commands](Commands) — Full command reference
- [Permissions](Permissions) — Permission nodes list
- [Installation](Installation) — Setup guide

---

## Support

Need help? Join our [Discord](https://discord.gg/8FBCfbVG4c)

---

*Last Updated: December 7, 2025*

