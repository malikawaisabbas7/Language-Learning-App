# 🌍 LinguaFlow — Language Learning Android App

An interactive Android language-learning application designed to help users build vocabulary, practice lessons, improve their knowledge, and track daily learning progress.

Built using **Kotlin, Jetpack Compose, Material 3, MVVM, Room Database, and Firebase**.

![Platform](https://img.shields.io/badge/Platform-Android-green)
![Language](https://img.shields.io/badge/Language-Kotlin-purple)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)
![Design](https://img.shields.io/badge/Design-Material%203-blueviolet)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-orange)
![Min SDK](https://img.shields.io/badge/Min%20SDK-24-brightgreen)

---

## 🎥 Live App Demo

<p align="center">
  <img src="docs/demo.gif" width="300" alt="LinguaFlow language learning app demonstration">
</p>

---

## 📸 App Screenshots

### Getting Started & Onboarding

| Home Screen | Language Selection | Learning Level |
|---|---|---|
| <img src="docs/screenshots/home.png" width="200" alt="Home screen"> | <img src="docs/screenshots/language-selection.png" width="200" alt="Language selection"> | <img src="docs/screenshots/language-level.png" width="200" alt="Language level"> |

### Learning Experience

| Daily Lessons | Greetings | Daily Quiz |
|---|---|---|
| <img src="docs/screenshots/lessons.png" width="200" alt="Daily lessons"> | <img src="docs/screenshots/greetings.png" width="200" alt="Greetings lesson"> | <img src="docs/screenshots/quiz.png" width="200" alt="Daily quiz"> |

### Vocabulary & Progress

| Add New Word | Progress Dashboard | Vocabulary Dialog |
|---|---|---|
| <img src="docs/screenshots/add-word.png" width="200" alt="Add new word"> | <img src="docs/screenshots/progress.png" width="200" alt="Progress dashboard"> | <img src="docs/screenshots/word-dialog.png" width="200" alt="New word dialog"> |

### Personalization

| User Profile | Settings | Daily Learning Goal |
|---|---|---|
| <img src="docs/screenshots/profile.png" width="200" alt="User profile"> | <img src="docs/screenshots/settings.png" width="200" alt="Settings"> | <img src="docs/screenshots/daily-goal.png" width="200" alt="Daily learning goal"> |

---

## 💡 About the Project

LinguaFlow is a language-learning application that provides an organized learning experience through lessons, flashcards, quizzes, vocabulary management, and progress tracking.

The application allows users to select their target language, choose their proficiency level, establish daily learning goals, and explore learning content through an interactive interface.

It combines local data management with Firebase integration to support user authentication and synchronization of selected learning information.

### 🎯 Problem It Solves

Learning a new language requires consistency, vocabulary practice, and a way to measure progress.

LinguaFlow brings these activities together in one application, helping learners organize their study sessions and monitor their improvement.

---

## ✨ Key Features

### 🔐 Authentication & Onboarding
- Email and password registration and login.
- Forgot password functionality.
- Remember-me option and password visibility toggle.
- Google Sign-In integration hook.
- Target language selection.
- Proficiency level selection.
- Daily learning goal configuration.

### 🏠 Learning Dashboard
- Personalized greeting.
- Daily learning goal progress ring.
- Learning streak, XP, and vocabulary statistics.
- Interactive lesson path.
- Motivational content.
- Quick access to flashcard practice.

### 📚 Lessons & Vocabulary
- Categorized lessons:
  - Vocabulary
  - Grammar
  - Phrases
  - Listening
  - Speaking
  - Culture
- Lesson detail screens.
- Word translations and IPA pronunciation information.
- Example sentences.
- Vocabulary bank with search.
- Vocabulary mastery levels: New, Learning, and Mastered.

### 🧠 Flashcards & Practice
- Interactive flashcard experience.
- 3D card-flipping animation.
- Spaced-repetition scheduling logic.
- Multiple-choice quizzes.
- Instant correct and incorrect feedback.
- XP-based scoring.
- Quiz results screen.

### 📊 Learning Progress
- Daily learning streaks.
- Total learned words and lessons.
- XP tracking.
- Average quiz accuracy.
- Weekly activity chart.
- Achievement badges.

### 👤 Profile & Settings
- User profile.
- Dark mode preference.
- Notification settings.
- Sound effects preference.
- Measurement unit preferences.
- Logout functionality.

### ☁️ Local Storage & Firebase
- Room database for local application data.
- Firebase Authentication for account management.
- Firestore integration for selected profile and progress synchronization.
- DataStore Preferences for application settings.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Main programming language |
| Jetpack Compose | Declarative UI development |
| Material 3 | Modern Android design system |
| Navigation Compose | Screen navigation |
| MVVM | Presentation architecture |
| ViewModel | UI state management |
| StateFlow | Reactive state updates |
| Coroutines | Asynchronous operations |
| Room Database | Local data persistence |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud data synchronization |
| DataStore Preferences | Persistent application preferences |
| MPAndroidChart | Progress visualization |
| Lottie Compose | Animation library dependency |

---

## 🏗️ Architecture & Project Structure

The application follows the MVVM architectural pattern, separating UI presentation, state management, and data operations.

### Architecture Overview

```text
                 UI Layer
                    |
                    v
                ViewModel
                    |
              StateFlow / UI State
                    |
                    v
                Repository
                    |
          ---------------------
          |                   |
          v                   v
     Room Database       Firebase Services
     (Local Data)        (Cloud Data)
```

### Project Structure

```text
app/src/main/java/com/linguaflow/app/
│
├── data/
│   ├── database/       # Room entities, DAOs and AppDatabase
│   ├── repository/     # Data access and repository implementations
│   ├── firebase/       # Firebase authentication and Firestore managers
│   └── SeedData.kt     # Initial demo learning content
│
├── di/                 # Manual dependency container
│
├── navigation/         # Navigation routes and NavHost
│
├── theme/              # Material 3 colors, typography and shapes
│
├── ui/
│   ├── components/     # Reusable UI components
│   └── screens/        # Feature-specific screens
│
├── viewmodel/          # ViewModels and UI state
│
└── utils/              # Constants and DataStore utilities
```

---

## 🧠 Technical Highlights

### 1. MVVM Architecture

The application separates screen presentation from business and data responsibilities.

ViewModels manage screen state, while repositories coordinate access to local and remote data sources.

### 2. Offline-First Data Management

Room is used as the primary local data source for supported application data.

Firebase Firestore provides cloud synchronization for selected user profile and learning progress information.

### 3. Spaced-Repetition Logic

The flashcard feature uses a simple review scheduling approach:

- Known: schedule the next review after 7 days.
- Unknown: schedule another review after 1 day.

This provides a basic foundation for repeated vocabulary practice.

### 4. Reactive UI State

Kotlin Coroutines and StateFlow support asynchronous operations and observable ViewModel state.

### 5. Learning Progress Visualization

The progress dashboard presents learning statistics, weekly activity, and achievements to help users monitor their learning journey.

---

## ⚙️ Requirements

- Android Studio Hedgehog or newer.
- JDK 17.
- Kotlin.
- Gradle 8.7.
- Minimum SDK: 24 (Android 7.0).
- Compile SDK: 34.
- Target SDK: 34.

---

## 🚀 How to Build and Run

### 1. Clone the Repository

```bash
git clone https://github.com/malikawaisabbas7/Language-Learning-App.git
```

### 2. Configure Firebase

1. Create a project in the Firebase Console.
2. Register an Android application using package name `com.linguaflow.app`.
3. Download the `google-services.json` file.
4. Place it inside the `app/` directory.
5. Enable Email/Password Authentication.
6. Configure Cloud Firestore.

Google Sign-In additionally requires the appropriate OAuth configuration and credentials.

### 3. Configure Fonts

Follow the instructions in:

`docs/FONTS.md`

Add the required Poppins font files to:

`app/src/main/res/font/`

### 4. Open in Android Studio

./gradlew assembleDebug

### For Windows:

.\gradlew.bat assembleDebug

- Open the cloned project.
- Allow Gradle synchronization to complete.
- Connect an Android device or start an emulator.
- Run the application.

**Gradle wrapper note:** The repository currently requires a valid Gradle wrapper JAR. If it is missing from `gradle/wrapper/`, restore it before using `gradlew` or `gradlew.bat`.

---

## 📌 Implementation Status & Scope

LinguaFlow is a feature-rich Android learning application with UI, ViewModel, local persistence, and Firebase integration.

Some features have remaining integration requirements:

| Feature | Current scope |
|---|---|
| Email/password authentication | Firebase Auth integration |
| Google Sign-In | Integration hook; OAuth configuration required |
| Room database | Local persistence |
| Firestore | Selected profile and progress synchronization |
| Flashcard scheduling | Basic spaced-repetition logic |
| Pronunciation audio | Requires real audio files or URLs |
| Voice recording | Requires a speech-processing integration |
| Lottie animations | Dependency included; animation assets required |

The application includes seeded Spanish demo learning content to make the learning experience easier to explore.

---

## 📚 Learning Outcomes

Working on this project provided practical experience with:

- Kotlin-based Android application development.
- Jetpack Compose and Material 3.
- MVVM architectural pattern.
- Room database and local persistence.
- Firebase Authentication and Firestore.
- Coroutines and StateFlow.
- Navigation Compose.
- DataStore Preferences.
- Interactive learning experiences and progress tracking.

---

## 👨‍💻 Developer

**Awais Abbas**  
Android Developer | Kotlin

- [GitHub](https://github.com/malikawaisabbas7)
- [LinkedIn](https://www.linkedin.com/in/awaisabbas7/)
- [Portfolio](https://awaisabbas.vercel.app/)

---

## 🤝 Need a Custom Android App Built?

Looking for a native Android application with a modern interface, structured architecture, and reliable functionality?

Feel free to connect with me to discuss your project.

**Built with ❤️ during the CodeAlpha Android Development Internship.**
