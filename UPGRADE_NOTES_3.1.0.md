# Version 3.1.0 upgrade notes

- Preserved the original Android application ID, package namespace, Java WebView wrapper, project structure and GitHub Actions workflow.
- Updated app version to 3.1.0 / versionCode 3 and added launcher icon assets for all standard density buckets.
- Bundled 731 distinct MCQs: 334 existing + 397 unique questions from the uploaded PDF after excluding three exact duplicate prompts.
- Bundled 400 additional practice prompts: 100 very short, 100 short, 100 long, 50 picture-based and 50 case-study-based.
- Added a Written & Visual Practice view with category/subject filtering, search, diagrams/case passages and revealable model answers.
- Changed MCQ selection so answers remain changeable until the test is submitted; added previous navigation and explicit submit confirmation.
- JavaScript syntax check and data-count/JSON validation passed. A full Android Gradle build was not run in the preparation environment because Gradle is not installed; GitHub Actions must confirm the APK build after the source is committed.
