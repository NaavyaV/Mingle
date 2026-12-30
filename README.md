# Mingle

**A mobile app that helps community college students find friends with shared interests and overlapping free time.**

🏆 **General Track Winner, HackHCC: Code Runners (May 2026).** Built solo in about 24 hours.

![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?logo=googlegemini&logoColor=white)

[Demo video](https://youtu.be/UIh1x8DpeBc) · [Devpost](https://devpost.com/software/test-jbfodc)

## Why

Commuter students are on campus for class and gone right after, so it is hard to meet people or find a time that works. Mingle compares schedules and interests and suggests who to meet and when.

## Features

- **Schedule overlap:** import a Google Calendar and see when you and your friends are all free
- **People map:** nearby students with shared interests, plus Gemini-written hangout suggestions
- **Events:** create events, invite friends and track who is going
- **Messaging:** direct messages with event invitations inside the chat
- **Avatars:** build your own profile avatar

If Gemini is unavailable or no key is set, suggestions fall back to a rules-based version, so the app keeps working.

## Project structure

```
App.js               App entry point
src/
  api/               Backend client
  components/        Shared UI, calendar, map, chat and avatar components
  context/           User and unread-message state
  navigation/        Tab and stack navigators
  screens/           Home, calendar, events, friends, messages
server/
  src/models/        Mongoose models: User, Friend, Event, Message
  src/routes/        REST endpoints
  src/services/      Calendar sync and AI suggestions
  scripts/           Demo data seeding
```

## Getting started

Requires Node 20+ and a MongoDB Atlas connection string. A Gemini API key is optional.

```bash
git clone https://github.com/NaavyaV/Mingle.git
cd Mingle

# 1. Backend
cd server
npm install
cp .env.example .env     # add MONGODB_URI, and GEMINI_API_KEY if you have one
npm run seed:demo        # optional demo users
npm run dev              # http://localhost:4000

# 2. App, in a second terminal from the project root
npm install
npm start
```

See [`server/README.md`](server/README.md) for API details.

## Author

Built by [Naavya Vig](https://github.com/NaavyaV).
