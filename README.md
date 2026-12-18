# QuizBox

QuizBox is an Android quiz game written in Java. Players create an account, pick a category and a difficulty level, and answer multiple-choice questions with sound effects, animations and background music. User accounts are handled with Firebase.

## Features

- **Splash screen** with a Lottie animation.
- **Authentication with Firebase Auth**:
  - sign up with full name, username, email and password, with a verification email;
  - login is allowed only once the email address is verified;
  - "forgot password" dialog that sends a password reset email;
  - logout from the navigation drawer.
- **User profile** screen that loads the user's details from Firebase Realtime Database.
- **Quiz categories and levels**:
  - Marketing, Programming, History and Multimedia, each with Beginner (10 questions), Professional (20) and World Class (30) levels;
  - an "All Knowledge" quiz with 70 questions.
- **Gameplay**: four options per question, instant feedback (correct answer highlighted in green, wrong answer in red), sound effects, animated question transitions and a question counter.
- **Results dialog** based on the score: play the level again, move on to the next level, or share the result.
- **Share a question** with friends through the Android share sheet.
- **Background music** service that pauses when the app goes to the background.
- **Navigation drawer** with Home, Profile, Rate, About Us and Logout entries.
- **Google AdMob** banner and interstitial ads.

Questions are defined in code (in each level's activity) using the `questionsModelClass` model.

## Tech Stack

- Java (source/target compatibility 1.8)
- Android SDK: compile and target SDK 29, minimum SDK 22
- AndroidX (AppCompat, ConstraintLayout, RecyclerView), Material Components
- Firebase Authentication, Realtime Database, Storage and Analytics
- Google Mobile Ads (AdMob)
- Lottie, CircleImageView
- Gradle 6.2.2 with Android Gradle Plugin 3.6.1

## Project Structure

```
QuizBox/                                  # Android Studio project
├── build.gradle
├── settings.gradle
└── app/
    ├── build.gradle
    ├── google-services.json              # Firebase configuration
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/ayowainc/quizbox/
        │   ├── SplashScreenActivity.java
        │   ├── MenuHomeScreenActivity.java   # Categories, level picker, drawer
        │   ├── AboutUsActivity.java
        │   ├── questionsModelClass.java      # Question model
        │   ├── User/                         # Login, SignUp, UserProfile
        │   ├── Category_Levels/              # Marketing, Programming, History, Multimedia, All_Knowledge
        │   └── Background_Music/             # Music service and home-button watcher
        └── res/                              # Layouts, drawables, sounds (raw/), animations
```

## Getting Started

### Prerequisites

- Android Studio
- JDK 8 or newer compatible with Android Gradle Plugin 3.6.1
- Android SDK 29
- A Firebase project

### Setup

1. Open the inner `QuizBox/` folder (the one containing `settings.gradle`) in Android Studio.
2. In the Firebase console, create a project with an Android app using the package name `com.ayowainc.quizbox`, enable **Email/Password** sign-in and **Realtime Database**, then download your own `google-services.json` and place it in `QuizBox/app/`.
3. Set your own AdMob app ID and interstitial ad unit ID in `app/src/main/res/values/strings.xml` (`admob_id` and `inter_id`).
4. Sync Gradle and run the app on an emulator or a device.

From the command line you can also build a debug APK:

```bash
cd QuizBox
./gradlew assembleDebug
```

## Usage

1. Sign up, then confirm your email address using the link you receive.
2. Log in and choose a category from the home screen.
3. Pick a level (Beginner, Professional or World Class), or start the All Knowledge quiz.
4. Answer each question and tap **Next**; at the end, replay, go to the next level or share your score.

### Adding questions

Open the activity for a category and level (for example `Category_Levels/History/HistoryBeginnerActivity.java`) and add entries to the question list:

```java
list.add(new questionsModelClass("Question text", "Option A", "Option B", "Option C", "Option D", "Correct option"));
```

The last argument must match one of the four options exactly.
