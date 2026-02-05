# 🏥 HealthShare - AI-Powered Unified Health Platform

A comprehensive healthcare management system with blockchain-lite security, AI-powered features, and real-time video consultations.

## ✨ Features

### 🔐 Authentication & Security
- **Dual Portal System**: Separate interfaces for Citizens and Doctors
- **JWT Authentication**: Secure token-based authentication
- **Blockchain-Lite Records**: SHA256 hash chaining for tamper-proof medical records
- **Emergency Access**: QR code-based emergency access without login

### 🤖 AI-Powered Features
- **AI Health Assistant**: Context-aware chatbot with prescription capabilities
  - Suggests medications with dosages
  - Analyzes patient history from database
  - Provides treatment recommendations
  - 3D animated sphere shows AI thinking state
- **AI Clinical Note Generator**: Auto-generates professional medical notes for doctors
- **Powered by Groq**: Ultra-fast responses using Llama 3.3 70B

### 📹 Video Consultations
- **LiveKit Integration**: Real-time video/audio consultations
- **Screen Sharing**: Share medical reports during consultation
- **Room-based System**: Simple room ID sharing for easy joining
- **Professional UI**: Beautiful gradient interface with one-click room ID copying

### 👤 Citizen Portal
- **Dashboard**: View medical history with blockchain verification badges
- **Consent Manager**: Control which doctors can access your records
- **Access Logs**: Track who viewed your medical data
- **Emergency QR Code**: Generate secure emergency access tokens
- **Video Consultation**: Join doctor consultations via room ID
- **AI Chatbot**: Get health advice and medication suggestions

### 👨‍⚕️ Doctor Portal
- **AI Note Generator**: Generate clinical notes from symptoms/diagnosis
- **Patient Search**: Find patients and request access to records
- **Video Calls**: Start video consultations with patients
- **Consultation History**: View past consultations with statistics
- **AI Assistant**: Same chatbot available for medical queries

### 🎨 Modern UI/UX
- **Tailwind CSS**: Responsive, modern design
- **Shadcn UI**: Accessible, high-quality components
- **Three.js**: 3D graphics for AI visualization
- **Anime.js**: Smooth animations and transitions
- **Dark Mode**: Full dark mode support

## 🛠️ Tech Stack

### Frontend
- **Next.js 16** (App Router)
- **React 19**
- **TypeScript**
- **Tailwind CSS v4**
- **Shadcn UI**
- **Three.js** (3D graphics)
- **Anime.js** (animations)
- **LiveKit React Components** (video)
- **Zustand** (state management)

### Backend
- **Node.js** with Express
- **Supabase** (PostgreSQL database)
- **LiveKit Server SDK** (video infrastructure)
- **Groq API** (AI/LLM)
- **JWT** (authentication)
- **Crypto** (SHA256 hashing)

## 📦 Installation

### Prerequisites
- Node.js 18+ and npm
- Supabase account
- Groq API key
- LiveKit account

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd health-app
```

### 2. Backend Setup
```bash
cd health-backend
npm install

# Create .env file
cp .env.example .env
# Edit .env with your credentials:
# SUPABASE_URL=your_supabase_url
# SUPABASE_KEY=your_supabase_key
# JWT_SECRET=your_secret_key
# GROQ_API_KEY=your_groq_key
# LIVEKIT_URL=your_livekit_url
# LIVEKIT_API_KEY=your_livekit_key
# LIVEKIT_API_SECRET=your_livekit_secret

# Run database migrations
# Execute schema.sql in your Supabase SQL editor

# Start backend
npm run dev
```

### 3. Frontend Setup
```bash
cd health-frontend
npm install

# Start frontend
npm run dev
```

### 4. Access the Application
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:8000

## 🔑 Demo Credentials

### Citizen Login
- **ABHA ID**: `12-3456-7890-0000`
- **Password**: `password123`

### Doctor Login
- **License ID**: `DOC-88219`
- **Password**: `password123`

## 🚀 Usage Guide

### For Patients (Citizens)

1. **Login** with your ABHA ID
2. **View Medical History** on the dashboard
3. **Manage Consent** - Control doctor access via Consent Manager
4. **Track Access** - See who viewed your records in Access Logs
5. **Generate Emergency QR** - Create emergency access token
6. **Chat with AI** - Click floating bot icon for health advice
7. **Join Video Call** - Use "Video Consultation" to join doctor's call

### For Doctors

1. **Login** with your License ID
2. **Generate AI Notes** - Use AI Note Generator on dashboard
3. **Search Patients** - Find patients via Patient Search
4. **Start Video Call** - Click green "Start Video Call" button
5. **Share Room ID** - Copy room ID from purple banner and send to patient
6. **View History** - Check Recent Consultations for past visits

## 📁 Project Structure

```
health-app/
├── health-backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── chatController.js
│   │   │   ├── aiController.js
│   │   │   └── meetingController.js
│   │   ├── routes/
│   │   ├── middleware/
│   │   └── index.js
│   ├── schema.sql
│   └── package.json
│
└── health-frontend/
    ├── src/
    │   ├── app/
    │   │   ├── citizen/
    │   │   ├── doctor/
    │   │   ├── consultation/
    │   │   └── emergency/
    │   ├── components/
    │   ├── services/
    │   └── store/
    └── package.json
```

## 🔒 Security Features

1. **Blockchain-Lite**: SHA256 hash chaining prevents record tampering
2. **JWT Tokens**: Secure authentication with expiration
3. **Access Control**: Role-based permissions (citizen/doctor)
4. **Audit Logs**: All record access is logged
5. **Consent Management**: Patients control data access
6. **Emergency Tokens**: Time-limited, signed emergency access

## 🎯 Key Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user

### AI Features
- `POST /api/chat` - AI health assistant
- `POST /api/ai/generate-note` - Generate clinical notes

### Video Consultation
- `POST /api/meeting/create` - Create consultation room
- `POST /api/meeting/join` - Join consultation room

### Citizen
- `GET /api/citizen/records` - Get medical records
- `POST /api/citizen/emergency-token` - Generate emergency token

### Doctor
- `GET /api/doctor/patients` - Search patients
- `GET /api/doctor/consultations` - Get consultation history

## 🌐 Deployment

### Backend (Railway/Render)
1. Push code to GitHub
2. Connect repository to Railway/Render
3. Add environment variables
4. Deploy

### Frontend (Vercel)
1. Push code to GitHub
2. Import project to Vercel
3. Add environment variables
4. Deploy

## 📝 Environment Variables

### Backend (.env)
```env
SUPABASE_URL=
SUPABASE_KEY=
PORT=8000
JWT_SECRET=
GROQ_API_KEY=
LIVEKIT_URL=
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=
```

### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_LIVEKIT_URL=
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - feel free to use this project for learning or commercial purposes.

## 🙏 Acknowledgments

- **Groq** for ultra-fast AI inference
- **LiveKit** for video infrastructure
- **Supabase** for database hosting
- **Shadcn** for beautiful UI components

## 📞 Support

For issues or questions, please open an issue on GitHub.

---

**Built with ❤️ for better healthcare access**
