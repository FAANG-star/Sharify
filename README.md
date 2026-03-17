# Sharify

<p align="center">
  <img src="assets/sharifyLogo.png" alt="Sharify Logo" width="120"/>
</p>

Sharify is a mobile application focused on preventing product and food waste by connecting people in need. Join the community to create cards describing items or food you're willing to give away, or browse available items to find anything you need!

## Overview

Sharify enables users to share and receive items across multiple categories, reducing waste and building community connections. The app provides a seamless experience for posting items, browsing available goods, communicating with other users, and participating in community discussions.

## Features

### Core Functionality

- **Multi-Category Item Sharing**: Share and discover items across four main categories:
  - 🍎 **Food** - Share surplus food with expiry dates, quantities, and pickup times
  - 📚 **Books** - Exchange books with details about type and condition
  - 👕 **Clothes** - Give away clothing with size, gender, and category information
  - 💻 **Tech** - Share technology items with type specifications

- **User Authentication**: Secure sign-in system with multiple options:
  - Email/password authentication
  - Google Sign-In integration (ready)
  - Apple Sign-In integration (ready)
  - Phone number verification with SMS codes

- **Real-Time Messaging**: Direct messaging system to connect donors and recipients
  - Recent chats overview
  - One-on-one conversations
  - New conversation initiation

- **Community Forum**: Engage with the community through:
  - Post creation with images and descriptions
  - Comments and replies
  - Popular and newest post sorting
  - Like and interaction system

- **User Profiles**: Personalized user experience with profile management

- **Onboarding Experience**: Interactive tutorial for new users explaining app features

### Technical Features

- **Real-time Updates**: Firebase Firestore integration for live data synchronization
- **Image Management**: Upload and crop images for items and posts
- **Location Sharing**: Add location information to items for easy pickup coordination
- **Smooth Animations**: Material Design transitions and animations throughout the app

## Tech Stack

### Framework & Language
- **Flutter** - Cross-platform mobile development framework
- **Dart** - Programming language (SDK: >=2.7.0 <3.0.0)

### Backend & Services
- **Firebase Core** (v0.5.0) - Firebase SDK initialization
- **Firebase Auth** (v0.18.0+1) - User authentication
- **Cloud Firestore** (v0.14.3) - NoSQL cloud database
- **Firebase Storage** (v5.2.0) - Cloud storage for images

### Key Dependencies
- **Provider** (v4.3.2+1) - State management
- **Google Sign In** (v4.5.6) - Google authentication
- **Image Picker** (v0.6.7+17) - Select images from gallery/camera
- **Image Cropper** (v1.0.2) - Crop and edit images
- **Permission Handler** (v5.0.1+1) - Handle device permissions
- **Convex Bottom Bar** (v2.6.0) - Custom bottom navigation
- **Intro Slider** (v2.3.3) - Onboarding screens
- **Animations** (v1.1.2) - Material Design animations
- **Flutter SpinKit** (v4.1.2) - Loading indicators
- **Progress Dialog** (v1.2.4) - Progress feedback

### Design System
- **Custom SF Pro Fonts**: Professional typography
  - SFProDisplay-Regular
  - SFProText-Medium
  - SFProText-Regular
  - SFProText-Semibold

## Project Structure

