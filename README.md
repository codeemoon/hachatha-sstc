# Alzheimer Support System - MERN Stack Application

A comprehensive full-stack application designed to support Alzheimer's patients and their caregivers with real-time communication, photo albums, SOS alerts, and more.

## 🚀 Features

### Core Features
- **Dual Role System**: Separate interfaces for patients and caregivers
- **Authentication**: 
  - Email/Password authentication
  - Google OAuth integration
  - Email verification
  - Password reset functionality
- **Real-time Communication**:
  - Socket.IO powered chat
  - Emotion sharing
  - Location sharing
  - SOS alerts
- **Photo Management**:
  - Cloudinary integration for image storage
  - Photo albums with tagging
  - Patient memory albums
- **Patient Details Management**:
  - Medical history
  - Medications tracking
  - Emergency contacts
  - Doctor information

### Technology Stack

**Backend:**
- Node.js & Express.js
- MongoDB with Mongoose
- Socket.IO for real-time features
- JWT authentication
- Cloudinary for image storage
- Nodemailer for email services
- Google OAuth

**Frontend:**
- React 18
- React Router DOM
- Socket.IO Client
- Tailwind CSS
- Axios for API calls
- Google Maps API integration

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas)
- npm or yarn
- Google Cloud Console account (for OAuth)
- Cloudinary account (for image storage)
- Email service credentials (Gmail, SendGrid, etc.)

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd "Hackathon SSTC"
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:

```env
# Server Configuration
PORT=3001
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/alzimerDB

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Frontend URL
FRONTEND_URL=http://localhost:5173

# Email Configuration (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

# Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

### 3. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend` directory:

```env
VITE_API_BASE_URL=http://localhost:3001/api/v1
VITE_WS_URL=http://localhost:3001
VITE_GOOGLE_CLIENT_ID=your-google-client-id
```

## 🚀 Running the Application

### Start MongoDB

Make sure MongoDB is running:

```bash
# If installed locally
mongod

# Or if using MongoDB Atlas, ensure connection string is correct in .env
```

### Start Backend Server

```bash
cd backend
npm run dev
```

The backend will run on `http://localhost:3001`

### Start Frontend Server

```bash
cd frontend
npm run dev
```

The frontend will run on `http://localhost:5173`

## 📱 Usage

### For Patients:
1. Register/Login with email or Google
2. Complete profile with medical details
3. Upload photos to memory album
4. Chat with caregivers
5. Share location and emotions
6. Trigger SOS alerts if needed

### For Caregivers:
1. Register/Login with email or Google
2. Access caregiver dashboard
3. View and respond to SOS alerts
4. Chat with patients
5. View patient albums and details
6. Manage multiple patients

## 🔧 API Endpoints

See [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) for complete API documentation.

### Authentication
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Login user
- `POST /api/v1/auth/google-auth` - Google OAuth
- `GET /api/v1/auth/verify-email` - Verify email
- `POST /api/v1/auth/resend-verification` - Resend verification email
- `POST /api/v1/auth/forgot-password` - Request password reset
- `POST /api/v1/auth/reset-password` - Reset password
- `GET /api/v1/auth/verify-token` - Verify JWT token

### Photos
- `POST /api/v1/photos/upload` - Upload photo
- `GET /api/v1/photos/patient/:patientId` - Get patient photos
- `GET /api/v1/photos/:photoId` - Get single photo
- `PUT /api/v1/photos/:photoId` - Update photo
- `DELETE /api/v1/photos/:photoId` - Delete photo
- `GET /api/v1/photos/tags/:patientId` - Get photo tags

### Chat
- `POST /api/v1/chat/chats/start` - Start chat
- `GET /api/v1/chat/chats` - Get user chats
- `GET /api/v1/chat/chats/:chatId/messages` - Get chat messages
- `POST /api/v1/chat/messages` - Send message (HTTP fallback)

### Patient Details
- `GET /api/v1/patient-details/:patientId?` - Get patient details
- `PUT /api/v1/patient-details` - Update patient details

### SOS Alerts
- `POST /api/v1/sos` - Create SOS alert
- `GET /api/v1/sos` - Get SOS alerts
- `PUT /api/v1/sos/:alertId/acknowledge` - Acknowledge alert
- `PUT /api/v1/sos/:alertId/resolve` - Resolve alert

## 🔌 Socket.IO Events

### Client to Server:
- `send_message` - Send chat message
- `send_emotion` - Send emotion update
- `share_location` - Share location
- `sos_alert` - Trigger SOS alert
- `typing` - Typing indicator
- `stop_typing` - Stop typing indicator
- `join_chat` - Join chat room
- `leave_chat` - Leave chat room

### Server to Client:
- `new_message` - New message received
- `sos_alert` - SOS alert notification (caregivers)
- `user_typing` - User typing indicator
- `user_stop_typing` - User stopped typing
- `error` - Error message

## 🗄️ Database Models

- **User**: Patient and caregiver accounts
- **PatientDetail**: Medical information and details
- **Photo**: Patient photo album entries
- **Chat**: Chat conversations
- **Message**: Chat messages with types (text, emotion, location, sos)
- **SOSAlert**: Emergency alerts

## 🚢 Deployment

### Backend Deployment (Heroku/Railway/Render)

1. Set all environment variables in your hosting platform
2. Ensure MongoDB connection string is correct
3. Deploy:

```bash
cd backend
git push heroku main
```

### Frontend Deployment (Vercel/Netlify)

1. Set environment variables in your hosting platform
2. Update `VITE_API_BASE_URL` to your backend URL
3. Update `VITE_WS_URL` to your backend WebSocket URL
4. Deploy:

```bash
cd frontend
npm run build
# Upload dist folder or connect to Git
```

### Environment Variables for Production

Update all URLs to production URLs:
- `FRONTEND_URL` in backend `.env`
- `VITE_API_BASE_URL` in frontend `.env`
- `VITE_WS_URL` in frontend `.env`

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Email verification
- CORS configuration
- Input validation
- Error handling middleware
- Secure file uploads

## 📝 Testing

```bash
# Backend tests (if implemented)
cd backend
npm test

# Frontend tests (if implemented)
cd frontend
npm test
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

For support, email support@example.com or create an issue in the repository.

## 📚 Additional Documentation

- [API Documentation](./API_DOCUMENTATION.md)
- [Setup Guide](./SETUP.md)
- [Changes Log](./CHANGES.md)

## 🎯 Future Enhancements

- [ ] Video call integration
- [ ] Medication reminders
- [ ] Appointment scheduling
- [ ] Activity tracking
- [ ] Family member access
- [ ] Mobile app (React Native)
- [ ] AI-powered memory assistance
- [ ] Voice messages

---

**Built with ❤️ for Alzheimer's support**

