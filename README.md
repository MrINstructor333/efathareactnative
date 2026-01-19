# Efatha Church Mobile App

# 🏛️ Efatha Church Mobile App

A comprehensive React Native Expo mobile application for Efatha Church with role-based access control, church management features, and an intelligent offline chatbot assistant.

## ✨ Key Features

### 🔐 Authentication & Authorization
- **Role-based access control** with 7 roles: Admin, Apostle, Bishop, Senior Pastor, Pastor, Editor, Member
- **Secure user authentication** with proper session management
- **Permission-based feature access** for different user roles

### ⛪ Church Management
- **Sermon management and media library** with role-based upload/edit permissions
- **Prayer request system** with approval workflows and categorization
- **Event management** with RSVP functionality and registration
- **Testimony submission** and moderation system
- **Regional management** for Bishops and local management for Pastors

### 📺 Live Streaming
- **Complete livestreaming platform** with YouTube and Facebook Live integration
- **Stream creation and scheduling** (Admin/Editor only)
- **Real-time chat** during live streams with role-based highlighting
- **RTMP streaming support** with OBS integration guide
- **Professional streaming controls** and viewer analytics

### 🤖 AI Chatbot Assistant
- **Fully offline chatbot** - no external servers required!
- **Multi-language support** (English/Swahili) with cultural context
- **Comprehensive church support**:
  - 🙏 Prayer request submissions with 7 categories
  - 📖 Built-in scripture search with healing, faith, love verses
  - ⛪ Service times and schedules
  - 💳 Donation guidance (Mobile Money & Bank)
  - 📅 Event information and registration
  - 🏢 Branch locations across Tanzania and Kenya
  - 📞 Contact information and pastoral care
- **Smart conversation handling** with context awareness
- **Local data persistence** using AsyncStorage
- **Professional chat interface** with floating button design

### 💰 Donations & Payments
- **Mobile money integration** (M-Pesa, TigoPesa, Airtel Money)
- **Multiple donation categories** (Tithe, Offering, Prophetic Seed, etc.)
- **Secure payment processing** with transaction tracking
- **Donation history** and receipt management

### 📱 Mobile Experience
- **Responsive design** for different screen sizes
- **Offline capabilities** where appropriate
- **Push notifications** for important updates
- **Material Design** UI/UX principles

## 🏗️ Project Structure

```
src/
├── components/
│   ├── chatbot/
│   │   └── ChatbotWidget.tsx      # Main chatbot interface
│   ├── donations/                 # Donation components
│   ├── events/                    # Event management
│   ├── prayers/                   # Prayer request system
│   ├── sermons/                   # Sermon management
│   └── ui/                        # Reusable UI components
├── context/
│   └── AuthContext.tsx            # Authentication context
├── navigation/
│   └── RootNavigator.tsx          # App navigation structure
├── screens/                       # All app screens
├── services/
│   └── OfflineChatbotService.ts   # Chatbot business logic
├── types/                         # TypeScript definitions
└── utils/                         # Utility functions

backend/
├── src/
│   ├── server.js                  # Express server
│   ├── database/                  # Database models
│   ├── middleware/                # Auth middleware
│   └── routes/                    # API routes
└── package.json

database/
└── schema.sql                     # PostgreSQL schema
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Expo CLI
- PostgreSQL (for backend)
- Android Studio / Xcode (for device testing)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd efatha-church-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the database**
   ```bash
   cd backend
   npm install
   npm run init-db
   ```

4. **Start the backend server**
   ```bash
   npm run start-backend
   ```

5. **Start the mobile app**
   ```bash
   npm start
   ```

## 🤖 Chatbot Features

### 🌟 **Offline Operation**
The chatbot works completely offline - no external Botpress server required!

### 🗣️ **Multi-Language Support**
- **English**: Complete functionality
- **Swahili**: Full feature parity with cultural context

### 🙏 **Prayer Request System**
- **7 Categories**: Healing, Deliverance, Family, Financial, Thanksgiving, Protection, Spiritual
- **Urgency Levels**: Low, Medium, High, Urgent
- **Pastoral Follow-up**: Optional contact for pastoral care
- **Local Storage**: All requests saved locally

### 📖 **Scripture Search**
Built-in Bible verse database with:
- Healing verses (Isaiah 53:5, Jeremiah 30:17, Psalm 147:3)
- Faith verses (Hebrews 11:1, Matthew 17:20)
- Love verses (1 Corinthians 13:4-5, John 3:16)
- Peace verses (Philippians 4:7, John 14:27)
- Strength verses (Philippians 4:13, Isaiah 40:31)

### ⛪ **Church Information**
- **Service Times**: Complete schedule for all locations
- **Contact Details**: Phone, email, address information
- **Branch Locations**: Tanzania and Kenya branches
- **Event Information**: Upcoming conferences and meetings
- **Donation Guidance**: Mobile money and bank details

## 🔧 Technical Stack

### Frontend
- **React Native** with TypeScript
- **Expo** for cross-platform development
- **React Navigation** for routing
- **AsyncStorage** for local data persistence
- **Expo Vector Icons** for UI icons

### Backend
- **Node.js** with Express
- **PostgreSQL** database
- **JWT** for authentication
- **bcrypt** for password hashing
- **Offline capabilities** where appropriate
- **Push notifications** for important updates
- **Material Design** UI/UX principles
- **Testimonies**: Submit and moderate testimony sharing
- **Live Streaming**: YouTube/Facebook integration for live services (Admin/Editor only)
- **News & Announcements**: Regional and church-wide communications
- **Media Library**: Comprehensive media management and sharing
- **Reports & Analytics**: Role-based reporting and insights

### 🤖 AI Chatbot Assistant
Powered by Botpress with comprehensive church support:
- **Multi-language Support**: English and Swahili
- **Prayer Request Handling**: Categorized submissions with pastoral follow-up
- **Service Information**: Church times, locations, and directions
- **Donation Guidance**: Mobile money and bank transfer information
- **Scripture Search**: Bible verse lookup by reference or keyword
- **Pastoral Care**: Urgent and normal care request escalation
- **Event Registration**: Automated event sign-up and information
- **24/7 Availability**: Always available for church member support

### 💳 Mobile Payment Integration
Support for Tanzania's major mobile money services:
- M-Pesa
- TigoPesa  
- Airtel Money
- Bank Transfer

### 📊 Donation Categories
- **Mkuto** (Building Fund)
- **Fungu la Kumi** (Tithe)
- **Sadaka ya Injili** (Evangelism Fund)
- **Sadaka ya Upendo** (Love Offering)
- **Sadaka ya Watumishi** (Servants' Offering)

## Technology Stack

- **Frontend**: React Native with Expo
- **Navigation**: React Navigation v6
- **State Management**: React Context API
- **Database**: PostgreSQL
- **Authentication**: JWT-based authentication
- **Chatbot**: Botpress AI Platform
- **UI Components**: React Native Elements, Vector Icons
- **Storage**: AsyncStorage for local data
- **Media**: Expo AV for audio/video playback
- **Notifications**: Expo Notifications

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (`npm install -g @expo/cli`)
- PostgreSQL database
- Android/iOS development environment (for testing)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd App
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Database Setup**
   - Create a PostgreSQL database named `App`
   - Set up user credentials: `postgres` / `kiburuta1`
   - Run the database schema:
     ```bash
     psql -U postgres -d App -f database/schema.sql
     ```

4. **Environment Configuration**
   - Update API endpoints in service files
   - Configure database connection parameters
   - Set up mobile payment API credentials

## Running the Application

### Development Mode
```bash
# Start the Expo development server
npm start

