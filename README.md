# FitTrack for Android

FitTrack is a personal fitness-tracking app built individually over approximately six to seven months with AI-assisted development tools. AI assisted the development process; the app itself does not use an AI model for coaching or nutrition estimates.

## Download the Android preview

[**Download FitTrack for Android (APK)**](https://github.com/rakkyun/FitTrack-Android-Release/releases/download/v1.0.0-preview.1/FitTrack-Android-v1.0.0-preview.1.apk)

Requires Android 7.0 or later (API 24+) and an internet connection. This is an internal EAS preview build shared for evaluation, not a production or Google Play release. The Render-hosted FitTrack API and Supabase PostgreSQL database must be available.

## What FitTrack does

- Provides account sign-in and a home dashboard for recent workouts and manually logged nutrition.
- Offers guided workout plans, a searchable exercise library, custom routines, session timers, set logging, and workout history.
- Tracks progress with training volume, estimated strength, personal records, workout XP, streaks, achievements, and weekly challenges.
- Supports friend requests, shared workout activity, comparisons, and friends/global leaderboards.
- Includes training preferences, profile and workout visibility controls, profile photos, and light/dark appearance settings.

Nutrition values are entered by the user. Training preferences sort existing plans using simple rules; they do not generate medical or personalized coaching advice.

## Technology and architecture

- **Android client:** Expo, React Native, TypeScript, and Expo Router.
- **API:** Node.js and Express REST API, hosted on Render for the preview and separately from this repository.
- **Hosted data:** Supabase-hosted PostgreSQL. Docker Compose runs the API and a local PostgreSQL container for development.

```mermaid
flowchart LR
  A[Android preview<br/>Expo / React Native / TypeScript] -->|HTTPS REST| B[Render-hosted API<br/>Node.js / Express]
  B --> C[(Supabase-hosted PostgreSQL)]
  subgraph local[Local development]
    D[Expo app] -->|HTTP| E[Express API]
    E --> F[(PostgreSQL container)]
  end
```

The source code and its Git history remain in a separate private repository. This repository contains release information and the downloadable APK only.

## Installation instructions

1. Download the APK using the link above.
2. If Android prompts you, allow your browser or file manager to install apps from this source.
3. Open the downloaded APK and follow the install prompt.
4. Launch FitTrack and create an account. The app needs its hosted API to be available.

This preview build is about 110 MB. Backend availability may change.

## Privacy and limitations

FitTrack can process account details, profile photos and preferences, body-weight information, workout and set history, nutrition entries, and friend/leaderboard activity. Profile and workout visibility settings affect what is shared. Public leaderboard entries are visible to other users.

This is a preview build. Do not enter information you would not want stored by the hosted service. Do not include credentials, private health details, or account data in public GitHub issues. A fuller privacy notice, including retention and account deletion details, must be completed before this becomes a stable public release.

FitTrack is a personal fitness-tracking tool, not medical advice or a substitute for professional guidance.

## Feedback

Use GitHub Issues for app feedback or bug reports. Remove personal information, access tokens, and account details from screenshots and logs before posting.

## Source and licensing

The app source code is intentionally not published in this repository. No open-source license for the FitTrack source code is granted here. Third-party components remain subject to their respective licenses.