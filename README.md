# Bona Chat

A mobile chat app built with React Native and Expo. Users pick a name and a background colour, then chat in real time and share photos and their location.

> **Archived course project (2023).** The Firebase backend has been switched off on purpose, so the app no longer connects. The screenshots below show it working.

<p>
  <img src="docs/screenshots/start-screen.jpg" alt="Start screen with name input and background colour choice" width="250">
  <img src="docs/screenshots/chat.jpg" alt="Chat with text messages, a shared photo and shared locations" width="250">
  <img src="docs/screenshots/chat-actions.jpg" alt="Action menu: choose from library, take picture, send location" width="250">
</p>

## Features

- Real-time messages stored in Cloud Firestore
- Anonymous sign-in with Firebase Authentication
- Offline mode: messages are cached with AsyncStorage and shown when there is no connection
- Photos from the library or the camera, stored in Firebase Cloud Storage
- Location sharing, shown as a map in the chat
- Screen-reader labels on the main controls

## Tech stack

React Native 0.72, Expo SDK 49, Gifted Chat, Firebase (Firestore, Authentication, Storage), React Navigation, AsyncStorage, NetInfo, Expo Location, Expo Image Picker, React Native Maps.

## Project structure

```
App.js                       Firebase setup, navigation, online/offline handling
components/Start.js          Start screen: name, background colour, anonymous sign-in
components/Chat.js           Chat screen, message sync and offline cache
components/CustomActions.js  Photo, camera and location actions
```

## Running it locally

The app needs your own Firebase project, because the original backend is switched off.

1. Create a Firebase project with Firestore, Anonymous Authentication and Storage.
2. Replace the `firebaseConfig` values in `App.js` with your project's config.
3. Install and start:

```shell
npm install
npx expo start
```

Then scan the QR code with the Expo Go app, or press `a` for an Android emulator or `i` for the iOS simulator.

Expo SDK 49 is outdated, so the current Expo Go app from the app stores may not open the project.
