# ToDoList

A native iOS task-management application built with **SwiftUI** and **Firebase**, structured around the **MVVM (Model–View–ViewModel)** architectural pattern. Users can create an account, sign in, manage tasks with due dates in real time via Cloud Firestore, and view their profile across sessions.

---

## Key Features

- **User Authentication & Session Persistence**
  - Email/password sign-in and account registration powered by **Firebase Authentication**.
  - Client-side form validation for required fields, email formatting, and password length (minimum 6 characters on sign-up).
  - Reactive authentication state listener (`AuthStateDidChangeListenerHandle`) that automatically routes between the login flow and the authenticated tab interface.
- **Real-Time Task Management**
  - Live-updating task list using SwiftUI's `@FirestoreQuery`, scoped per authenticated user (`users/{userId}/todos`).
  - Create new to-do items with a title and a graphical date/time picker, validating non-empty titles and valid due dates.
  - One-tap task completion toggling and swipe-to-delete, persisted immediately to Cloud Firestore.
- **User Profile**
  - Fetches and displays the signed-in user's name, email, and registration timestamp from Firestore, with sign-out support.
- **Custom SwiftUI Components & Assets**
  - Reusable UI building blocks (`HeaderView` angled banner and `TLButton` primary action button).
  - Universal `1024×1024` app icon variants (default, dark, and tinted) and a custom launch screen storyboard.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| **Language** | Swift 5 |
| **UI Framework** | SwiftUI |
| **State & Reactivity** | Combine (`ObservableObject`, `@Published`, `@StateObject`), `@FirestoreQuery` |
| **Architecture** | MVVM (Model–View–ViewModel) |
| **Backend & Database** | Firebase (`FirebaseAuth`, `FirebaseFirestore`, `FirebaseFirestoreCombine-Community`) |
| **Dependency Manager** | Swift Package Manager (`firebase-ios-sdk` v12.12.0+) |
| **Platform** | iOS / iPadOS (`IPHONEOS_DEPLOYMENT_TARGET = 26.2`) |

