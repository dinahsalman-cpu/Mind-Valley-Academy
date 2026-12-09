# Mind Valley Academy – Tarana | Version 3.1.0

Offline Android learning app for CBSE Class 10 Social Science (087), built with a Java Android WebView wrapper and bundled HTML/CSS/JavaScript.

## Included in version 3.1.0
- Existing repository/project structure and GitHub Actions workflow retained.
- Updated academy branding and Android launcher icon.
- **731 distinct MCQs** across History, Geography, Political Science and Economics. This includes the original 334-question bank and 397 non-duplicate MCQs parsed from the user-provided 400-MCQ PDF. Three duplicate prompts were excluded.
- **400 additional written / applied practice prompts:** 100 very-short-answer, 100 short-answer, 100 long-answer, 50 picture-based and 50 case-study-based.
- Subject filters, search, revealable model answers, schematic visual prompts and case passages for the additional question categories.
- MCQ selection can be changed repeatedly before submission. Previous/next navigation is available; options are locked only after submission.
- Existing offline WebView experience, chapter-wise MCQ study library, mock tests, timer, answer review, bookmarks and local test history retained.

## Question-bank notes
- Total bundled prompts: **1,131** (731 MCQs + 400 written / visual / case-study prompts).
- The PDF contributes 397 distinct MCQs after duplicate removal. Its answer key does not provide separate explanations; imported MCQs state this transparently.
- The 400 additional written / applied prompts are practice questions with model-answer guidance, not official CBSE questions or guaranteed board questions. Picture-based prompts use schematic concept-card illustrations, not official map extracts or source images.
- Verify chapter coverage against the latest CBSE curriculum and NCERT textbook before classroom or examination use. This app is a learning aid, not an official CBSE publication.

## Privacy and roles
- Role selection is a local profile/view selector, not authentication or access control.
- Saved questions, profile name and test history are stored locally in WebView storage.
- No server, cloud sync, student account system or multi-device sharing is included.
- Teacher/Admin views are informational views over the bundled question bank.

## Build debug APK
Requires JDK 17 and Gradle 8.9 (Gradle wrapper is not bundled):

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`. The included GitHub Actions workflow can build the debug APK after pushing this project to GitHub. A Play Store release requires a properly signed release build and Play Console setup.
