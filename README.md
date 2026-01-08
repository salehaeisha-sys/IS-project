# Secure Message Transmission Using Steganography and Hash Verification

## Project Overview

This is a complete ASP.NET Core MVC (.NET 8) web application that implements secure message transmission using:
- **LSB (Least Significant Bit) Steganography** - Hides secret messages in images
- **SHA-256 Hash Verification** - Ensures message integrity
- **Role-based Authentication** - Sender and Receiver roles

## Features

1. **Authentication & Authorization**
   - User Registration and Login
   - SHA-256 password hashing
   - Session-based authentication
   - Role-based access control (Sender/Receiver)

2. **Sender Module**
   - Select receiver from dropdown
   - Enter secret message
   - Upload cover image (PNG/JPG)
   - Embed message using LSB steganography
   - Generate SHA-256 hash
   - Save stego image and metadata

3. **Receiver Module**
   - View received messages
   - Download stego images
   - Upload stego image for verification
   - Extract hidden message
   - Verify message integrity using hash comparison
   - Display verification result

## Prerequisites

- .NET 8.0 SDK
- SQL Server (Express or Full)

## Database Setup

1. Open SQL Server Management Studio (SSMS)
2. Execute the script: `Database/CreateDatabase.sql`
3. This will create:
   - Database: `SecureMessageDB`
   - Tables: `Users`, `Messages`
   - Sample test users (sender1/receiver1 with password: password123)

## Configuration

1. Open `appsettings.json`
2. Update the connection string:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Data Source=YOUR_SERVER;Initial Catalog=SecureMessageDB;Integrated Security=True;TrustServerCertificate=True;"
   }
   ```
   (Replace `YOUR_SERVER` with your SQL Server instance, e.g., `localhost` or `.\SQLEXPRESS`)

3. Ensure the `StegoImagePath` is set correctly in `appsettings.json`.

## Project Structure

```
IS project/
├── Controllers/      # Application logic (MVC Controllers)
├── Models/           # Data models and View models
├── Services/         # Business logic (Hash, Steganography, Database)
├── Filters/          # Custom authorization filters
├── Views/            # Razor views (UI)
├── Database/         # SQL scripts
├── App_Data/         # Data storage (Images)
├── Program.cs        # Application entry point and configuration
├── appsettings.json  # Configuration settings
└── IS project.csproj # Project file (.NET 8)
```

## How to Run

1. Open terminal in the project folder
2. Run `dotnet restore`
3. Run `dotnet build`
4. Ensure SQL Server is running and database is created (see Database Setup)
5. Run `dotnet run`
6. Open browser at the URL shown (usually `http://localhost:5000` or `https://localhost:5001`)

## Testing

### Test Users (created by database script)
- **Sender**: username=`sender1`, password=`password123`
- **Receiver**: username=`receiver1`, password=`password123`

### Workflow

1. **Register/Login** as a Sender
2. **Send Message**:
   - Select a receiver
   - Enter secret message
   - Upload cover image
   - Click "Embed Message & Send"
3. **Login** as the Receiver
4. **View Inbox** - See all received messages
5. **Download** the stego image
6. **Verify Message**:
   - Click "Verify" on a message
   - Upload the downloaded stego image
   - View verification result

## Technical Details

### LSB Steganography
- Embeds message bits in the least significant bit of RGB channels
- Uses 8-bit delimiter (00000000) to mark message end
- Supports PNG and JPG images
- Maximum capacity: (Width × Height × 3) - 8 bits

### SHA-256 Hashing
- Used for password storage
- Used for message integrity verification
- Case-insensitive hash comparison

### Security Features
- Password hashing (SHA-256)
- Session management
- Role-based authorization
- Access control (users can only see their own messages)
- Anti-forgery tokens
- Input validation

## Important Notes

- This is a .NET 8 application (migrated from .NET Framework).
- Ensure `App_Data` folder has write permissions.
- Stego images are saved as PNG format.

## Troubleshooting

1. **Database Connection Error**
   - Check SQL Server is running
   - Verify connection string in `appsettings.json`
   - Ensure database exists

2. **Image Upload Fails**
   - Check `App_Data` folder permissions
   - Verify file size is within limits
   - Ensure image format is PNG/JPG

3. **Steganography Errors**
   - Message too long for image size
   - Use larger images or shorter messages
   - Check image is not corrupted

## Academic Use

This project is designed for academic purposes.
