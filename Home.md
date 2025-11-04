# Welcome to ClothesPlus Wiki

> **The ultimate Minecraft clothing & character customization plugin for Paper, Spigot, Purpur, Velocity, and Arclight servers.**

---

## 🎨 What is ClothesPlus?

ClothesPlus is a powerful Bukkit/Paper plugin that allows players to customize their Minecraft character's appearance with a vast collection of clothing, accessories, and cosmetic overlays - all without requiring resource packs or client-side mods.

### ✨ Key Features

- **🎭 Character Creator** - Interactive character creation system with live preview
- **👔 Clothing System** - Hundreds of clothing items: shirts, pants, jackets, shoes, and more
- **💍 Accessories** - Hats, glasses, jewelry, bags, and countless accessories
- **👤 Skin Overlays** - Apply clothing directly onto player skins in real-time
- **💾 Outfit System** - Save and load favorite outfit combinations
- **🎨 Race Support** - Multiple race templates for roleplay servers
- **🔄 Real-time Updates** - Instant skin changes visible to all players
- **🌐 Network Compatible** - Full support for Velocity proxy networks
- **⚡ High Performance** - Advanced caching system for minimal lag
- **🎯 Permission-based** - Control access to specific clothing items

---

## 🚀 Quick Start

### Installation

1. Download ClothesPlus from [SpigotMC](https://www.spigotmc.org/) or [GitHub Releases](https://github.com/Turretedash7/ClothesPlus)
2. Place the `.jar` file in your server's `plugins/` folder
3. Restart your server
4. Configure MineSkin API key in `config.yml` (required for skin changes)
5. Grant permissions to players: `wardrobeclothes.use`

### First Steps

```
/clothes         - Open the main clothing menu
/clothes create  - Start character creator
/outfits         - Manage saved outfits
/clothes help    - View all available commands
```

---

## 📚 Documentation

### For Server Owners

- **[Installation Guide](Installation)** - Step-by-step setup instructions
- **[Configuration](Configuration)** - Configure plugin settings and features
- **[Permissions](Permissions)** - Complete permission nodes reference
- **[Commands](Commands)** - Full command list with examples
- **[MineSkin Setup](MineSkin-Setup)** - How to get and configure API keys
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### For Developers

- **[API Documentation](API)** - Use ClothesPlus in your plugins
- **[Custom Overlays](Custom-Overlays)** - Create and add custom clothing
- **[PlaceholderAPI](PlaceholderAPI)** - Available placeholders
- **[Database](Database)** - MySQL/SQLite configuration

### Advanced Features

- **[Character Creator](Character-Creator)** - Detailed guide to character creation
- **[Outfit System](Outfit-System)** - Managing and sharing outfits
- **[Race System](Race-System)** - Setting up custom races
- **[Network Setup](Network-Setup)** - Velocity proxy configuration
- **[Arclight Support](Arclight-Support)** - Forge+Bukkit hybrid compatibility

---

## 🎯 Server Compatibility

| Platform | Version | Status |
|----------|---------|--------|
| Paper | 1.19+ | ✅ **Fully Supported** |
| Purpur | 1.19+ | ✅ **Fully Supported** |
| Spigot | 1.19+ | ✅ **Supported** (with limitations) |
| Arclight | 1.20+ | ✅ **Supported** (Forge+Bukkit hybrid) |
| Velocity | Latest | ✅ **Proxy Support** |

### Recommended Setup
- **Paper 1.20.1+** for best performance and features
- **MineSkin API key** (free) for skin generation
- **MySQL** (optional) for cross-server outfit storage

---

## 🎨 Feature Showcase

### Character Creator
Create unique characters with a step-by-step wizard:
1. Choose gender/body type
2. Select skin tone
3. Pick facial features (eyes, mouth, eyebrows)
4. Add hairstyles
5. Customize clothing
6. Preview in real-time with NPC

### Clothing Categories
- **👕 Tops** - Shirts, t-shirts, tank tops, sweaters
- **🧥 Jackets** - Hoodies, coats, leather jackets
- **👖 Bottoms** - Pants, shorts, skirts, leggings
- **👟 Footwear** - Shoes, boots, sandals, sneakers
- **🎩 Headwear** - Hats, caps, helmets, crowns
- **💍 Accessories** - Glasses, jewelry, bags, scarves
- **💪 Body Mods** - Muscles, tattoos, scars
- **🦶 Body Parts** - Skin tones, facial features

### Outfit System
- Save unlimited outfits per player
- Quick-swap between saved outfits
- Share outfits with friends
- Token-based economy (optional)
- Search and filter saved outfits

---

## ⚙️ Core Systems

### Skin Processing
ClothesPlus uses advanced image processing to combine:
1. **Base Skin** - Player's Mojang skin OR plugin base skin
2. **Overlays** - Clothing layers applied in priority order
3. **Smart Stripping** - Removes conflicting second-layer pixels
4. **Model Detection** - Auto-detects Steve/Alex skin models
5. **Real-time Upload** - Sends to MineSkin API for instant updates

### Caching System
Three-tier caching for optimal performance:
- **SharedCache** - Common outfit combinations (shared between players)
- **BaseSkinCache** - Player-specific skin combinations
- **CreatorCache** - Character creator preview cache

### Network Architecture
Designed for modern server networks:
- **Velocity Compatible** - Works across proxy networks
- **Cross-Server Data** - MySQL outfit storage (optional)
- **Skin Synchronization** - Proper skin refresh on all backends
- **Cache Sharing** - Reduce MineSkin API calls

---

## 🔌 Dependencies

### Required
- **Java 17+** - Required for Paper 1.19+
- **Paper/Spigot/Purpur** - Bukkit-based server
- **MineSkin API Key** - Free API key from [mineskin.org](https://mineskin.org)

### Optional
- **PlaceholderAPI** - For placeholder support
- **Vault** - For economy integration (outfit tokens)
- **MySQL/MariaDB** - For cross-server outfit storage
- **LuckPerms** - For advanced permission management

### Soft Dependencies
- **Citizens** - Enhanced NPC integration
- **ModelEngine** - Custom model support
- **MythicMobs** - Clothing for mythic creatures

---

## 📊 Performance

ClothesPlus is optimized for high-performance servers:

- **Async Processing** - Skin generation happens off-thread
- **Smart Caching** - Reduces API calls by 90%+
- **Batch Operations** - Efficient image processing
- **Lazy Loading** - Only loads needed overlays
- **Memory Efficient** - Automatic cache cleanup
- **Rate Limiting** - Prevents API throttling

**Typical Performance:**
- First skin change: ~3-5 seconds (MineSkin API)
- Cached skin change: ~0.1-0.5 seconds (instant)
- Server impact: <1% CPU, ~50-100MB RAM

---

## 🛠️ Configuration Highlights

```yaml
# Core Settings
base_skin: false                    # Use plugin base skins (true) or player Mojang skins (false)
strip_second_layer: true            # Remove conflicting second-layer pixels
use_base_skin_parts: true           # Replace covered body parts with base skin

# MineSkin API
mineskin:
  api-key: "your-key-here"          # Get free key from mineskin.org
  
# Performance
accessories_limit: 5                # Max accessories per player
developer:
  logging: false                    # Enable debug logging
  avatar: true                      # Enable preview system
```

---

## 🎯 Permissions Quick Reference

```
wardrobeclothes.use              # Basic plugin access
wardrobeclothes.admin            # All admin commands
wardrobeclothes.overlay.*        # Access to all clothing
wardrobeclothes.overlay.shirts.* # Access to all shirts
wardrobeclothes.outfits          # Use outfit system
wardrobeclothes.create           # Use character creator
```

See [Permissions](Permissions) page for complete list.

---

## 💬 Support & Community

### Get Help
- **📖 Wiki** - You're here! Browse documentation
- **🐛 Bug Reports** - [GitHub Issues](https://github.com/Turretedash7/ClothesPlus/issues)
- **💡 Feature Requests** - [GitHub Discussions](https://github.com/Turretedash7/ClothesPlus/discussions)
- **💬 Discord** - Join our community server (link coming soon)

### Contributing
- **🎨 Create Overlays** - Submit custom clothing designs
- **🌍 Translations** - Help translate to your language
- **🐛 Report Bugs** - Help us improve the plugin
- **📝 Documentation** - Improve the wiki

---

## 📜 License

ClothesPlus is proprietary software. See [LICENSE](License) for terms.

---

## 🙏 Credits

### Development Team
- **TurretedAsh7** - Lead Developer & Creator
- **Contributors** - Thanks to all who have contributed!

### Special Thanks
- **MineSkin.org** - For the amazing skin generation API
- **Paper Team** - For the excellent server platform
- **Community** - For feedback, testing, and support

### Powered By
- [MineSkin API](https://mineskin.org) - Skin generation
- [Adventure API](https://docs.adventure.kyori.net/) - Modern text components
- [Paper API](https://papermc.io) - Enhanced Bukkit platform

---

## 🔄 Latest Updates

### Version 2.5.2 (Current)
- ✅ **Velocity Proxy Support** - Full compatibility with Velocity networks
- ✅ **Arclight Support** - Works on Forge+Bukkit hybrid servers
- ✅ **Enhanced Caching** - 3-tier cache system for instant performance
- ✅ **Improved Skin Refresh** - Better skin synchronization
- ✅ **Bug Fixes** - Various stability improvements

See [Changelog](Changelog) for full version history.

---

## 🚦 Quick Links

| Link | Description |
|------|-------------|
| [Installation →](Installation) | Get started with ClothesPlus |
| [Commands →](Commands) | Complete command reference |
| [Permissions →](Permissions) | Permission nodes list |
| [Configuration →](Configuration) | Configure the plugin |
| [API →](API) | Developer documentation |
| [Troubleshooting →](Troubleshooting) | Fix common issues |
| [GitHub →](https://github.com/Turretedash7/ClothesPlus) | Source code & releases |

---

<div align="center">

**[⬆ Back to Top](#welcome-to-clothesplus-wiki)**

Made with ❤️ for the Minecraft community

*Last Updated: November 4, 2025*

</div>


