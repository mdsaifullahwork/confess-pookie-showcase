# Architecture Overview

This document outlines the high-level architecture of Confess Pookie, including the client, backend, and system interactions.

---

## 🧱 System Overview

Confess Pookie follows a **mobile-first client-server architecture**:

- **Client:** Expo React Native mobile application
- **Backend:** Supabase (PostgreSQL, Auth, RLS, Edge Functions)
- **Notifications:** Event-driven push notifications
- **Web Layer:** Next.js for public profile/share links

---

## 📱 Client (Mobile App)

Built using **Expo (React Native + TypeScript)**.

### Responsibilities:
- UI rendering and navigation
- Managing local state and session
- Handling user interactions (messages, crushes, chat)
- Triggering backend operations via Supabase APIs
- Handling deep links and share flows
- Receiving and displaying push notifications

### Key Areas:
- Onboarding flow
- Inbox / anonymous messages
- Crush discovery and matching
- Chat system (post-match)
- Profile and account management

---

## 🗄 Backend (Supabase)

Supabase acts as the core backend system.

### Components:
- **Database:** PostgreSQL
- **Authentication:** Supabase Auth
- **Authorization:** Row Level Security (RLS)
- **Server Logic:** Edge Functions (for events and triggers)

### Responsibilities:
- User authentication and identity management
- Data storage (users, messages, crushes, matches, chats)
- Enforcing access control via RLS
- Supporting real-time updates where needed
- Triggering backend workflows (e.g., notifications)

---

## 🔐 Authentication Flow

- Users sign up via email or Sign in with Apple
- Session is managed client-side via Supabase
- Protected actions (e.g., crush, chat) require authentication
- Anonymous messaging is allowed without login

---

## 💬 Messaging System

### Anonymous Messages:
- Sent via a public shareable profile link
- Sender does not need to authenticate
- Messages are stored and associated with recipient user

### Match Chat:
- Activated only when two users mutually select “Crush”
- Creates a private chat thread between matched users
- Real-time or near real-time updates for messages

---

## 💘 Crush & Match System

- Users can “Crush” other users (requires authentication)
- If both users crush each other:
  - A **match** is created
  - A **chat thread** is unlocked
  - Both users are notified

### Design Considerations:
- Prevent duplicate matches
- Ensure idempotent operations (safe retries)
- Handle race conditions gracefully

---

## 🔔 Notifications

Push notifications are used for key user events:

- New anonymous message
- Someone added you as a crush
- New match created
- New message in match chat

### Flow:
1. Event occurs (e.g., new message)
2. Backend triggers notification logic
3. Push notification sent via Expo notification service
4. Client receives and routes user to correct screen

---

## 🔗 Deep Linking & Share System

- Each user has a **public profile link**
- Link allows:
  - Sending anonymous messages
  - Viewing profile
- Deep linking ensures:
  - If user is not logged in → redirect to login
  - After login → return to intended profile/action

---

## 🛡 Safety & Moderation

Given the anonymous nature, safety is critical.

### Features:
- Block user
- Report user/message
- Delete messages
- Content filtering (basic abuse prevention)

### Design Goals:
- Reduce spam and harmful content
- Provide user control over interactions
- Meet platform (App Store) compliance requirements

---

## 🌐 Web Layer (Supporting System)

A lightweight **Next.js web app** is used for:
- Hosting public profile/share pages
- Supporting link-based entry into the system
- Redirecting users into the mobile app

---

## ⚙️ Key Design Decisions

- **Mobile-first approach:** Core experience optimized for app usage
- **Supabase backend:** Rapid development with scalable primitives
- **Separation of anonymous vs authenticated actions**
- **Event-driven notifications:** Improves engagement without polling
- **Strict access control via RLS**

---

## 📈 Scalability Considerations

- Database designed to support:
  - High message volume
  - User relationships (crush/match)
- Backend logic structured to:
  - Avoid duplicate operations
  - Handle concurrent events safely
- Notifications designed to avoid spam and over-triggering

---

## 🧠 Summary

Confess Pookie is built as a **production-ready mobile system** with:

- Clear separation of client and backend responsibilities
- Real-world features like authentication, messaging, and matching
- Safety and moderation systems for user-generated content
- Scalable backend powered by Supabase