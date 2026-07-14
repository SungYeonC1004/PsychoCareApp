# PsychoCare — Photo-Based Mental Care App

> 🇰🇷 [한국어 README](README.ko.md)

An Android app that analyzes the photos you take to understand your emotional state, hobbies, and lifestyle patterns — then provides psychological counseling through an **on-device Gemma LLM**.

**Everything runs on the phone. No photo, profile, or conversation ever leaves the device.**

## How It Works

```
[DCIM/Camera photos]
    │
    ▼  Filename algorithm (FilenameParser.kt)
    │   filters out downloads/screenshots/messenger images,
    │   parses capture date/time from camera filename patterns
    │
    ▼  Timezone algorithm (TimezoneAlgorithm.kt)
    │   EXIF OffsetTime (HIGH) → GPS coords (MEDIUM) → device timezone (LOW)
    │
    ▼  ML Kit analysis (PhotoAnalyzer.kt)
    │   face detection → emotion (HAPPY/SAD/ANGRY/SURPRISED/NEUTRAL)
    │   image labeling → place/activity/object tags → 60+ hobby categories
    │
    ▼  Profile builder (UserProfileBuilder.kt)
    │   emotion distribution & score (-1.0 ~ +1.0), volatility,
    │   top-5 interests, active hours, social pattern
    │
    ▼  Gemma chatbot (GemmaChatbot.kt)
        profile-aware system prompt, streaming responses,
        10-turn history, crisis-signal detection → referral guidance
```

## Key Algorithms

**Filename parsing** — recognizes camera patterns per manufacturer (`20240315_143022.jpg`, `IMG_20240315_143022.jpg`, `IMG_1234.HEIC`) while excluding Screenshot/KakaoTalk/Instagram files, so only photos the user actually took are analyzed.

**Timezone resolution** — three-tier fallback with confidence levels: EXIF offset tag → GPS-based timezone lookup → device default.

**Emotion classification** — maps ML Kit face signals (smiling probability, eye openness) to five emotion classes.

## Project Structure

```
app/src/main/java/com/psychocare/
├── algorithm/      # FilenameParser, TimezoneAlgorithm
├── analyzer/       # PhotoAnalyzer (ML Kit), UserProfileBuilder
├── chatbot/        # GemmaChatbot (MediaPipe LLM inference)
├── repository/     # photo loading pipeline
├── viewmodel/      # app state
└── ui/screens/     # Home (analysis) / Chat (counseling) / Profile
```

## Setup

1. **Download the Gemma model** (~1.5 GB) from [Kaggle](https://www.kaggle.com/models/google/gemma/tfLite/gemma-2b-it-gpu-int4) and place it at
   `app/src/main/assets/models/gemma-2b-it-gpu-int4.bin`
2. Build in **Android Studio** and run — the app requests `READ_MEDIA_IMAGES` and `ACCESS_MEDIA_LOCATION` at startup
3. Default photo folder is `/sdcard/DCIM/Camera` (changeable in the app)

**Requirements**: 4 GB+ RAM recommended for on-device LLM inference.

## Disclaimer

The AI counselor does not replace professional medical or psychological services. When crisis signals are detected, the app guides the user toward professional help.
