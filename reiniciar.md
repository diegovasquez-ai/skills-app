---
name: reiniciar
description: Delete all user data and start fresh for testing
---

# /reiniciar - Reset Everything (Complete Data Wipe)

🔄 **DESTRUCTIVE** - Complete reset of all user data for testing from scratch

## Usage

```bash
/reiniciar
```

Deletes **EVERYTHING** - all projects, brands, images, and database records. **Cannot be undone.**

## What it Deletes

### Storage Files
- ✅ All property photos (`photos/`)
- ✅ All brand logos (`logos/`)
- ✅ All generated creatives (`creatives/`)
- ✅ All visual references (`visual-references/`)
- ✅ All base images (`base-images/`)

### Database Records (Complete)
- ✅ All properties/projects
- ✅ All brand profiles
- ✅ All creative batches
- ✅ All generated copies
- ✅ All generated creatives
- ✅ All visual references
- ✅ All property photos

## Result

After `/reiniciar`, you start completely fresh with:
- ✅ Clean database
- ✅ No orphaned files
- ✅ Empty storage buckets
- ✅ Ready for new projects

## Security

- Requires authentication (logged-in user)
- Only affects current user's data
- Logs all deletion actions
- **PERMANENT** - Cannot be recovered

## API Endpoint

Direct API call:
```bash
POST /api/user/clean
```

Response:
```json
{
  "success": true,
  "deletedFiles": 150,
  "deletedRecords": 7,
  "errors": []
}
```

## When to Use

- 🧪 Testing new features from scratch
- 🐛 Debugging issues with fresh data
- 🚀 Preparing for production test
- 📊 Clearing test data

## ⚠️ Important Notes

- **CANNOT BE UNDONE** - Deleted data is gone forever
- All active generations will be stopped
- User account remains (only data is deleted)
- Any pending operations are cancelled
