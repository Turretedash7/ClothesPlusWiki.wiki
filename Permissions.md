# Permissions

> Complete list of all ClothesPlus permission nodes.

---

## Basic Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.use` | Access to basic clothes commands and wardrobe GUI | op |
| `wardrobeclothes.outfits` | Access to outfit management GUI (`/outfits`) | op |
| `wardrobeclothes.npc` | Use NPC preview feature (`/npcpreview`) | op |
| `wardrobeclothes.avatar` | Use avatar rendering commands | true |

---

## Outfit Commands

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.save` | Save outfits with `/clothes save` | op |
| `wardrobeclothes.load` | Load outfits with `/clothes load` | op |
| `wardrobeclothes.delete` | Delete own outfits with `/clothes delete` | op |
| `wardrobeclothes.reset` | Reset skin/overlays to default | op |
| `wardrobeclothes.refresh` | Refresh player skin | op |

---

## Character Creator

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.create` | Enter character creator mode | op |
| `wardrobeclothes.exit` | Exit character creator mode | op |
| `wardrobeclothes.race` | Use the `/clothes race` command | op |

---

## Overlay Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.overlay.*` | Access to ALL clothing overlays | op |
| `wardrobeclothes.overlay.<path>` | Access to specific overlay (see examples below) | - |

### Overlay Permission Examples

Overlays use dot notation based on folder path:

```
# Full overlay path: shirts/masculine/blackhoodie
# Permission: wardrobeclothes.overlay.shirts.masculine.blackhoodie

# Full overlay path: pants/feminine/jeans
# Permission: wardrobeclothes.overlay.pants.feminine.jeans
```

**Wildcard Examples:**
```yaml
# All shirts
wardrobeclothes.overlay.shirts.*

# All masculine shirts
wardrobeclothes.overlay.shirts.masculine.*

# All pants
wardrobeclothes.overlay.pants.*

# All hats
wardrobeclothes.overlay.hats.*
```

---

## Token Management

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.addtoken` | Add tokens to players | op |
| `wardrobeclothes.removetoken` | Remove tokens from players | op |

---

## Admin Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.admin` | Full admin access, cache management, update notifications | op |
| `wardrobeclothes.admin.delete` | Delete other players' outfits | op |
| `wardrobeclothes.reload` | Reload plugin configuration | op |
| `wardrobeclothes.config.reload` | Reload configuration files | op |
| `wardrobeclothes.mysql` | Database management commands | op |

---

## Cache Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.cache` | Manage cache systems | op |
| `wardrobeclothes.cache.clear` | Clear all caches | op |
| `wardrobeclothes.cache.shared` | Manage shared cache | op |
| `wardrobeclothes.cache.creator` | Manage creator cache | op |
| `wardrobeclothes.cache.baseskin` | Manage base skin cache | op |

---

## Utility Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `wardrobeclothes.overlay.extract` | Extract bundled overlays | op |
| `wardrobeclothes.palette` | Generate and reload color palettes | op |
| `wardrobeclothes.palette.generate` | Generate color palettes | op |
| `wardrobeclothes.palette.reload` | Reload color palettes | op |

---

## Wildcard Permissions

| Permission | Description |
|------------|-------------|
| `wardrobeclothes.*` | All ClothesPlus permissions |
| `wardrobeclothes.overlay.*` | All overlay/clothing access |
| `wardrobeclothes.cache.*` | All cache management permissions |
| `wardrobeclothes.palette.*` | All palette permissions |

---

## LuckPerms Examples

### Basic Player Setup
```bash
/lp group default permission set wardrobeclothes.use true
/lp group default permission set wardrobeclothes.outfits true
/lp group default permission set wardrobeclothes.npc true
```

### VIP with More Clothing
```bash
/lp group vip permission set wardrobeclothes.overlay.shirts.* true
/lp group vip permission set wardrobeclothes.overlay.pants.* true
/lp group vip permission set wardrobeclothes.overlay.hats.* true
```

### Premium with All Clothing
```bash
/lp group premium permission set wardrobeclothes.overlay.* true
/lp group premium permission set wardrobeclothes.save true
/lp group premium permission set wardrobeclothes.load true
```

### Staff/Admin
```bash
/lp group admin permission set wardrobeclothes.* true
```

---

## Permission Plugin Configuration

### LuckPerms (groups.yml)
```yaml
groups:
  default:
    permissions:
      - wardrobeclothes.use
      - wardrobeclothes.npc
  vip:
    permissions:
      - wardrobeclothes.outfits
      - wardrobeclothes.overlay.shirts.*
      - wardrobeclothes.overlay.pants.*
  admin:
    permissions:
      - wardrobeclothes.*
```

### PermissionsEx
```yaml
groups:
  default:
    permissions:
      - wardrobeclothes.use
      - wardrobeclothes.npc
  vip:
    permissions:
      - wardrobeclothes.outfits
      - wardrobeclothes.overlay.*
```

---

## Next Steps

- [Commands](Commands) — Full command reference
- [Configuration](Configuration) — Configure plugin settings

---

## Support

Need help? Join our [Discord](https://discord.gg/8FBCfbVG4c)

---

*Last Updated: December 7, 2025*

