---
name: clean
description: Delete all user data from storage and database (legacy - use /reiniciar)
---

# /clean - Clean User Data (Deprecated)

⚠️ **DEPRECATED** - Use `/reiniciar` instead for complete data reset

This skill is kept for backward compatibility. It performs the same function as `/reiniciar`.

## What it Does

- ✅ Deletes all images from storage
- ✅ Clears all database records
- ✅ Removes all projects and brands
- ✅ Wipes all creatives and batches

## Recommended Alternative

Use `/reiniciar` instead - it's the same function with clearer naming.

```bash
/reiniciar
```

## API Endpoint

```bash
POST /api/user/clean
```
