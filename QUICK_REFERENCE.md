# Quick Reference Guide

## Common Tasks

### Change Database Connection
**File**: `Web.config`
```xml
<add key="ConnectionString" value="Data Source=SERVER;Initial Catalog=SecureMessageDB;Integrated Security=True;" />
```

### Change Session Timeout
**File**: `Web.config`
```xml
<sessionState timeout="30" /> <!-- minutes -->
```

### Change Upload File Size Limit
**File**: `Web.config`
```xml
<httpRuntime maxRequestLength="10485760" /> <!-- bytes (10MB default) -->
```

### Add New User Role
1. Update database: `ALTER TABLE Users DROP CONSTRAINT [CK_Users_Role]`
2. Add new constraint with new role
3. Update RegisterViewModel dropdown
4. Create new authorization filter if needed

## Code Locations

### Password Hashing
**File**: `Services/HashService.cs`
- Method: `GenerateSHA256Hash()`

### Steganography
**File**: `Services/SteganographyService.cs`
- Embed: `EmbedMessage()`
- Extract: `ExtractMessage()`

### Database Operations
**File**: `Services/DatabaseService.cs`
- All SQL operations

### Authorization
**Files**: 
- `Filters/AuthorizeSenderAttribute.cs`
- `Filters/AuthorizeReceiverAttribute.cs`

## Testing Credentials

**Default Test Users** (from database script):
- Sender: `sender1` / `password123`
- Receiver: `receiver1` / `password123`

**To create new users:**
1. Use Registration page, OR
2. Insert directly into database (hash password first)

## Image Requirements

- **Formats**: PNG, JPG, JPEG
- **Minimum Size**: 100x100 pixels (recommended)
- **Capacity**: (Width × Height × 3) - 8 bits
- **Example**: 500x500 image ≈ 93,750 characters

## Hash Information

- **Algorithm**: SHA-256
- **Output**: 64-character hexadecimal string
- **Usage**: Password storage, message integrity
- **Comparison**: Case-insensitive

## File Paths

- **Stego Images**: `App_Data/StegoImages/`
- **Temp Files**: `App_Data/Temp/`
- **Database Script**: `Database/CreateDatabase.sql`

## Common Errors & Solutions

### "Cannot connect to database"
- Check SQL Server is running
- Verify connection string
- Test connection in SSMS

### "Access denied to App_Data"
- Set folder permissions
- Ensure IIS_IUSRS has write access

### "Message too long"
- Use larger image
- Shorten message
- Check capacity calculation

### "Image embedding failed"
- Verify image format (PNG/JPG)
- Check image is not corrupted
- Ensure sufficient disk space

## Development Tips

1. **Always test with different image sizes**
2. **Verify hash comparison works correctly**
3. **Test with tampered images**
4. **Check session timeout behavior**
5. **Verify authorization filters work**

## Deployment Checklist

- [ ] Update connection string for production
- [ ] Set proper folder permissions
- [ ] Configure IIS application pool
- [ ] Set up SSL certificate (recommended)
- [ ] Test all functionality
- [ ] Backup database
- [ ] Document production credentials

## Support Files

- `README.md` - Project overview
- `SETUP_GUIDE.md` - Installation instructions
- `PROJECT_SUMMARY.md` - Technical details
- `IMPLEMENTATION_CHECKLIST.md` - Feature checklist

