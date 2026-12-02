# OnboardingAuthScreens

> Onboarding splash screens with animated sign-in and sign-up screens - built with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Screens](https://img.shields.io/badge/Screens-Splash%20%2B%20Auth-000000)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A Flutter onboarding flow: four animated splash pages about team collaboration, then sign-in and sign-up screens. Navigation between the screens works, but there is no auth behind them - it is UI only.

## Features

- Splash screen with a 4-page swipeable intro, fade-in animations and animated dots
- "Enterprise Team Collaboration" intro pages with illustrations
- Sign-in screen: email or phone number + password, with a link to register
- Sign-up screen: username + email or phone number + password, with a link to log in
- Fade animations (opacity + slide) on splash content
- Proportionate sizing based on a 375x812 design

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Animations | `simple_animations` 1.3.3 |
| Icons | `cupertino_icons` 1.0.0 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/OnboardingAuthScreens.git
cd OnboardingAuthScreens
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart              # Entry point, home SplashScreen
  splash_screen.dart     # 4-page intro with dots + SIGN IN / SIGN UP buttons
  splash_content.dart    # One intro page (image + heading + text)
  sing_in.dart           # Sign-in screen (note: file name misspelled "sing")
  sign_up.dart           # Sign-up screen
  Animation/             # FadeAnimation (opacity + slide)
  configuration.dart     # SizeConfig, proportionate sizing
assets/images/           # 4 splash illustrations (+ new.jpg, unused)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
