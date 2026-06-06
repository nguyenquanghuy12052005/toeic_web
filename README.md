# English Learning Platform - Full Stack Application

A comprehensive web-based English learning platform with user authentication, quiz management, vocabulary training, real-time chat, and integrated blockchain payment system.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [Blockchain Payment Integration](#blockchain-payment-integration)
- [Contributing](#contributing)

## 🎯 Project Overview

This is a full-stack English learning platform designed to help users improve their English skills through interactive quizzes, vocabulary learning, TOEIC tests, forums, and real-time collaboration features. The application supports multiple user roles including students, admins, and premium users with blockchain-based payment integration.

**Project Name:** English Learning Platform  
**Author:** Quang Huy  
**License:** MIT

## 🛠️ Tech Stack

### Frontend (React)
- **Framework:** React 18.2.0
- **State Management:** Redux, Redux Thunk
- **Router:** React Router DOM v7
- **Styling:** SCSS, Bootstrap 5, Framer Motion
- **UI Components:** React Bootstrap, Lucide React, React Icons
- **Real-time:** Socket.IO Client
- **HTTP Client:** Axios
- **Notifications:** React Toastify
- **Animations:** AOS (Animate On Scroll), Framer Motion
- **Testing:** Jest, React Testing Library
- **AI Integration:** Google Generative AI

### Backend (Node.js/Express)
- **Runtime:** Node.js
- **Framework:** Express.js v5
- **Language:** TypeScript
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT (JSON Web Tokens)
- **Security:** Helmet, HPP, CORS
- **Real-time:** Socket.IO
- **Logging:** Morgan, Winston
- **Validation:** Class Validator, Class Transformer
- **Password Hashing:** bcryptjs
- **Payment:** VNPay, Blockchain (Ethereum)
- **AI Integration:** Google Generative AI
- **Development:** Nodemon, ts-node

## ✨ Features

### User Authentication & Authorization
- ✅ User registration with email validation
- ✅ Admin registration and login
- ✅ JWT-based authentication
- ✅ Password hashing with bcryptjs
- ✅ User profile management
- ✅ Role-based access control (Student, Admin, Premium User)

### Quiz & Assessment System
- ✅ TOEIC Test Preparation
  - Part 1 (Photo Description)
  - Part 2 (Question Response)
  - Part 3 (Conversation)
  - Part 4 (Short Talks)
  - Part 5 (Grammar)
  - Part 6 (Passage Completion)
  - Part 7 (Reading Comprehension)
- ✅ Full test and individual part testing
- ✅ Quiz result tracking and statistics
- ✅ Test history and detailed analysis
- ✅ Real-time feedback and scoring

### Vocabulary Learning
- ✅ Interactive vocabulary lessons
- ✅ Vocabulary database with definitions
- ✅ Progress tracking
- ✅ Spaced repetition learning
- ✅ Pronunciation support via Gemini AI

### Forum & Community
- ✅ Create, read, update, delete posts
- ✅ Real-time comments and discussions
- ✅ Like/Unlike functionality
- ✅ User engagement tracking
- ✅ Community interaction statistics

### Payment System
- ✅ VNPay integration for Vietnamese users
- ✅ Blockchain payment (Ethereum) for international users
  - Smart Contract for secure transactions
  - MetaMask wallet integration
  - Transaction verification and logging
- ✅ Payment history and receipts
- ✅ Premium content access control

### Real-time Communication
- ✅ Live chat system with Socket.IO
- ✅ Private and group messaging
- ✅ Typing indicators
- ✅ Online status tracking
- ✅ Message history

### Admin Dashboard
- ✅ User management
- ✅ Payment monitoring
- ✅ Content management
- ✅ Quiz creation and editing
- ✅ Analytics and reporting

## 📁 Project Structure

```
react_learning/react/
├── base-react-redux/                 # Frontend Application (React)
│   ├── public/
│   │   ├── index.html
│   │   ├── manifest.json
│   │   └── robots.txt
│   ├── src/
│   │   ├── components/               # React Components
│   │   │   ├── Admin/               # Admin Panel Components
│   │   │   ├── Assignment/          # Quiz Components (TOEIC Parts)
│   │   │   ├── Auth/                # Login/Register Components
│   │   │   ├── Forum/               # Forum Components
│   │   │   ├── Header/              # Navigation Header
│   │   │   ├── Home/                # Home Page
│   │   │   ├── Payment/             # Payment Components
│   │   │   ├── ToeicTest/           # TOEIC Test Components
│   │   │   ├── User/                # User Profile Components
│   │   │   └── Vocab/               # Vocabulary Components
│   │   ├── contexts/                # Context API
│   │   │   ├── AuthContext.js
│   │   │   ├── ChatContext.js
│   │   │   ├── PaymentContext.js
│   │   │   ├── PostContext.js
│   │   │   ├── SocketContext.js
│   │   │   └── VocalContext.js
│   │   ├── core/                    # Core Logic
│   │   │   ├── AdminAuthentication.jsx
│   │   │   └── Authentication.jsx
│   │   ├── hooks/                   # Custom React Hooks
│   │   │   ├── useAuth.js
│   │   │   ├── useChat.js
│   │   │   ├── usePayment.js
│   │   │   ├── usePost.js
│   │   │   └── useVoc.js
│   │   ├── redux/                   # Redux Store
│   │   │   └── store.js
│   │   ├── services/                # API Services
│   │   │   ├── apiService.js
│   │   │   ├── auth.service.js
│   │   │   ├── chatService.js
│   │   │   ├── paymentService.js
│   │   │   ├── post.service.js
│   │   │   ├── quizService.js
│   │   │   ├── select.vocal.service.js
│   │   │   └── user.service.js
│   │   ├── utils/                   # Utilities
│   │   │   ├── axios.config.js      # Axios Configuration
│   │   │   └── dateFormatter.js
│   │   ├── data/
│   │   │   └── toeic_vocab.json     # Vocabulary Database
│   │   ├── assets/                  # Images and Static Files
│   │   ├── App.js                   # Main App Component
│   │   ├── App.scss
│   │   ├── index.js                 # Entry Point
│   │   └── reportWebVitals.js
│   ├── cypress/                     # E2E Tests
│   │   ├── e2e/
│   │   │   └── login.cy.js
│   │   ├── fixtures/
│   │   ├── support/
│   │   └── tsconfig.json
│   ├── package.json
│   ├── cypress.config.ts
│   └── README.md
│
└── english-backend/                 # Backend Application (Node.js/Express)
    ├── src/
    │   ├── modules/                 # Feature Modules
    │   │   ├── auth/                # Authentication Module
    │   │   │   ├── auth.controller.ts
    │   │   │   ├── auth.service.ts
    │   │   │   ├── auth.route.ts
    │   │   │   ├── auth.interface.ts
    │   │   │   └── auth.model.ts
    │   │   ├── users/               # User Management Module
    │   │   │   ├── user.controller.ts
    │   │   │   ├── user.service.ts
    │   │   │   ├── user.route.ts
    │   │   │   ├── user.interface.ts
    │   │   │   └── user.model.ts
    │   │   ├── quiz/                # Quiz Management Module
    │   │   │   ├── quiz.controller.ts
    │   │   │   ├── quiz.service.ts
    │   │   │   ├── quiz.route.ts
    │   │   │   ├── quiz.interface.ts
    │   │   │   └── quiz.model.ts
    │   │   ├── vocal/               # Vocabulary Module
    │   │   │   ├── vocal.controller.ts
    │   │   │   ├── vocal.service.ts
    │   │   │   ├── vocal.route.ts
    │   │   │   └── vocal.model.ts
    │   │   ├── posts/               # Forum Posts Module
    │   │   │   ├── post.controller.ts
    │   │   │   ├── post.service.ts
    │   │   │   ├── post.route.ts
    │   │   │   ├── post.interface.ts
    │   │   │   └── post.model.ts
    │   │   ├── chats/               # Chat Module
    │   │   │   ├── chat.controller.ts
    │   │   │   ├── chat.service.ts
    │   │   │   ├── chat.route.ts
    │   │   │   ├── chat.interface.ts
    │   │   │   └── chat.model.ts
    │   │   ├── vnpay/               # VNPay Payment Module
    │   │   │   ├── vnpay.controller.ts
    │   │   │   ├── vnpay.service.ts
    │   │   │   ├── vnpay.route.ts
    │   │   │   └── vnpay.interface.ts
    │   │   ├── blockchain-payment/  # Blockchain Payment Module
    │   │   │   ├── contracts/
    │   │   │   │   └── QuizPayment.sol
    │   │   │   ├── blockchain.controller.ts
    │   │   │   ├── blockchain.service.ts
    │   │   │   ├── blockchain.route.ts
    │   │   │   ├── blockchain.interface.ts
    │   │   │   ├── blockchain.model.ts
    │   │   │   └── index.ts
    │   │   ├── gemini/              # Google Gemini AI Module
    │   │   │   ├── gemini.controller.ts
    │   │   │   ├── gemini.service.ts
    │   │   │   ├── gemini.route.ts
    │   │   │   └── gemini.interface.ts
    │   │   └── index/               # Index Module
    │   │       └── index.route.ts
    │   ├── core/                    # Core Functionality
    │   │   ├── exceptions/          # Custom Exceptions
    │   │   ├── interface/           # Common Interfaces
    │   │   ├── middleware/          # Express Middleware
    │   │   ├── socket/              # Socket.IO Configuration
    │   │   │   └── socket.ts
    │   │   └── utils/               # Utility Functions
    │   │       └── Logger.ts
    │   ├── types/                   # TypeScript Type Definitions
    │   │   └── express/
    │   ├── app.ts                   # Express App Configuration
    │   └── server.ts                # Server Entry Point
    ├── dist/                        # Compiled JavaScript Output
    ├── package.json
    ├── tsconfig.json
    ├── BLOCKCHAIN_INTEGRATION_SUMMARY.md  # Blockchain Documentation
    ├── BLOCKCHAIN_PAYMENT_ANALYSIS.md
    ├── BLOCKCHAIN_SETUP_GUIDE.md
    ├── HUONG_DAN_NHANH.md          # Quick Start Guide (Vietnamese)
    └── README.md
```

## 📋 Prerequisites

- **Node.js** v14.17.0 or higher
- **npm** or **yarn** package manager
- **MongoDB** (local or cloud instance)
- **Git** for version control
- **MetaMask** browser extension (for blockchain payments)
- **Ganache** (for local blockchain development)

