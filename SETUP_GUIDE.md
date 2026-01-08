# Setup Guide - Secure Message Transmission System

## Step-by-Step Installation

### 1. Prerequisites Installation

- **Visual Studio 2019 or later** with ASP.NET and web development workload
- **SQL Server** (Express or Full version)
- **.NET Framework 4.8** (usually comes with Visual Studio)

### 2. Database Setup

1. Open **SQL Server Management Studio (SSMS)**
2. Connect to your SQL Server instance
3. Open the file: `Database/CreateDatabase.sql`
4. Execute the entire script
5. Verify the database `SecureMessageDB` is created
6. Verify tables `Users` and `Messages` exist
7. Check that sample users are created:
   - sender1 / password123
   - receiver1 / password123

### 3. Project Configuration

1. Open the solution file: `IS project.sln` in Visual Studio
2. Open `Web.config`
3. Locate the `<appSettings>` section
4. Update the connection string:
   ```xml
   <add key="ConnectionString" value="Data Source=YOUR_SERVER_NAME;Initial Catalog=SecureMessageDB;Integrated Security=True;Connect Timeout=30;" />
   ```
   
   **For SQL Server Authentication:**
   ```xml
   <add key="ConnectionString" value="Data Source=YOUR_SERVER_NAME;Initial Catalog=SecureMessageDB;User ID=sa;Password=YOUR_PASSWORD;Connect Timeout=30;" />
   ```

5. Save the file

### 4. Restore NuGet Packages

1. Right-click on the solution in Solution Explorer
2. Select "Restore NuGet Packages"
3. Wait for packages to download

**Required Packages:**
- Microsoft.AspNet.Mvc (5.2.7)
- Microsoft.AspNet.Razor (3.2.7)
- Microsoft.AspNet.WebPages (3.2.7)
- jQuery (3.4.1)
- Bootstrap (4.5.0)

### 5. Create Required Folders

The application needs these folders (they should be created automatically, but verify):

1. `App_Data/StegoImages/` - Stores stego images
2. `App_Data/Temp/` - Temporary file storage

**To create manually:**
- Right-click on project → Add → New Folder
- Create `App_Data` folder
- Inside `App_Data`, create `StegoImages` and `Temp` folders

### 6. Set Folder Permissions

Ensure the `App_Data` folder has write permissions:
1. Right-click `App_Data` folder → Properties
2. Security tab → Edit
3. Add IIS_IUSRS with Write permissions (if using IIS)
4. Or ensure the application pool identity has write access

### 7. Build the Project

1. Press `Ctrl+Shift+B` or go to Build → Build Solution
2. Check for any compilation errors
3. Fix any missing references or using statements

### 8. Run the Application

1. Press `F5` or click the Run button
2. The application should open in your browser
3. Default URL: `http://localhost:8080/` (or port shown in browser)

### 9. Test the Application

#### Test Login:
1. Go to Login page
2. Use test credentials:
   - Username: `sender1`, Password: `password123`
   - Or Username: `receiver1`, Password: `password123`

#### Test Sender Workflow:
1. Login as `sender1`
2. Select a receiver from dropdown
3. Enter a secret message (e.g., "This is a test message")
4. Upload a PNG or JPG image (recommended: at least 200x200 pixels)
5. Click "Embed Message & Send"
6. Verify success message appears

#### Test Receiver Workflow:
1. Login as `receiver1`
2. View inbox - should see messages sent to you
3. Click "Download" to download stego image
4. Click "Verify" on a message
5. Upload the downloaded stego image
6. View verification result

## Troubleshooting

### Error: "Cannot connect to database"
- **Solution**: Check SQL Server is running and connection string is correct

### Error: "Access denied to App_Data folder"
- **Solution**: Set write permissions on App_Data folder

### Error: "Image embedding failed"
- **Solution**: 
  - Ensure image is PNG or JPG format
  - Use a larger image if message is too long
  - Check image is not corrupted

### Error: "Message too long for image"
- **Solution**: 
  - Use a larger image (more pixels = more capacity)
  - Or shorten the message
  - Capacity formula: (Width × Height × 3) - 8 bits

### Error: "NuGet packages not found"
- **Solution**: 
  - Right-click solution → Restore NuGet Packages
  - Or Tools → NuGet Package Manager → Package Manager Console
  - Run: `Update-Package -reinstall`

### Error: "System.Drawing not found"
- **Solution**: 
  - This should be available in .NET Framework
  - Check Target Framework is set to 4.8
  - Rebuild the solution

## Verification Checklist

- [ ] Database created and tables exist
- [ ] Connection string configured correctly
- [ ] NuGet packages restored
- [ ] App_Data folders created
- [ ] Project builds without errors
- [ ] Application runs in browser
- [ ] Can login with test users
- [ ] Can send a message as Sender
- [ ] Can view messages as Receiver
- [ ] Can verify message integrity

## Additional Notes

- **Image Requirements**: PNG or JPG format, minimum 100x100 pixels recommended
- **Message Length**: Depends on image size. A 500x500 image can hold approximately 93,750 characters
- **Session Timeout**: 30 minutes (configurable in Web.config)
- **File Upload Limit**: 10MB (configurable in Web.config)

## Support

For issues or questions:
1. Check the README.md file
2. Review code comments
3. Check Web.config settings
4. Verify database connection

