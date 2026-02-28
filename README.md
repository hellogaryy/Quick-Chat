# Quick Chat for iOS

[![License](http://img.shields.io/badge/License-MIT-green.svg?style=flat)](https://github.com/aslanyanhaik/Quick-Chat/blob/master/LICENSE)
[![Swift 3](https://img.shields.io/badge/Swift-3.0-orange.svg?style=flat)](https://swift.org)
[![Twitter: @aslanyanhaik](https://img.shields.io/badge/Contact-Twitter-blue.svg?style=flat)](https://twitter.com/aslanyanhaik)

## About

Quick Chat is a real-time messaging app for iOS, built with Swift 3 and powered by Firebase. It provides a clean, intuitive interface for one-on-one conversations with support for multiple media types.

### Key Features

- **Real-time messaging** -- Send and receive text messages instantly via Firebase Realtime Database.
- **Photo sharing** -- Capture photos with the camera or pick from the photo library, with images uploaded to Firebase Storage.
- **Location sharing** -- Share your current GPS location with a single tap; recipients can view it on a map.
- **User authentication** -- Full registration and login flow using Firebase Auth with email/password and email verification.
- **Profile pictures** -- Upload a custom profile picture during registration, stored in Firebase Storage.
- **Conversation list** -- View all active conversations with the last message preview and unread message indicators.
- **Read receipts** -- Messages are automatically marked as read when a conversation is opened.

### Architecture

The app follows a classic MVC pattern:

- **Models** -- `User`, `Message`, and `Conversation` encapsulate data and Firebase interaction logic.
- **ViewControllers** -- `LandingVC` (splash), `WelcomeVC` (auth), `ConversationsVC` (inbox), `ChatVC` (messaging), and `NavVC` (navigation + extras like image preview and map view).
- **Firebase backend** -- Uses Firebase Realtime Database for messages and user data, Firebase Storage for images, and Firebase Auth for authentication.

<h3 align="center">
<img src="screenshot.gif" alt="Screenshot of Quick Chat for iOS" />
</h3>

## Getting Started

To get started and run the app, you need to follow these simple steps:

1. Open the QuickChat workspace in Xcode.
2. Change the Bundle Identifier to match your domain.
3. Go to [Firebase](https://firebase.google.com) and create new project.
4. Select "Add Firebase to your iOS app" option, type the bundle Identifier & click continue.
5. Download "GoogleService-Info.plist" file and add to the project. Make sure file name is "GoogleService-Info.plist".
6. Go to [Firebase Console](https://console.firebase.google.com), select your project, choose "Authentication" from left menu, select "SIGN-IN METHOD" and enable "Email/Password" option.
7. Open the terminal, navigate to project folder and run "pod update".
8. You're all set! Run Quick Chat on your iPhone or the iOS Simulator.

## Compatibility

This project is written in Swift 3.0 and requires Xcode 8.2 to build and run.

Quick Chat for iOS is compatible with iOS 9.1+.

## Author

* [Haik Aslanyan](https://twitter.com/aslanyanhaik)

## License

Copyright 2017 Haik Aslanyan.

Licensed under MIT License: https://opensource.org/licenses/MIT
