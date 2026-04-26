# Confess Pookie

A mobile social app that combines anonymous messaging with a mutual crush matching system. Built with Expo React Native and Supabase, and deployed on the App Store.

---

## 📱 Overview

Confess Pookie is a mobile-first social application where users can receive anonymous messages through a personal shareable link, while also discovering mutual interest through a “Crush” matching system.

The app is designed to balance **engagement, privacy, and safety**, combining viral sharing mechanics with structured user interactions and moderation controls.

---

## 🚀 Key Features

- **Anonymous Messaging**
  - Users share a personal link to receive anonymous messages without requiring sender sign-up

- **Crush Matching System**
  - Users can express interest (“Crush”)
  - Mutual crush → unlocks a private chat

- **Private Chat**
  - Messaging system activated only after a successful match

- **Push Notifications**
  - Real-time notifications for messages, crushes, and matches

- **User Safety & Moderation**
  - Block, report, delete messages
  - Abuse prevention and content filtering

- **Onboarding & Profile System**
  - Custom usernames, display names, avatars
  - Profile link system for sharing

---

## 🛠 Tech Stack

**Mobile App**
- Expo (React Native)
- TypeScript

**Backend**
- Supabase (PostgreSQL, Auth, RLS, Edge Functions)

**Authentication**
- Email + Sign in with Apple

**Notifications**
- Expo Push Notifications

**Monetization**
- RevenueCat (In-App Purchases)

**Web (supporting surfaces)**
- Next.js

**Infrastructure**
- App Store Connect
- Vercel (web)
- Supabase (backend)

---

## 👨‍💻 My Contributions

- Designed and built the **entire mobile application**
- Implemented:
  - Authentication and onboarding flows
  - Anonymous messaging system
  - Crush → match → chat flow
  - Notification system (in-app + push)
  - Profile and share-link system
- Integrated backend using Supabase:
  - Database design
  - Auth handling
  - Real-time updates
- Built moderation and safety systems:
  - Blocking, reporting, filtering
- Handled **App Store submission and compliance**
  - UGC safety requirements
  - Sign in with Apple integration
- Iterated on UX to improve:
  - onboarding completion
  - engagement loops
  - notification experience

---

## ⚙️ Architecture (High-Level)

- **Client:** Expo React Native mobile app  
- **Backend:** Supabase (Auth + Database + Edge Functions)  
- **Notifications:** Event-driven triggers for messages, crushes, matches  
- **Link System:** Web + mobile deep linking for anonymous messaging flows  

For more details, see:  
➡️ `docs/architecture.md`

---

## 📸 Screenshots

<p align="center">
  
  <img src="screenshots/onboarding_1.PNG" width="250" alt="Onboarding" />
  <img src="screenshots/onboarding_2.PNG" width="250" alt="Onboarding" />
  <img src="screenshots/home.PNG" width="250" alt="Home" />
</p>

<p align="center">

  <img src="screenshots/crush.png" width="250" alt="Crush" />
  <img src="screenshots/profile.png" width="250" alt="Profile" />
  <img src="screenshots/story_image.PNG" width="250" alt="Story" />
</p>



---

## 🔗 App Store

Download the app:  
👉 https://apps.apple.com/us/app/confess-pookie/id6760019463

---

## 🧩 Challenges & Learnings

- Designing anonymous systems while maintaining **user safety and moderation**
- Preventing notification spam while keeping users engaged
- Handling deep linking and user intent across authentication flows
- Meeting strict **App Store guidelines for UGC apps**
- Managing real-world production issues (UX, state handling, edge cases)

---

## 🔮 Future Improvements

- Android release
- Enhanced discovery system
- Creator / growth tools
- Improved analytics and retention tracking

---

## 📌 Source Code Notice

The full production source code for this app is private.

This repository is intended as a **public showcase** of the product, architecture, and engineering work.

---

## 📬 Contact

- GitHub: https://github.com/mdsaifullahwork
- LinkedIn: https://www.linkedin.com/in/mdsaifullah80