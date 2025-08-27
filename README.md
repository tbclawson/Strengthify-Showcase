# Strengthify - A Smart Workout Companion

**Status:** In Development

Strengthify is a native Android application designed to make fitness accessible and sustainable. It's for people who want to stay fit for life's adventures, not make fitness their entire life. The vision is to remove the guesswork from working out by allowing users to seamlessly discover and integrate routines from their favorite fitness influencers.

[View Demo Video] ## The Vision & The Problem

I enjoy working out so I can always do the things I love, like playing soccer. However, I found the process of creating the "perfect" workout and tracking optimal volume to be a major barrier. Strengthify solves this by focusing on consistency and guidance over complexity. It started as a personal tracker and is evolving into a platform for guided, community-driven fitness.

## Features

* **Intuitive Workout Logging:** A clean, fast interface for tracking sets, reps, and weights.
* **Routine Library:** Save your favorite workouts for quick access.
* **Progress Visualization:** (Planned) Simple charts to track your strength gains over time.
* **Influencer Integration:** (Vision) Discover and import routines directly from top fitness creators.

## Technical Deep Dive & Architecture

This project is a deep dive into modern Android development practices, built with a focus on scalability and maintainability.

* **Architecture:** The app is built on a **local-first MVVM (Model-View-ViewModel)** architecture. This ensures a reactive UI, a clean separation of concerns, and full offline functionality for a seamless user experience.
* **UI:** The user interface is developed declaratively using **Kotlin** and **Jetpack Compose**, allowing for a flexible, modern, and easily maintainable UI layer.
* **Data Modeling:** A key challenge was designing a robust data model to handle the complex relationships between users, workouts, exercises, and historical logs.

![Architecture Diagram](assets/mvvm-diagram.png) ## Technology Stack

* **Language:** Kotlin
* **UI:** Jetpack Compose
* **Architecture:** MVVM
* **Backend (Planned):** Python/Django for user accounts, a social graph, and hosting influencer content.
* **Future Tech:** Exploring Machine Learning models for biometric analysis and rep counting via smartwatch integration.

