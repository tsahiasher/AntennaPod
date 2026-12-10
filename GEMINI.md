# Project Rules

## Branching & Merging
- Always create new feature/fix branches from `fixes`.
- Never develop or push code directly onto `fixes`. Always make changes on a dedicated feature/fix branch and then merge that branch into `fixes`.
- Prefer using an existing branch, if topic is similar to a change, than on creating a new branch. Create a new branch only if the change does not match to any existing branch.

## Building & Testing
- Do not build without being asked for.
- Builds are always signed **Play Release** (`playRelease`) APKs using `.\build_release.bat`.
- In PowerShell, load the Windows Machine environment variables (`JAVA_HOME`, `ANDROID_HOME`, and `Path`) before running `.\build_release.bat`.
- Never commit `build_release.bat` or `*.jks`.
- When building for initial testing, you may build from the feature/fix branch.
- The final test build before release must always be built from `fixes`.

## Git Commits & Pushes
- Never commit or push automatically. Only commit or push when explicitly instructed by the user.

## New Version Release Workflow
When the user says the code is ready for a new version (this counts as approval to commit and push):
1. Merge the feature/fix branch(es) into `fixes`.
2. Update `README.md` with the new changes under the new release section.
3. Bump both `versionName` (to the next `custom.<N>`) and `versionCode` (+1) in `app/build.gradle`.
4. Build the final Play Release APK from `fixes` using `.\build_release.bat`.
5. Commit all relevant branches and push everything to remote.