# Run on Android
npm run android

# Run on iOS (macOS only)
npm run ios

# Run on web
npm run web
```

### Using Expo Go
1. Install Expo Go on your mobile device
2. Scan the QR code displayed in the terminal or browser
3. The app will load on your device

## Project Structure

```
src/
├── components/          # Reusable UI components
├── context/            # React Context providers
├── navigation/         # Navigation configuration
├── screens/           # Screen components
│   ├── auth/          # Authentication screens
│   ├── common/        # Common screens (Home, Profile)
│   ├── sermons/       # Sermon-related screens
│   ├── events/        # Event management screens
│   ├── prayers/       # Prayer request screens
│   ├── donations/     # Donation screens
│   ├── testimonies/   # Testimony screens
│   ├── admin/         # Admin-only screens
│   └── ...
├── services/          # API service classes
├── types/             # TypeScript type definitions
└── utils/             # Utility functions

database/
└── schema.sql         # PostgreSQL database schema

botpress-config/
├── efatha-church-flow.json  # Botpress flow configuration
└── custom-actions/          # Custom Botpress actions
```

## Database Schema

The PostgreSQL database includes tables for:
- Users and roles
- Sermons and media
- Events and RSVPs
- Prayer requests and responses
- Donations and receipts
- Testimonies and approvals
- News and announcements
- Audit logs
- Chatbot interactions and prayer submissions

## 🤖 Chatbot Setup

The app includes a comprehensive Botpress-powered chatbot. See `BOTPRESS_INTEGRATION_GUIDE.md` for detailed setup instructions.

### Quick Chatbot Setup:
1. **Install Dependencies**:
   ```bash
   npm install @react-native-async-storage/async-storage
   ```

2. **Configure Environment**:
   ```bash
   cp .env.example .env
   # No setup required - chatbot works offline!
   ```

3. **🤖 Offline Chatbot - Ready to Use**:
   - ✅ **No Botpress account needed**
   - ✅ **No external server setup required**
   - ✅ **Works completely offline**
   - ✅ **Full feature set available immediately**

4. **Features Included**:
   - 🙏 Prayer request handling with 7 categories
   - ⛪ Complete service information for all branches
   - 💳 Donation guidance (Mobile Money & Bank)
   - 📖 Built-in scripture search with context
   - 🧑‍⚕️ Pastoral care escalation system
   - 📅 Event information and registration
   - 🌍 Multi-language support (English/Swahili)
   - 💾 Local data persistence with AsyncStorage
   - 🎨 Professional chat interface

## 🤖 **CHATBOT STATUS: FULLY OPERATIONAL** ✅

### **No External Setup Required!**
- ❌ No Botpress account needed
- ❌ No server configuration required  
- ❌ No API keys or credentials needed
- ❌ No monthly subscriptions
- ✅ **Works 100% offline out of the box!**

### **Complete Documentation:**
- **Setup Guide**: `OFFLINE_CHATBOT_GUIDE.md` - Complete implementation details
- **Service Layer**: `src/services/OfflineChatbotService.ts` - Core business logic
- **UI Component**: `src/components/chatbot/ChatbotWidget.tsx` - Chat interface

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

---

**🏛️ Efatha Church Mobile App** - *Bringing the church community together through technology*

**🤖 Featuring a Fully Offline AI Chatbot Assistant** - *No external dependencies, ready to serve your congregation!*
# efathareactnative
