# E-Menza: Mobile App

Mobile app for a student canteen, built with Flutter and Firebase. Students pay for meals from their phone instead of waiting in line at a cash-only terminal.

## Features
- Login with card number and PIN (stored as a SHA-256 hash), and PIN reset by email
- Browse meals by category and buy breakfast, lunch and dinner
- Top up the balance (simulated card payment)
- Admin panel for managing meals and students
- Light and dark theme

## Tech
Flutter (Dart), Firebase Cloud Firestore, and Node.js scripts (firebase-admin) for importing data

## How to run
Connect your own Firebase project with `flutterfire configure`, then run `flutter pub get` and `flutter run`.
