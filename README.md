# IMG2CODE — Handwritten Code to Executable Code (OCR)

IMG2CODE is an Android application that captures **handwritten program code** with the phone camera (or from the gallery), recognises it with **Optical Character Recognition (OCR)**, and saves it as a ready-to-run source file (`.py`, `.java` or `.txt`). It also supports **Voice to Code**: dictate code and save it the same way.

> Master's final-year major project (MCA), PES University, Bangalore, 2023
> Developed by **Azeem Khan** under the guidance of **Dr. Thenmozhi S**, Associate Professor.

Built in 2023 for my MCA and uploaded to GitHub in December 2026. The commit dates follow the original work, not the upload.

<p align="center">
  <img src="docs/screenshots/start.jpg" width="200" alt="Splash screen">
  <img src="docs/screenshots/main.jpg" width="200" alt="Home screen">
  <img src="docs/screenshots/image.jpg" width="200" alt="Image to Code">
  <img src="docs/screenshots/voice.jpg" width="200" alt="Voice to Code">
</p>

## About

The main challenge in this project is recognising characters across different handwriting styles and turning them into executable code. IMG2CODE recognises the handwritten text, lets the user correct it, and exports it as a source file that runs directly. Accuracy depends on how clearly the code is written. On reasonably neat handwriting the app reaches about **90%** accuracy.

## Features

- **Image to Code**: capture a photo or pick one from the gallery, crop the code region, and extract the text with Google Mobile Vision `TextRecognizer`.
- **Editable output**: review and fix the recognised code before saving.
- **Export as source files**: save as Python (`.py`), Java (`.java`) or plain text (`.txt`) to device storage.
- **Voice to Code**: dictate code with Android speech recognition (`RecognizerIntent`) and export it the same way.
- **Text to Speech**: read the recognised text aloud, with adjustable pitch and speed.
- About App / About Us screens, and a splash screen with animations.

## Tech stack

| | |
|---|---|
| Language | Java |
| Platform | Android (minSdk 21, targetSdk 28) |
| OCR | Google Play Services Vision `16.2.0` (`TextRecognizer`) |
| Image cropping | `com.theartofdev.edmodo:android-image-cropper` |
| UI | Android Support Library 28 (AppCompat, Design, CardView, ConstraintLayout), `android-gif-drawable`, `expandableTextView` |
| Build | Android Gradle Plugin 4.2.2, Gradle 6.7.1 |

## Project structure

```
app/src/main/java/com/azeem/IMG2CODE/
├── splash.java          # Splash screen
├── MainActivity1.java   # Start screen
├── selection.java       # Home menu: Image / Voice / About App / About Us
├── MainActivity.java    # Image to Code: camera/gallery, crop, OCR, TTS, save
├── MainActivity2.java   # Voice to Code: speech recognition, save
├── scrollview.java      # About App
└── MainActivity3.java   # About Us
docs/
├── screenshots/         # App screenshots
├── diagrams/            # Architecture, use case, class, activity, context, process diagrams
├── test-cases/          # Test case results (TC-01 to TC-08)
├── code-screenshots/
└── *.pdf / *.pptx       # Project report, IEEE paper, poster, presentations
```

## Design diagrams

| Architecture | Use case | Class |
|---|---|---|
| <img src="docs/diagrams/ocr-archi.png" width="260"> | <img src="docs/diagrams/ocrUsecase.png" width="260"> | <img src="docs/diagrams/ocrClass.png" width="260"> |

More diagrams are in [`docs/diagrams`](docs/diagrams).

## Building

1. Open the project in Android Studio.
2. Let Gradle sync, then run it on a device with a camera (Android 5.0+).
3. Grant the **Camera** and **Storage** permissions when asked.

> **Note:** This project was built in 2023 with the Android Support Library and `jcenter()`. JCenter has since shut down, so building it with current tooling may need `jcenter()` replaced by `mavenCentral()` and the dependencies migrated to AndroidX.

## Documentation

- [Project report](docs/IMG2CODE_Project_Report.pdf)
- [IEEE paper](docs/IMG2CODE_IEEE_Paper.pdf)
- [Poster](docs/IMG2CODE_Poster.pdf)
- [Presentation](docs/IMG2CODE_Presentation.pptx)
- [Manual testing](docs/MANUAL_TESTING.pdf)

## Author

**Azeem Khan**, MCA, PES University, Bangalore (2021–2023)
