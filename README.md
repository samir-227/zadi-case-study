# Zadi (زادي) — Case Study

Zadi (زادي), formerly Ramadanak, is an Arabic-first Islamic daily-worship app for Android and iOS. It helps users build and keep daily worship habits with tracking, motivation and reports — in a warm, minimal Arabic UI that works offline-first.

- **Platforms:** Android and iOS
- **Availability:** Live on the App Store and Google Play
- **Language & design:** Arabic-first, warm minimal UI

> Note: this repository is a public case study describing the product and its technical decisions. The production source code is kept private and is not included here.

## Overview

Consistency is the hard part of daily worship. Zadi turns daily acts of worship into a trackable routine: users record what they complete each day, stay motivated through points, levels, streaks and challenges, and review their progress through reports.

The app started as Ramadanak and evolved into Zadi — a year-round daily-worship companion rather than a Ramadan-only experience.

## Key features

- Daily worship tracking: record and follow daily acts of worship
- Points and levels that reward consistency
- Streaks and challenges to keep motivation going
- Reports that summarise progress over time
- Offline-first: the app works without a connection, with data stored locally on the device
- Deep linking into app content
- Arabic-first, warm minimal interface designed for daily use

## Tech stack

- **Mobile:** Flutter, Dart
- **State management & architecture:** Cubit / BLoC, Clean Architecture
- **Data:** local storage with an offline-first design
- **Quality:** testing

## Architecture decisions

- **Offline-first by default.** Worship tracking happens at any time and place, including without connectivity. Data is stored locally first so the app is fully usable offline, rather than treating offline as an error state.
- **Clean Architecture layering.** Data, domain and presentation layers keep tracking, points/streak logic and reports independent from the UI, so features like challenges and levels can evolve without rewriting screens.
- **Cubit for predictable state.** Daily state, streaks and progress are managed with Cubit/BLoC, keeping loading and updated states explicit across the tracking and reports flows.
- **Arabic-first design.** The interface was designed Arabic-first — layout direction, typography and tone — rather than translated as an afterthought, giving it a warm, minimal feel suited to a daily spiritual routine.
- **Deep linking.** Links can take users directly to relevant content in the app, supporting sharing and re-engagement.

## Challenges & lessons

Motivation mechanics are easy to add and hard to balance: points, levels, streaks and challenges should encourage consistency without turning worship into a game. Designing that balance — and keeping the experience calm and minimal while the feature set grew from Ramadanak into Zadi — was the core product challenge.

Lessons from this project:

- Offline-first is a product decision, not a fallback: design local storage and state around it from the start.
- Habit features work best when progress is visible (streaks, reports) and gentle (no punishment for a missed day).
- Arabic-first design decisions affect layout, typography and content structure — they cannot be bolted on at the end.

## About this repository

This is a public case study only. The production source code is private and is not included here.

---

Samir Medhat Elnawawy — Flutter Developer · https://github.com/samir-227 · https://www.linkedin.com/in/samir-medhat-elnawawy/
