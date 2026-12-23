# Zadi (زادي) — Case Study

Zadi (زادي), formerly Ramadanak (رمضانك), is a premium, offline-first Flutter daily worship companion. Arabic-first with full RTL support, AI-free, with Hive local storage and a year-round Hijri calendar.

- **Platforms:** Android and iOS
- **Availability:** Live on the App Store and Google Play
- **Design:** Arabic-first RTL, Material 3, Cairo / Amiri typography

> Note: this repository is a public case study describing the product and its technical decisions. The production source code (ramadanak) is kept private and is not included here.

## Overview

Consistency is the hard part of daily worship. Zadi turns daily acts of worship into a trackable, motivating routine — prayers, Quran, adhkar, fasting and charity — with a daily score, streaks, points, levels, challenges, analytics and smart reminders, all working offline.

The app started as Ramadanak (رمضانك) and evolved into Zadi (زادي): a year-round daily worship companion built around the Hijri calendar, not only Ramadan.

## Key features

### Intelligent dashboard

- Daily score weighted across worship areas: prayers 40%, Quran 30%, adhkar 20%, taraweeh/qiyam 10%
- Streaks, Zad points and 4 progression levels
- Time-aware greetings, journey countdown and a live fasting card

### Prayer tracking

- Local prayer times calculated with the `adhan` package
- The 5 fard prayers tracked as on-time or late
- 12 rawatib (sunnah prayers), plus taraweeh, witr and qiyam

### Quran companion and Mushaf reader

- Full 604-page Mushaf reader (`qcf_quran`)
- Khatma progress and reading sessions with daily goals
- Surah and juz index
- Full-text Arabic verse search across ~6,200 verses
- Bookmarks

### Adhkar and fasting

- Categorized adhkar sets, including Hijri occasion sets
- Year-round fasting: Ramadan countdown with iftar/suhoor times, plus voluntary fasts
- Daily charity logging

### Analytics, challenges and notifications

- Analytics across 4 tabs with `fl_chart` visualisations and an activity heatmap
- 13 challenges with badges, plus a seasonal Ramadan system
- Smart notifications via Workmanager: prayer, adhkar, Quran, streak-rescue and occasion reminders, with an Android 14+ exact-alarm fallback

## Tech stack

- **Mobile:** Flutter, Dart, Material 3
- **State management:** Provider
- **Local storage:** Hive (offline-first)
- **Background & notifications:** workmanager, flutter_local_notifications
- **Islamic data:** adhan (prayer times), hijri (Hijri calendar), quran / qcf_quran (Mushaf)
- **UI & charts:** google_fonts (Cairo, Amiri), fl_chart

## Architecture

Feature-first architecture:

- `lib/core` — shared foundations (theme, utilities, common services)
- `lib/data` — local data layer built on Hive
- `lib/features` — self-contained feature modules (dashboard, prayers, Quran, adhkar, fasting, analytics, challenges, notifications)

Offline-first by design: all user data lives locally in Hive, prayer times are calculated on-device with `adhan`, and reminders are scheduled locally through Workmanager — no account or connection is needed for the core experience, and no AI features are involved.

## Challenges & lessons

- **Motivation without gamifying worship.** Points, levels, streaks and 13 challenges had to encourage consistency while keeping the experience calm and premium — the weighted daily score (prayers/Quran/adhkar/taraweeh-qiyam) was key to making progress feel fair.
- **Reliable reminders on modern Android.** Prayer and streak-rescue notifications must fire on time; Android 14+ exact-alarm restrictions required a fallback scheduling strategy via Workmanager.
- **A real Mushaf experience.** Rendering the full 604-page Mushaf with khatma tracking, bookmarks and full-text Arabic search across ~6,200 verses — all offline — demanded careful local data design.
- **Arabic-first RTL.** Layout, typography (Cairo/Amiri) and Hijri dates were designed Arabic-first, not translated afterwards.

## About this repository

This is a public case study only. The production source code is private and is not included here.

---

Samir Medhat Elnawawy — Flutter Developer · https://github.com/samir-227 · https://www.linkedin.com/in/samir-medhat-elnawawy/
