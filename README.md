# Android Addition Learning Game

A simple Android application that helps children practise basic addition through interactive questions, number selection and visual feedback.

## Features

- **Random Addition Questions:** Generates addition questions using two randomly selected numbers between 0 and 3.
- **Number Selection:** Provides number buttons from 0 to 9 to submit an answer.
- **Answer Validation:** Checks the selected answer against the correct addition result.
- **Audio Feedback:** Plays different sounds for correct and incorrect answers.
- **Visual Feedback:** Displays animated stars and success effects when an answer is correct.
- **Interactive Elements:** Allows users to drag apple images around the screen.
- **Play Again:** Generates a new addition question after completing a correct answer.
- **Welcome Screen:** Displays a welcome screen before opening the main activity.

## Technologies Used

- Java
- Android Studio
- Android SDK
- XML Layouts
- AndroidX AppCompat
- ConstraintLayout
- Material Components
- Gradle
- JUnit
- Espresso

## Application Configuration

| Configuration | Value |
|---|---|
| Application Type | Native Android |
| Programming Language | Java |
| Minimum SDK | API 17 |
| Compile SDK | API 30 |
| Target SDK | API 30 |
| Java Compatibility | Java 8 |
| Android Gradle Plugin | 4.1.1 |

## How It Works

1. The application displays a welcome screen.
2. After five seconds, the main activity opens.
3. An addition question is generated using two random numbers.
4. The user selects an answer using the number buttons.
5. The application checks the selected answer:
   - **Correct answer:** Displays the completed calculation, plays a success sound and shows animated visual effects.
   - **Incorrect answer:** Plays an incorrect-answer sound and resets the answer display.
6. After a correct answer, the user can select Play Again to generate another question.

## Project Structure

```text
Calculatorapplication/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/example/calculator_application_16084787/
│           │       ├── MainActivity.java
│           │       └── Welcomescreen.java
│           │
│           ├── res/
│           │   ├── drawable/
│           │   ├── layout/
│           │   │   ├── activity_main.xml
│           │   │   └── activity_welcomescreen.xml
│           │   ├── raw/
│           │   └── values/
│           │
│           └── AndroidManifest.xml
│
├── gradle/
│   └── wrapper/
│
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Getting Started

### Prerequisites

- Android Studio
- JDK compatible with the project's Gradle configuration
- Android SDK Platform 30
- Android Emulator or a physical Android device

### Installation

1. Clone the repository:

```bash
git clone https://github.com/Parma139/Calculatorapplication.git
```

2. Open the project in Android Studio.

3. Allow Gradle to synchronise the project dependencies.

4. Start an Android emulator or connect an Android device.

5. Select the `app` configuration and click **Run**.

### Build Using Gradle

On Windows:

```bash
gradlew.bat assembleDebug
```

On macOS or Linux:

```bash
./gradlew assembleDebug
```

The generated debug APK is available at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Testing Dependencies

The project includes dependencies for:

- JUnit 4 for unit testing.
- AndroidX Test JUnit for Android instrumentation testing.
- Espresso for UI testing.

## Repository

GitHub: https://github.com/Parma139/Calculatorapplication
