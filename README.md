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

---

## Architecture & Project Structure

The project separates data models, business/Firebase logic, and declarative UI into distinct layers:

```text
ToDoList/
├── ToDoList.xcodeproj/               # Xcode project & Swift Package Manager configuration
└── ToDoList/
    ├── Models/
    │   ├── User.swift                # Codable user profile model
    │   └── ToDoListItem.swift        # Codable, Identifiable task model
    ├── ViewModels/
    │   ├── MainViewViewModel.swift           # Observes Firebase Auth state
    │   ├── LoginViewViewModel.swift          # Login validation & Firebase sign-in
    │   ├── RegisterViewViewModel.swift       # Registration, validation & Firestore user creation
    │   ├── ToDoListViewViewModel.swift       # Task sheet state & Firestore deletion
    │   ├── ToDoListItemViewViewModel.swift   # Task completion state updates
    │   ├── NewItemViewViewModel.swift        # New task validation & Firestore persistence
    │   └── ProfileViewViewModel.swift        # Fetches user document & handles sign-out
    ├── Views/
    │   ├── MainView.swift            # Root router (Auth flow vs. Home/Profile TabView)
    │   ├── LoginView.swift           # Sign-in screen
    │   ├── RegisterView.swift        # Account creation screen
    │   ├── ToDoListView.swift        # Real-time task list with swipe-to-delete
    │   ├── ToDoListItemView.swift    # Individual task row with completion toggle
    │   ├── NewItemView.swift         # Modal form with graphical DatePicker
    │   ├── ProfileView.swift         # User info & log-out screen
    │   ├── HeaderView.swift          # Reusable angled header component
    │   └── TLButton.swift            # Reusable full-width button component
    └── Other/
        ├── ToDoListApp.swift         # App entry point configuring Firebase
        ├── Extensions.swift          # Encodable -> [String: Any] helper for Firestore writes
        ├── Launch Screen.storyboard  # App launch screen
        ├── Assets.xcassets/          # App icons (default, dark, tinted) & AccentColor
        └── GoogleService-Info.plist  # Firebase project configuration
```

### Firestore Data Schema

```text
users/{userId}
├── id: String
├── name: String
├── email: String
├── joined: TimeInterval
└── todos/{todoId}
    ├── id: String
    ├── title: String
    ├── dueDate: TimeInterval
    ├── createDate: TimeInterval
    └── isDone: Bool
```

---

## Getting Started

### Prerequisites

- macOS with **Xcode** installed (configured for iOS 26.2 SDK / Xcode 26.2+)
- An active internet connection on first build so Swift Package Manager can resolve `firebase-ios-sdk`

### Running Locally

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ToDoList
   ```
2. Open the project in Xcode:
   ```bash
   open ToDoList.xcodeproj
   ```
3. Allow Xcode to fetch the Swift Package dependencies (`FirebaseAuth`, `FirebaseFirestore`, `FirebaseFirestoreCombine-Community`).
4. *(Optional — to connect your own Firebase backend)*:
   - Create a project in the [Firebase Console](https://console.firebase.google.com/), register an iOS app with bundle identifier `eliaetzanidi.ToDoList` (or your own bundle ID), and replace `ToDoList/Other/GoogleService-Info.plist`.
   - Enable **Email/Password** under **Authentication → Sign-in method** and initialize **Cloud Firestore**.
5. Select an iOS Simulator or connected device and press **Run** (`Cmd + R`).