```
lib/
├── main.dart                    # App entry point and splash screen
├── constants.dart               # App-wide constants, colors, and styles
│
├── signIn/                      # Authentication flow
│   ├── entryPage.dart          # Landing page with sign-in options
│   ├── signIn.dart             # Email sign-in
│   ├── signUp.dart             # User registration
│   ├── signUpAddLocationAndPhoto.dart
│   ├── signInButton.dart       # Custom sign-in button
│   ├── signUpButton.dart       # Custom sign-up button
│   └── SmsCode.dart            # Phone verification
│
├── onBoarding/                  # First-time user experience
│   └── onBoarding.dart         # Interactive tutorial slides
│
├── HomePage/                    # Main browsing interface
│   ├── navigator.dart          # Bottom navigation controller
│   ├── homePage.dart           # Main feed with category tabs
│   ├── homeCard1.dart          # Item preview card
│   ├── homeCardFood.dart       # Food item details
│   ├── homeCardBook.dart       # Book item details
│   ├── homeCardCloth.dart      # Clothing item details
│   ├── homeCardTech.dart       # Tech item details
│   ├── add_page.dart           # Category selection for posting
│   ├── addFood.dart            # Create food post
│   ├── addBook.dart            # Create book post
│   ├── addClothes.dart         # Create clothing post
│   ├── addTechs.dart           # Create tech post
│   ├── addTextField.dart       # Reusable text input
│   └── profile_page.dart       # User profile
│
├── Forum/                       # Community discussion
│   ├── forumTabs.dart          # Forum navigation (popular/newest)
│   ├── getPosts.dart           # Fetch and display posts
│   ├── postCard.dart           # Post preview card
│   ├── postDetails.dart        # Full post view
│   ├── addNewPost.dart         # Create new post
│   ├── commentCard.dart        # Comment display
│   ├── fullCommentPage.dart    # Comment thread
│   └── imageDialog.dart        # Full-screen image viewer
│
├── Message/                     # Messaging system
│   ├── messageHomeScreen.dart  # Messages overview
│   ├── recent_chats.dart       # Recent conversations list
│   ├── chat_screen.dart        # Individual chat interface
│   └── new_conversation.dart   # Start new chat
│
└── services/                    # Business logic
    ├── authService.dart        # Authentication service
    └── globalSnackBar.dart     # Global notifications
```

## Getting Started

### Prerequisites

- Flutter SDK (2.7.0 or higher)
- Dart SDK
- Android Studio / Xcode (for mobile development)
- Firebase account with a configured project

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/FAANG-star/Sharify.git
   cd Sharify
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Firebase Setup**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Add Android and iOS apps to your Firebase project
   - Download and place configuration files:
     - `google-services.json` in `android/app/`
     - `GoogleService-Info.plist` in `ios/Runner/`
   - Enable Authentication methods (Email/Password, Google, Apple)
   - Create Firestore database with collections: `users`, `items`, `posts`, `messages`
   - Enable Firebase Storage for image uploads

4. **Run the app**
   ```bash
   flutter run
   ```

### Firebase Collections Structure

**users/**
- `uid`: User ID
- `username`: Display name
- `email`: User email
- `photo`: Profile photo URL
- `location`: User location
- `onboardingPass`: Boolean for onboarding completion

**items/**
- `tag`: Category (food, book, cloth, tech)
- `header`: Item title
- `description`: Item description
- `photo`: Item image URL
- `username`: Owner's name
- `userUID`: Owner's user ID
- `location`: Pickup location
- `pickUpTimes`: Available pickup times
- `date`: Post creation date
- Category-specific fields (expiryDate, quantity, size, gender, type, etc.)

**posts/**
- `userUID`: Author's user ID
- `username`: Author's name
- `content`: Post text
- `images`: Array of image URLs
- `likes`: Number of likes
- `comments`: Number of comments
- `timestamp`: Post creation time

## Configuration

### Android Configuration
- **Application ID**: `com.hepsi1.sharify`
- **Min SDK**: 23
- **Target SDK**: 29
- **Compile SDK**: 29
- **MultiDex**: Enabled

### iOS Configuration
- Configured for iOS deployment with proper signing
- Firebase integration via CocoaPods

## Color Scheme

```dart
Primary Green: #07914C (kalphaGreen)
Secondary Green: #168080 (kbetaGreen)
Background White: #FFFFFF (kbackgroundWhite)
Background Grey: #F8F8F8 (kbackgroundGrey)
Text Grey: #5A5A5A (kGrayColor)
Light Grey: #707070 (kLightGrayColor)
```

## Development

### Running Tests
```bash
flutter test
```

### Building for Production

**Android**
```bash
flutter build apk --release
```

**iOS**
```bash
flutter build ios --release
```

---

**Built with ❤️ to reduce waste and build community connections**
