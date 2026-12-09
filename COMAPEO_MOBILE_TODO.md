# Moving the release flow to comapeo-mobile

What is left to do in comapeo-mobile once the practice runs below pass.

## Practice runs

First round:

- [x] Start Scheduled Release creates `release/v9.x`, the RC PR and an RC build
- [x] Merging the RC PR releases nothing
- [x] Release iOS uploads to App Store Connect
- [x] Release iOS a second time for the same version
- [x] Release Android (submit unchecked) creates the tag and GitHub Release, and ends with a red X because there is no APK

Second round, after requested changes. Squash-merge the test PRs into `develop`, so their commit titles end in `(#123)`. The release notes only pick up cherry-picks with a PR number.

- [ ] Start Scheduled Release: opening the RC PR builds Android and iOS, and the PR comment links both
- [ ] Cherry-pick a merged PR onto `rc/v10.0` and comment `/build-rc`: both platforms build, and the bot adds that PR to the release notes on `rc/v10.0`
- [ ] Comment `/build-rc` again with nothing new: both platforms build, and the release notes don't change
- [ ] Merge the RC PR, then run Release Android (submit unchecked): the GitHub Release notes include the cherry-picked PR
- [ ] Start Hotfix Release `10`: the RC PR opens without starting a build
- [ ] Cherry-pick a fix onto `rc/v10.1` and comment `/build-rc`: both platforms build, and the bot adds the fix to the release notes
- [ ] Merge the hotfix PR, then run Release Android (submit unchecked): the v10.1 GitHub Release notes include the fix

## Copy over

- New: `release-android.yml`, `release-ios.yml`
- Changed: `build-rc.yml` (iOS build, no build when a hotfix PR opens, release notes job), `scheduled-release.yml`, `hotfix-release.yml` (RC PR text), `scripts/generate-cherry-pick-release-notes.sh` (reads the PR number instead of looking for `rc/vX.0`)
- Delete: `build-release.yml`
- `eas.json`: change the iOS `image` from `latest` to `macos-tahoe-26.5-xcode-26.6`. `latest` moved to Xcode 27.1, and Expo SDK 56 doesn't compile on it (`expo-modules-jsi`, "command failed with exit code 0"). Xcode 26.6 is what comapeo-mobile last built on, on 2026-11-02.

Do not copy `app.json`, `app.config.js`, the rest of `eas.json`, `.prettierignore` or `ci.yml`. Those changes only point the practice repo at the `comapeo-ios-practice` Expo project.

`generate-release-notes.sh` and `generate-cherry-pick-release-notes.sh` link issues to `digidem/release-automations-expo`. Keep comapeo-mobile's `digidem/comapeo-mobile` links when copying.

## Also needed

- `docs/Releases.md`: merging the RC PR no longer releases; describe Release Android and Release iOS, the iOS RC build, and that hotfix PRs need `/build-rc` to build.
- The workflows only run from branches that contain them. To release from a branch cut before the move (e.g. `release/v14.x`), cherry-pick them onto it first.

## Open questions

- Before moving iOS builds to Xcode 27 (a later Expo SDK), raise the iOS 15 minimum for `RNDeviceInfo` (9.0, from `react-native-device-info`) and `RNSVG` (12.4, from `react-native-svg`). Xcode 27.1 fails the build on anything below iOS 15. Xcode 26.6 accepts 12.0 and up, and only warns about `RNDeviceInfo`'s 9.0.
