# Commands

> Complete list of all ClothesPlus commands.

---

## Main Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/wardrobe` | Open the wardrobe GUI | `wardrobeclothes.use` |
| `/outfits` | Open the outfit management GUI | `wardrobeclothes.outfits` |
| `/npcpreview` | Preview your skin on an NPC | `wardrobeclothes.npc` |

**Aliases:** `/wardrobe` can also be accessed via `/clothes`

---

## Clothing Commands

### Wearing & Removing Overlays

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes wear <overlay>` | Wear an overlay | `wardrobeclothes.use` |
| `/clothes wear <overlay> <ticks>` | Temporarily wear an overlay | `wardrobeclothes.use` |
| `/clothes unwear <overlay>` | Remove an overlay | `wardrobeclothes.use` |
| `/clothes unwear <overlay> <ticks>` | Temporarily remove an overlay | `wardrobeclothes.use` |

**Examples:**
```
/clothes wear shirts/masculine/blackhoodie
/clothes wear hats/redhat 1200
/clothes unwear pants/jeans
```

### Outfit Management

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes save <name>` | Save current outfit | `wardrobeclothes.use` |
| `/clothes load <name>` | Load a saved outfit | `wardrobeclothes.use` |
| `/clothes delete <name>` | Delete a saved outfit | `wardrobeclothes.use` |

**Examples:**
```
/clothes save MyFavoriteOutfit
/clothes load CasualWear
/clothes delete OldOutfit
```

---

## Character Creator Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes create` | Enter character creator mode | `wardrobeclothes.create` |
| `/clothes stage <stageId>` | Jump to a specific creator stage | `wardrobeclothes.create` |
| `/clothes exit` | Exit character creator (must be on last stage + sneaking) | `wardrobeclothes.exit` |
| `/clothes race <gender> <race>` | Select a gender and race | `wardrobeclothes.race` |

**Examples:**
```
/clothes create
/clothes race female human
/clothes stage hair
```

---

## Utility Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes refresh` | Refresh your player skin | `wardrobeclothes.use` |
| `/clothes reset` | Reset all overlays to default | `wardrobeclothes.reset` |
| `/clothes info` | View plugin information | `wardrobeclothes.use` |
| `/clothes help [page]` | Show help menu | `wardrobeclothes.use` |
| `/clothes model` | Show your skin model type (Steve/Alex) | `wardrobeclothes.use` |

---

## Avatar Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/avatar [url]` | Render a flat skin in chat | `wardrobeclothes.avatar` |
| `/avatariso <url\|name\|uuid>` | Render an isometric full-body in chat | `wardrobeclothes.avatar` |

---

## Admin Commands

### Token Management

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes add <player> <tokens>` | Add tokens to a player | `wardrobeclothes.addtoken` |
| `/clothes remove <player> <tokens>` | Remove tokens from a player | `wardrobeclothes.removetoken` |

**Examples:**
```
/clothes add Steve 100
/clothes remove Alex 50
```

### Player Management

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes <player> <command>` | Execute command on another player | `wardrobeclothes.admin` |
| `/clothes admin delete <player> <outfit>` | Delete a player's saved outfit | `wardrobeclothes.admin` |

**Examples:**
```
/clothes Steve wear shirts/tshirt
/clothes admin delete Alex OldOutfit
```

### Plugin Management

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes reload` | Reload the plugin configuration | `wardrobeclothes.admin` |

---

## Cache Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/clothes cache status` | View cache status | `wardrobeclothes.cache` |
| `/clothes cache stop [player]` | Stop cache operations | `wardrobeclothes.admin` |
| `/clothes cache continue` | Resume cache operations | `wardrobeclothes.admin` |
| `/clothes cache delete <player\|all>` | Delete cached skins | `wardrobeclothes.cache` |

**Examples:**
```
/clothes cache status
/clothes cache delete Steve
/clothes cache delete all
```

---

## Command Aliases

The `/clothes` command has several aliases:
- `/wc`
- `/wardrobeclothes`
- `/cpls`
- `/cps`
- `/clothing`
- `/clothe`
- `/cloth`
- `/skinwardrobe`

The `/npcpreview` command has several aliases:
- `/preview`
- `/npcreview`
- `/wnpc`
- `/warnpc`
- `/clothespreview`

---

## Console Commands

Most commands can be run from console by specifying the player:

```
clothes <player> <command> [args]
clothes cache <subcommand>
```

**Examples:**
```
clothes Steve wear shirts/tshirt
clothes Alex reset
clothes cache status
```

---

## Next Steps

- [Permissions](Permissions) — Full permission list
- [Configuration](Configuration) — Configure plugin settings

---

## Support

Need help? Join our [Discord](https://discord.gg/8FBCfbVG4c)

---

*Last Updated: December 7, 2025*

