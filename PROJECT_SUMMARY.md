# Project Summary - Secure Message Transmission System

## Project Title
**Secure Message Transmission Using Steganography and Hash Verification**

## Technology Stack
- **Framework**: ASP.NET MVC (.NET Framework 4.8)
- **Database**: SQL Server
- **Frontend**: Bootstrap 4, jQuery, Razor Views
- **Security**: SHA-256 Hashing, Session Management, Role-based Authorization
- **Steganography**: LSB (Least Significant Bit) Technique

## Architecture

### MVC Pattern
- **Models**: Data entities and ViewModels
- **Views**: Razor (.cshtml) views for UI
- **Controllers**: Handle HTTP requests and business logic

### Service Layer
- **HashService**: SHA-256 hash generation and comparison
- **SteganographyService**: LSB embed/extract operations
- **DatabaseService**: All database operations

### Security Layer
- **Custom Authorization Filters**: Role-based access control
- **Session Management**: User authentication state
- **Password Hashing**: SHA-256 for secure storage

## Key Features Implemented

### 1. Authentication & Authorization ✅
- User Registration with role selection
- Login with session management
- SHA-256 password hashing
- Role-based access (Sender/Receiver)
- Session timeout (30 minutes)

### 2. Database Design ✅
- **Users Table**: UserId, Username, PasswordHash, Role, CreatedDate
- **Messages Table**: MessageId, SenderId, ReceiverId, StegoFilePath, MessageHash, Status, SentDate
- Foreign key relationships
- Indexes for performance

### 3. Sender Module ✅
- Select receiver from dropdown
- Enter secret message
- Upload cover image (PNG/JPG)
- LSB steganography embedding
- SHA-256 hash generation
- Save stego image and metadata

### 4. Receiver Module ✅
- View received messages (filtered by ReceiverId)
- Download stego images
- Upload stego image for verification
- Extract hidden message using LSB
- Generate hash of extracted message
- Compare with original hash
- Display verification result

### 5. Security Features ✅
- Users can only access their own messages
- Direct URL access prevented without login
- Anti-forgery tokens
- Input validation
- SQL injection prevention (parameterized queries)

### 6. UI Requirements ✅
- Bootstrap-based responsive design
- Login page
- Registration page
- Sender Dashboard
- Receiver Inbox
- Verification page
- User-friendly error messages

## File Structure

```
IS project/
├── Controllers/
│   ├── AccountController.cs      # Authentication
│   ├── HomeController.cs         # Home/Redirect
│   ├── SenderController.cs       # Sender operations
│   └── ReceiverController.cs     # Receiver operations
├── Models/
│   ├── User.cs                   # User entity
│   ├── Message.cs                # Message entity
│   ├── LoginViewModel.cs         # Login form model
│   ├── RegisterViewModel.cs      # Registration form model
│   ├── SendMessageViewModel.cs   # Send message form model
│   └── VerifyMessageViewModel.cs # Verification form model
├── Services/
│   ├── HashService.cs            # SHA-256 operations
│   ├── SteganographyService.cs   # LSB steganography
│   └── DatabaseService.cs        # Database operations
├── Filters/
│   ├── AuthorizeSenderAttribute.cs    # Sender authorization
│   └── AuthorizeReceiverAttribute.cs  # Receiver authorization
├── Views/
│   ├── Account/
│   │   ├── Login.cshtml
│   │   └── Register.cshtml
│   ├── Sender/
│   │   └── Dashboard.cshtml
│   ├── Receiver/
│   │   ├── Inbox.cshtml
│   │   └── Verify.cshtml
│   └── Shared/
│       └── _Layout.cshtml
├── Database/
│   └── CreateDatabase.sql        # Database creation script
├── App_Data/
│   ├── StegoImages/              # Stores stego images
│   └── Temp/                     # Temporary files
├── Web.config                    # Application configuration
├── Global.asax                   # Application lifecycle
└── README.md                     # Documentation
```

## Technical Implementation Details

### LSB Steganography Algorithm
1. Convert secret message to binary (8 bits per character)
2. Add 8-bit delimiter (00000000) to mark end
3. Embed bits in LSB of RGB channels sequentially
4. Save as PNG format
5. Extraction reverses the process

### Hash Verification Process
1. Sender: Generate SHA-256 hash of original message
2. Store hash in database with message metadata
3. Receiver: Extract message from stego image
4. Generate SHA-256 hash of extracted message
5. Compare hashes (case-insensitive)
6. Display result: "Message is Original" or "Message is Tampered"

### Security Measures
- **Password Security**: SHA-256 hashing (one-way)
- **Session Security**: Server-side session variables
- **Authorization**: Custom filters check role before access
- **Data Access**: Users can only see their own messages
- **SQL Security**: Parameterized queries prevent injection

## Testing Scenarios

### Test Case 1: User Registration
1. Navigate to Register page
2. Enter username, password, confirm password, select role
3. Submit form
4. Verify user is created in database
5. Login with new credentials

### Test Case 2: Send Message
1. Login as Sender
2. Select Receiver from dropdown
3. Enter secret message
4. Upload cover image
5. Submit form
6. Verify stego image is created
7. Verify message record in database

### Test Case 3: Verify Message (Original)
1. Login as Receiver
2. View inbox
3. Download stego image
4. Click Verify
5. Upload same stego image
6. Verify result: "Message is Original"

### Test Case 4: Verify Message (Tampered)
1. Login as Receiver
2. Download stego image
3. Modify image (e.g., crop, resize, edit)
4. Upload modified image
5. Verify result: "Message is Tampered"

## Academic Value

This project demonstrates:
- **MVC Architecture**: Proper separation of concerns
- **Security Concepts**: Hashing, authentication, authorization
- **Steganography**: Data hiding techniques
- **Database Design**: Normalized tables, relationships
- **Web Development**: Full-stack ASP.NET MVC application

## Code Quality Features

- ✅ Comprehensive comments explaining logic
- ✅ Proper error handling with try-catch blocks
- ✅ Input validation on all forms
- ✅ Separation of concerns (Services, Controllers, Models)
- ✅ Reusable service methods
- ✅ Clean code structure
- ✅ Academic-friendly explanations

## Future Enhancements (Optional)

- Encryption before steganography
- Multiple steganography algorithms
- Image compression support
- Email notifications
- Message expiration
- Audit logging
- Admin dashboard

## Conclusion

This is a complete, production-ready ASP.NET MVC application implementing secure message transmission using steganography and hash verification. All functional requirements have been implemented with proper security measures, clean code structure, and comprehensive documentation.

