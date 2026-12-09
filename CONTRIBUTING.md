# Contributing to NoiosoOS

Thanks for wanting to help. NoiosoOS is a minimalist, privacy-first Android project, and every contribution, big or small, is welcome.

## Ways to help

- **Try the apps.** Install NoiosoHome or NoiosoPhone and tell us what works and what doesn't.
- **Report bugs.** Open an issue with clear steps to reproduce.
- **Suggest ideas.** Share them in [Discussions](https://github.com/GaM1ngN0tDev/NoiosoOS/discussions) first, so we can talk them through.
- **Translate.** Help translate the launcher and app strings.
- **Write code.** Pick an issue labeled `good first issue` or `help wanted`.
- **Build automation.** Help set up GitHub Actions to build the apps and, later, system images.
- **Add device support.** Tell us which phone you'd like to see next.

## Before you start

For anything bigger than a small fix, please open an issue or a Discussion first. It saves you from building something that doesn't fit the project.

Keep the spirit of the project in mind. NoiosoOS is meant to be calm and boring on purpose:

- No tracking, analytics or ads, ever.
- No unnecessary permissions. If a feature needs one, explain why in the pull request.
- Black background, white text, minimal interface. Don't add decoration or attention-grabbing elements.
- Prefer simple, readable code over clever code.

## Setting up

1. Fork the repository and clone your fork:
   ```
   git clone https://github.com/<your-username>/NoiosoOS.git
   ```
2. Open the app you want to work on (for example `NoiosoHome` or `NoiosoPhone`) in Android Studio as its own project: **File → Open**, then pick that folder.
3. Let Gradle sync, then run it on a device or emulator. The apps target Android 13 or newer (minSdk 33).

No accounts or API keys are needed to build.

## Making a change

1. Create a branch from `main` with a short, descriptive name, such as `fix-dialer-crash` or `translate-italian`.
2. Make your change. Keep each pull request focused on one thing.
3. Test it on a real device or an emulator.
4. Commit with a clear message that says what changed and why.
5. Push your branch and open a pull request against `main`.

In your pull request, please include:

- What the change does and why
- How you tested it
- Screenshots, if the interface changed

## Translations

If you want to translate an app, add a new `values-<language code>` folder next to the default `values` folder and translate `strings.xml`. Keep the meaning, not necessarily the exact wording, and keep the tone short and plain.

## Reporting bugs

Please include:

- Which app (NoiosoHome, NoiosoPhone, and so on)
- Your phone model and Android version
- What you expected to happen and what happened instead
- Steps to reproduce it

**Security problems are different.** Please don't report them in a public issue. See [SECURITY.md](SECURITY.md).

## Be kind

This is a community we build together. Be respectful, welcome newcomers, and assume good intentions. Harassment or abuse isn't tolerated.

## License

By contributing, you agree that your contributions are licensed under the project's [Apache License 2.0](LICENSE).
