# Automation

A starter Android project used to practice **continuous integration with GitHub Actions**. Every pull request is built and tested automatically.

## Why this project matters

Automated builds catch broken code before it is merged. This repo shows a complete, minimal CI setup for an Android app, which is the base of any team workflow.

## How it works

The workflow in `.github/workflows/android_build.yml` runs on every **pull request** and:

1. Checks out the code.
2. Sets up a JDK.
3. Runs the unit tests with `./gradlew test`.
4. Builds the project with `./gradlew assemble`.

If any step fails, the pull request check fails.

## Branch and PR workflow

The commit history shows the workflow being developed through pull requests: a feature branch (`actions`) added the workflow and a second branch (`test_actions`) was used to confirm it triggers on a PR.

## The app

The app itself is a default Android template (`MainActivity` with an empty layout). It is kept simple on purpose so the focus stays on the pipeline.

- Kotlin, AndroidX, Material Components
- Min SDK 21, target SDK 30
- Gradle 6.7.1, Android Gradle Plugin 4.2.1

## Possible next steps

- Run the workflow on `push` to `master` as well.
- Cache Gradle dependencies to speed up builds.
- Add lint and a release APK artifact upload.
- Add real unit tests to give the `test` step something to check.

