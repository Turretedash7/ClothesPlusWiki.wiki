# Installation Guide

> **Complete step-by-step guide to installing and setting up ClothesPlus on your Minecraft server.**

---

## 📋 Prerequisites

Before installing ClothesPlus, ensure your server meets these requirements:

### Server Requirements
- ✅ **Java 17 or higher** (Java 21 recommended)
- ✅ **Paper 1.19+** (or Purpur, Spigot, Arclight)
- ✅ **Minimum 2GB RAM** allocated to server
- ✅ **Internet connection** for MineSkin API

### Required Accounts
- 🔑 **Discord Account** - To obtain your license key
- 🎨 **MineSkin Account** - Free API key from [mineskin.org](https://mineskin.org)

---

## 🚀 Quick Installation

### Step 1: Download ClothesPlus

1. Purchase ClothesPlus from [SpigotMC](https://www.spigotmc.org/) or [BuiltByBit](https://builtbybit.com/)
2. Download the latest `ClothesPlus-X.X.X.jar` file
3. Verify the file is not corrupted (check file size matches download page)

### Step 2: Install the Plugin

1. **Stop your server** (if running)
2. Navigate to your server's `plugins/` folder
3. Place `ClothesPlus-X.X.X.jar` into the `plugins/` folder
4. **Start your server** to generate default configuration files

```
📁 server/
  └─ 📁 plugins/
      └─ 📄 ClothesPlus-2.5.2.jar  ← Place here
```

### Step 3: Obtain License Key

1. Join the **ClothesPlus Discord Server**: [Join Discord](https://discord.gg/your-invite-link)
2. Navigate to the `#license-key` or `#support` channel
3. Follow the verification process to obtain your unique license key
4. Copy your license key (format: `XXXX-XXXX-XXXX-XXXX`)

### Step 4: Activate License

1. **Stop your server**
2. Navigate to `plugins/ClothesPlus/` folder
3. Open the `mclicense` file with a text editor
4. Paste your license key into the file:

```
XXXX-XXXX-XXXX-XXXX
```

5. **Save and close** the file
6. **Start your server** again

✅ You should see `[ClothesPlus] License activated successfully!` in console

### Step 5: Configure MineSkin API

1. Visit [mineskin.org](https://mineskin.org) and create a free account
2. Navigate to your [API Keys page](https://mineskin.org/apikey)
3. Click **"Generate New Key"**
4. Copy your API key (starts with `mineskin_`)
5. Open `plugins/ClothesPlus/config.yml`
6. Find the `mineskin` section and add your key:

```yaml
mineskin:
  api-key: "mineskin_your_api_key_here"
```

7. **Save the file** and restart your server

### Step 6: Grant Permissions

Give yourself admin permissions to test:

```
/lp user YourName permission set wardrobeclothes.admin true
```

Or add to your permissions plugin:
```yaml
permissions:
  - wardrobeclothes.admin
  - wardrobeclothes.use
```

### Step 7: Test the Plugin

1. Join your server
2. Run `/clothes` to open the wardrobe menu
3. Try `/clothes create` to test character creator
4. Run `/outfits` to verify outfit system works

✅ **Installation Complete!** If everything works, proceed to [Configuration](Configuration) for customization.

---

## 📦 Detailed Installation

### For Paper Servers

**Recommended for best performance and features**

1. Download Paper from [papermc.io](https://papermc.io/downloads/paper)
2. Start your server once to generate files
3. Stop the server
4. Install ClothesPlus following [Quick Installation](#quick-installation)
5. Install optional dependencies:
   - [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) (recommended)
   - [Vault](https://www.spigotmc.org/resources/vault.34315/) (for economy features)

### For Purpur Servers

1. Download Purpur from [purpurmc.org](https://purpurmc.org/downloads)
2. Follow the same steps as Paper installation
3. ClothesPlus is fully compatible with all Purpur features

### For Spigot Servers

⚠️ **Note:** Some features may be limited on Spigot

1. Download Spigot from [spigotmc.org](https://www.spigotmc.org/)
2. Follow [Quick Installation](#quick-installation) steps
3. If you encounter issues, consider upgrading to Paper

**Known Limitations on Spigot:**
- Slower performance than Paper
- Some Adventure API features use legacy fallbacks
- May have slower skin processing

### For Arclight Servers (Forge+Bukkit Hybrid)

**Full support for modded servers**

1. Download Arclight from [arclight.build](https://arclight.build/)
2. Install your Forge mods
3. Place ClothesPlus in `plugins/` folder (not `mods/`)
4. Follow [Quick Installation](#quick-installation)
5. ClothesPlus will automatically detect Arclight and use compatibility mode

✅ All features work on Arclight including character creator and outfit system

### For Velocity Proxy Networks

**Multi-server network setup**

#### Backend Servers (Each Paper/Purpur server)
1. Install ClothesPlus on **each backend server**
2. Use the **same license key** on all servers
3. Configure MySQL for shared outfit storage (recommended)

#### Velocity Proxy
1. No plugin installation needed on proxy itself
2. Ensure proper `server-id` in `velocity.toml`:

```toml
[servers]
lobby = "127.0.0.1:25566"
survival = "127.0.0.1:25567"

[forced-hosts]
```

#### MySQL Setup for Cross-Server Outfits
In `plugins/ClothesPlus/config.yml` on **all backend servers**:

```yaml
database:
  type: "mysql"
  host: "localhost"
  port: 3306
  database: "clothesplus"
  username: "clothesplus_user"
  password: "your_secure_password"
  
outfit-storage:
  use-database: true
  sync-across-servers: true
```

---

## ⚙️ First-Time Configuration

### Essential Settings

After installation, configure these important settings in `config.yml`:

```yaml
# Player Skin Mode
base_skin: false                    # false = Use player's Mojang skin
                                    # true = Use plugin base skins (Alex/Steve)

# Layer Stripping (IMPORTANT for clothing to show properly)
strip_second_layer: true            # Remove conflicting hat/jacket layers
use_base_skin_parts: true           # Replace covered body parts

# Performance
accessories_limit: 5                # Max accessories per player
cache:
  enable: true                      # Enable caching system
  
# Developer Options
developer:
  logging: false                    # Enable for troubleshooting

```

### MineSkin API Configuration

```yaml
mineskin:
  api-key: "your-key-here"          # Required: Your MineSkin API key
```

**Getting a Premium MineSkin Key:**
- Free tier: 100 requests/day, slower processing
- Premium tier: Higher limits, faster processing
- Purchase at [mineskin.org/premium](https://mineskin.org/premium)

### Character Creator Settings

Configure in `plugins/ClothesPlus/creator.yml`:

```yaml
character-creator:
  enabled: true
  
  # Steps shown in creator
  steps:
    - gender
    - skin-tone
    - eyes
    - mouth
    - eyebrows
    - hair
    - clothing
    
  # Preview NPC
  preview:
    enabled: true
    distance: 3                     # Distance from player
```

### Outfit System Settings

Configure in `config.yml`:

```yaml
outfit-system:
  enabled: true
  max-outfits-per-player: 10        # Limit saved outfits
  
  # Token Economy
  tokens:
    enabled: false                  # Require tokens to save outfits
    cost-per-outfit: 100
    starting-tokens: 500
```

---

## 🔌 Installing Dependencies

### Required Dependencies

None! ClothesPlus works standalone.

### Recommended Dependencies

#### PlaceholderAPI (Highly Recommended)
Enables placeholders for other plugins to display player outfit info.

```bash
# Download from SpigotMC
https://www.spigotmc.org/resources/placeholderapi.6245/

# Place in plugins/ folder and restart
# Then run: /papi ecloud download ClothesPlus
# And: /papi reload
```

#### Vault (For Economy Features)
Required if using token-based outfit economy.

```bash
# Download Vault
https://www.spigotmc.org/resources/vault.34315/

# Install an economy plugin (e.g., EssentialsX)
# ClothesPlus will automatically hook into Vault
```

### Optional Dependencies

#### MySQL/MariaDB (For Networks)
For cross-server outfit synchronization.

**Installation:**
1. Install MySQL server on your host
2. Create database and user:
```sql
CREATE DATABASE clothesplus;
CREATE USER 'clothesplus_user'@'%' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON clothesplus.* TO 'clothesplus_user'@'%';
FLUSH PRIVILEGES;
```

3. Configure in `config.yml` (see Velocity section above)

#### LuckPerms (Permission Management)
For advanced permission control per clothing category.

```bash
# Download LuckPerms
https://luckperms.net/download

# Grant permissions:
/lp group default permission set wardrobeclothes.use true
/lp group vip permission set wardrobeclothes.overlay.shirts.* true
```

#### Nexo or ItemsAdder (Custom Items)
For custom item textures in GUIs (optional).

---

## 🔍 Verification & Testing

### Post-Installation Checklist

Run through this checklist to ensure everything works:

- [ ] **License Activated** - Check console for activation message
- [ ] **MineSkin Connected** - Try changing an outfit
- [ ] **Commands Work** - Test `/clothes`, `/outfits`, `/clothes create`
- [ ] **Permissions Set** - Players can access features they should
- [ ] **Files Generated** - Check `plugins/ClothesPlus/` folder structure
- [ ] **No Errors** - Review `latest.log` for errors

### Expected File Structure

After first launch, you should see:

```
📁 plugins/ClothesPlus/
  ├─ 📄 config.yml                  # Main configuration
  ├─ 📄 creator.yml                 # Character creator config
  ├─ 📄 guis.yml                    # GUI customization
  ├─ 📄 mclicense                   # Your license key
  ├─ 📁 overlays/                   # Clothing overlay images
  │   ├─ 📁 shirts/
  │   ├─ 📁 pants/
  │   ├─ 📁 jackets/
  │   └─ ... (more categories)
  ├─ 📁 player_data/                # Player outfit saves
  ├─ 📁 cache/                      # Performance cache
  └─ 📁 skins/                      # Processed skins
```

### Test Commands

Run these commands to verify functionality:

```bash
# Basic Commands
/clothes                            # Should open wardrobe GUI
/clothes help                       # Shows all commands
/outfits                           # Opens outfit manager

# Character Creator
/clothes create                     # Starts character creation wizard
/clothes preview                    # Shows current appearance

# Admin Commands
/clothes reload                     # Reloads configuration
/clothes cache clear               # Clears cache (for testing)
/clothes debug                     # Shows debug information
```

### Checking Console Logs

Look for these messages on startup:

✅ **Success Messages:**
```
[ClothesPlus] License activated successfully!
[ClothesPlus] MineSkin client initialized
[ClothesPlus] Loaded 1247 clothing overlays
[ClothesPlus] Character Creator enabled
[ClothesPlus] ClothesPlus v2.5.2 enabled successfully!
```

❌ **Error Messages to Watch For:**
```
[ClothesPlus] Invalid license key!
[ClothesPlus] MineSkin API key not configured
[ClothesPlus] Failed to load overlays from folder
```

---

## 🎨 Adding Clothing Content

### Using Default Content

ClothesPlus comes with hundreds of pre-made clothing items:
- ✅ Pre-installed in `overlays/` folder
- ✅ Organized by category (shirts, pants, etc.)
- ✅ Ready to use immediately

### Installing Custom Content Packs

1. Download custom overlay packs from Discord or marketplace
2. Extract the `.zip` file
3. Copy folders to `plugins/ClothesPlus/overlays/`
4. Ensure folder structure matches:
```
overlays/
  └─ category_name/
      └─ item_name.png
```

5. Run `/clothes reload` to load new items

### Creating Custom Overlays

See [Custom Overlays](Custom-Overlays) guide for detailed instructions.

**Quick Tips:**
- Images must be 64x64 pixels
- PNG format with transparency
- Name format: `item_name.png` or `item_name_steve.png` / `item_name_alex.png`
- Place in appropriate category folder

---

## 🔧 Troubleshooting Installation

### License Issues

**Problem:** "Invalid license key" error

**Solutions:**
1. Verify license key has no extra spaces
2. Ensure `mclicense` file is in `plugins/ClothesPlus/` folder
3. Check you copied the entire key (format: `XXXX-XXXX-XXXX-XXXX`)
4. Contact support on Discord for license verification

### MineSkin API Issues

**Problem:** Skins not changing

**Solutions:**
1. Verify API key is correct in `config.yml`
2. Check MineSkin status at [mineskin.org/status](https://mineskin.org/status)
3. Ensure server has internet connectivity
4. Check console for specific error messages
5. Try `/clothes cache clear` to reset cache

### Performance Issues

**Problem:** Server lag when applying skins

**Solutions:**
1. Enable caching in `config.yml`:
```yaml
cache:
  enable: true
  shared-cache: true
  base-skin-cache: true
```

2. Reduce concurrent requests:
```yaml
mineskin:
  max-concurrent-requests: 2
```

3. Allocate more RAM to server
4. Consider upgrading to Paper if using Spigot

### Permission Issues

**Problem:** Players can't use commands

**Solutions:**
1. Grant basic permission: `wardrobeclothes.use`
2. Check permission plugin is loaded before ClothesPlus
3. Verify permission syntax is correct
4. Try giving `wardrobeclothes.*` temporarily for testing

### Overlay Loading Issues

**Problem:** "Loaded 0 overlays" message

**Solutions:**
1. Verify `overlays/` folder exists in `plugins/ClothesPlus/`
2. Check folder permissions (server must be able to read)
3. Ensure PNG files are in correct subfolders
4. Check file names don't have special characters
5. Run `/clothes reload` after fixing

---

## 🌐 Network-Specific Setup

### BungeeCord Networks

⚠️ **Note:** Use Velocity instead for best compatibility

If using BungeeCord:
1. Install ClothesPlus on **backend servers only** (not BungeeCord proxy)
2. Use MySQL for outfit synchronization
3. Ensure IP forwarding is enabled:

**BungeeCord config.yml:**
```yaml
ip_forward: true
```

**Spigot/Paper spigot.yml:**
```yaml
settings:
  bungeecord: true
```

### Pterodactyl Panel

Special considerations for Pterodactyl hosting:

1. Upload `.jar` via SFTP or File Manager
2. Ensure write permissions for `plugins/ClothesPlus/` folder
3. MineSkin API requires outbound connections (check firewall)
4. Allocate sufficient RAM in panel settings (minimum 2GB)

### Shared Hosting

For shared hosting environments:

1. Verify host allows custom plugins
2. Check if MineSkin API is blocked by host firewall
3. Some hosts may require API whitelisting
4. Contact host support if skins don't change

---

## 📊 Database Setup (Advanced)

### MySQL Configuration

For cross-server outfit storage on networks:

1. **Create Database:**
```sql
CREATE DATABASE clothesplus CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. **Create User:**
```sql
CREATE USER 'clothesplus'@'%' IDENTIFIED BY 'secure_password_here';
GRANT ALL PRIVILEGES ON clothesplus.* TO 'clothesplus'@'%';
FLUSH PRIVILEGES;
```

3. **Configure ClothesPlus:**
Edit `config.yml` on all backend servers:
```yaml
database:
  type: "mysql"
  host: "your-mysql-host.com"
  port: 3306
  database: "clothesplus"
  username: "clothesplus"
  password: "secure_password_here"
  connection-pool:
    maximum-pool-size: 10
    minimum-idle: 2
```

4. **Enable Database Sync:**
```yaml
outfit-storage:
  type: "database"
  sync-across-servers: true
```

5. **Restart all servers** - Tables will be created automatically

### SQLite (Default)

ClothesPlus uses SQLite by default:
- ✅ No setup required
- ✅ Automatic file creation
- ✅ Per-server storage
- ❌ Not suitable for networks

File location: `plugins/ClothesPlus/data/outfits.db`

---

## 🚀 Next Steps

### After Installation

1. **Configure Settings** - Review [Configuration](Configuration) guide
2. **Set Permissions** - Configure [Permissions](Permissions) for your groups
3. **Customize GUIs** - Edit `guis.yml` for custom menu appearance
4. **Add Content** - Install custom overlay packs or create your own
5. **Setup Economy** - Configure token system if desired

### Recommended Reading

- **[Configuration Guide](Configuration)** - Customize plugin behavior
- **[Commands Reference](Commands)** - Learn all available commands
- **[Character Creator](Character-Creator)** - Setup character creation system
- **[Custom Overlays](Custom-Overlays)** - Create your own clothing
- **[Troubleshooting](Troubleshooting)** - Fix common issues

---

## 💬 Getting Support

### Need Help?

If you encounter issues during installation:

1. **📖 Check This Guide** - Re-read relevant sections
2. **🔍 Search Wiki** - Use wiki search for specific topics
3. **📋 Check Console Logs** - Look for error messages
4. **💬 Join Discord** - Ask in support channel
5. **🐛 Report Bugs** - Create detailed bug report on Discord

### Providing Information for Support

When asking for help, include:
- ✅ Server type and version (Paper 1.20.1, etc.)
- ✅ ClothesPlus version
- ✅ Full error message from console
- ✅ Relevant config.yml sections
- ✅ Steps to reproduce the issue

---

## 📜 Quick Reference

### Installation Commands

```bash
# After installation
/clothes reload                     # Reload configuration
/clothes debug                      # Show debug information
/clothes cache clear               # Clear all caches

# Testing
/clothes                           # Open wardrobe
/clothes create                    # Test character creator
/outfits                          # Test outfit system
```

### Important Files

| File | Purpose |
|------|---------|
| `config.yml` | Main configuration |
| `creator.yml` | Character creator settings |
| `guis.yml` | GUI customization |
| `mclicense` | Your license key |
| `overlays/` | Clothing content folder |
| `player_data/` | Player outfit saves |

### Essential Permissions

```
wardrobeclothes.admin              # Full admin access
wardrobeclothes.use                # Basic plugin usage
wardrobeclothes.create             # Character creator
wardrobeclothes.outfits            # Outfit system
```

---

<div align="center">

**[⬆ Back to Top](#installation-guide)**

✅ **Installation Complete!** Continue to [Configuration →](Configuration)

Need help? [Join our Discord](https://discord.gg/your-invite-link)

*Last Updated: November 4, 2025*

</div>

