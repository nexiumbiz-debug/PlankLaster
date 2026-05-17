# PlankLaster

PlankLaster is a React Native / Expo mobile app for tracking plank endurance goals. The app keeps the experience personal: users sign in, start a countdown based on their current plank goal, and save whether they lasted longer than their previous goal.

## Features

- Email and password registration with a display name.
- Firebase authentication for login and registration.
- A countdown timer for the current plank goal.
- Automatic goal increase after a completed plank session.
- Saved user progress in Firebase Realtime Database.
- Profile modal with the current user name and longest plank goal.
- Light and dark theme support through React Navigation.

## Tech Stack

- Expo 47
- React 18
- React Native 0.70
- TypeScript
- React Navigation native stack
- Firebase Authentication
- Firebase Realtime Database
- Jest with `jest-expo`

## Project Structure

```text
App.tsx                 App bootstrap and navigation wrapper
app.json                Expo app configuration
components/             Reusable input, button, modal, timer, and text components
constants/              Theme colors and layout constants
database/firebase.tsx   Firebase app, auth, and database setup
hooks/                  Resource, color scheme, and auth helpers
navigation/             Root stack navigator and linking configuration
screens/                Login, registration, timer, profile, and session-result screens
```

## Prerequisites

- Node.js and npm
- Expo CLI through `npx expo`
- A Firebase project with Authentication and Realtime Database enabled
- A Firebase web API key for the app environment file

## Setup

1. Install dependencies:

   ```sh
   npm install
   ```

2. Copy the example environment file:

   ```sh
   cp .env.example .env
   ```

3. Add your Firebase web API key to `.env`:

   ```text
   API_KEY=your-firebase-api-key
   ```

4. Confirm the Firebase project settings in `database/firebase.tsx` match the project you want to use. The current file points at the `planklaster-82dfd` Firebase project.

## Running the App

Start the Expo development server:

```sh
npm start
```

Run on a specific target:

```sh
npm run android
npm run ios
npm run web
```

## Testing

Run the Jest test command:

```sh
npm test
```

For one non-watch test pass, use:

```sh
npm test -- --watchAll=false
```

## Firebase Notes

The app imports `API_KEY` from `.env` through `react-native-dotenv`. Authentication actions live in the login and registration screens, while timer progress is written under `users/{username}` in Firebase Realtime Database.
