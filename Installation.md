# Installation Guide

> Step-by-step guide to installing ClothesPlus on your Minecraft server.

---

## Prerequisites

### Server Requirements
- Java 17+ (Java 21 recommended)
- Paper, Purpur, or Spigot 1.19+
- Minimum 2GB RAM
- Internet connection for MineSkin API

### Required Accounts
- Discord account — to obtain your license key
- MineSkin account — free API key from [mineskin.org](https://mineskin.org)

---

## Installation Steps

### 1. Download & Install

1. Purchase from [BuiltByBit](https://builtbybit.com/resources/clothesplus-wardrobe-plugin.32757/) or [Polymart](https://polymart.org/product/8102/clothesplus)
2. Stop your server
3. Place `ClothesPlus-X.X.X.jar` in your `plugins/` folder
4. Start your server to generate config files

### 2. Activate License

1. Join [ClothesPlus Discord](https://discord.gg/8FBCfbVG4c)
2. Get your license key from the support channel
3. Stop your server
4. Open `plugins/ClothesPlus/mclicense`
5. Paste your license key and save
6. Start your server

### 3. Configure MineSkin API

1. Create a free account at [mineskin.org](https://mineskin.org)
2. Go to your [API Keys page](https://mineskin.org/apikey) and generate a key
3. Open `plugins/ClothesPlus/config.yml`
4. Add your key:

```yaml
mineskin:
  api-key: "mineskin_your_api_key_here"
```

5. Save and restart your server

### 4. Set Permissions

Grant yourself admin access:

```
/lp user YourName permission set wardrobeclothes.admin true
```

### 5. Test

1. Join your server
2. Run `/clothes` to open the wardrobe
3. Run `/clothes create` to test character creator

---

## Essential Configuration

In `config.yml`:

```yaml
base_skin: false              # false = use player's Mojang skin
strip_second_layer: true      # remove conflicting overlay layers
use_base_skin_parts: true     # replace covered body parts
accessories_limit: 5          # max accessories per player
```

---

## Velocity Network Setup

For multi-server networks:

1. Install ClothesPlus on each backend server
2. Use the same license key on all servers
3. Configure MySQL for shared outfit storage:

```yaml
database:
  type: "mysql"
  host: "localhost"
  port: 3306
  database: "clothesplus"
  username: "clothesplus_user"
  password: "your_password"
```

---

## Expected File Structure

After first launch:

```
plugins/ClothesPlus/
├── config.yml
├── creator.yml
├── guis.yml
├── mclicense
├── overlays/
├── player_data/
└── cache/
```

---

## Verification

Check console for success messages:
```
[ClothesPlus] License activated successfully!
[ClothesPlus] MineSkin client initialized
[ClothesPlus] ClothesPlus enabled successfully!
```

---

## Troubleshooting

### License Issues
- Verify no extra spaces in the key
- Ensure `mclicense` file is in the correct folder
- Contact Discord support if issues persist

### Skins Not Changing
- Verify MineSkin API key is correct
- Check server has internet access
- Run `/clothes cache clear`

### Players Can't Use Commands
- Grant `wardrobeclothes.use` permission
- Verify permission plugin loads before ClothesPlus

---

## Optional Dependencies

| Plugin | Purpose |
|--------|---------|
| PlaceholderAPI | Placeholder support |
| Vault | Economy integration |
| LuckPerms | Permission management |

---

## Next Steps

- [Configuration](Configuration) — Customize settings
- [Commands](Commands) — Learn all commands
- [Permissions](Permissions) — Set up access control

---

## Support

Need help? Join our [Discord](https://discord.gg/8FBCfbVG4c)

---

*Last Updated: December 7, 2025*
