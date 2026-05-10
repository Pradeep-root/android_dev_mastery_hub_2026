<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/Android_robot.svg/200px-Android_robot.svg.png" width="100" alt="Android Logo"/>

# 🤖 Android Dev Mastery Hub 2026

**The most comprehensive, curated study repository for Android development — from zero to production-ready.**

[![Android](https://img.shields.io/badge/Android-2026-brightgreen?logo=android)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-purple?logo=kotlin)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Latest-blue?logo=jetpackcompose)](https://developer.android.com/compose)
[![Stars](https://img.shields.io/github/stars/yourusername/android-dev-mastery?style=social)](.)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> 🚀 **Whether you're a beginner building your first app or a senior engineer keeping up with the latest industry trends — this repo has everything you need.**

</div>

---

## 📖 Table of Contents

- [Why This Repo?](#-why-this-repo)
- [🗺️ Learning Roadmap](#️-learning-roadmap)
- [1. Foundations](#1--foundations)
- [2. Kotlin Deep Dive](#2--kotlin-deep-dive)
- [3. Jetpack Compose (UI)](#3--jetpack-compose-ui)
- [4. Architecture Patterns](#4--architecture-patterns)
- [5. Jetpack Libraries](#5--jetpack-libraries)
- [6. Networking & Data](#6--networking--data)
- [7. Coroutines & Flow](#7--coroutines--flow)
- [8. Dependency Injection](#8--dependency-injection)
- [9. Testing](#9--testing)
- [10. Performance & Optimization](#10--performance--optimization)
- [11. Security](#11--security)
- [12. AI & ML on Device](#12--ai--ml-on-device)
- [13. Modern App Distribution](#13--modern-app-distribution)
- [14. 🔥 Industry Hot Topics 2026](#14--industry-hot-topics-2026)
- [Example GitHub Projects](#-example-github-projects-to-study)
- [Official Resources](#-official-resources)
- [YouTube Channels](#-youtube-channels)
- [Newsletters & Blogs](#-newsletters--blogs)
- [Practice & Challenges](#-practice--challenges)
- [Contributing](#-contributing)

---

## 💡 Why This Repo?

Most Android learning resources are either outdated, scattered, or too basic. This repository brings together:

- ✅ **Curated, industry-relevant resources only** — no fluff
- ✅ **Organized by skill level** (Beginner / Intermediate / Advanced)
- ✅ **Real-world example projects** you can actually learn from
- ✅ **2026 industry standards** — what companies are actually hiring for
- ✅ **Regular updates** as the ecosystem evolves

---

## 🗺️ Learning Roadmap

```
BEGINNER
   │
   ├── Kotlin Basics → OOP → Functional Programming
   ├── Android Fundamentals (Activities, Fragments, Lifecycle)
   ├── XML Layouts → Jetpack Compose Basics
   └── Git + Basic Architecture
   
INTERMEDIATE
   │
   ├── Jetpack Compose (Advanced)
   ├── MVVM / MVI Architecture
   ├── Coroutines & Flow
   ├── Retrofit + Room + DataStore
   ├── Hilt (Dependency Injection)
   └── Unit Testing + UI Testing
   
ADVANCED / SENIOR
   │
   ├── KMP (Kotlin Multiplatform)
   ├── Performance Profiling & Optimization
   ├── CI/CD + App Distribution
   ├── On-Device AI/ML (Gemini Nano, LiteRT)
   ├── Security Best Practices
   ├── Custom Composables & Animations
   └── Modularization & Scalable Architecture
```

---

## 1. 🏗 Foundations

> Start here if you are new to Android.

### Official Getting Started
| Resource | Level | Link |
|---|---|---|
| Android Basics with Compose (Google Codelabs) | 🟢 Beginner | [developer.android.com/courses/android-basics-compose/course](https://developer.android.com/courses/android-basics-compose/course) |
| Android Developer Fundamentals | 🟢 Beginner | [developer.android.com/training](https://developer.android.com/training) |
| Build Your First Android App | 🟢 Beginner | [developer.android.com/codelabs/basic-android-kotlin-compose-first-app](https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app) |

### Concepts to Master
- Activity & Fragment lifecycle
- Intents (explicit & implicit)
- Permissions handling (runtime permissions)
- Context and Application class
- Build system (Gradle + KTS)
- Android Manifest
- View system basics (even if you'll move to Compose)

### Recommended Book
- 📖 **"Android Programming: The Big Nerd Ranch Guide" (5th ed.)** — Best structured beginner book

---

## 2. 🟣 Kotlin Deep Dive

> Kotlin is the language. Learn it well.

### Courses & Docs
| Resource | Level | Link |
|---|---|---|
| Kotlin Official Docs | 🟢 All levels | [kotlinlang.org/docs](https://kotlinlang.org/docs/home.html) |
| Kotlin Koans (Interactive exercises) | 🟢 Beginner | [play.kotlinlang.org/koans](https://play.kotlinlang.org/koans/overview) |
| Kotlin by JetBrains (Coursera) | 🟡 Intermediate | [coursera.org/learn/kotlin-for-java-developers](https://www.coursera.org/learn/kotlin-for-java-developers) |
| Effective Kotlin (Book) | 🔴 Advanced | [kt.academy/book/effectivekotlin](https://kt.academy/book/effectivekotlin) |

### Topics You Must Know
- Null safety & smart casts
- Data classes, sealed classes, inline classes
- Extension functions
- Lambdas & higher-order functions
- Scope functions (`let`, `run`, `apply`, `also`, `with`)
- Delegation (`by lazy`, `observable`)
- Generics & variance (in/out)
- Coroutines (see Section 7)
- Kotlin 2.x features: K2 compiler, improved type inference

---

## 3. 🎨 Jetpack Compose (UI)

> **The standard for Android UI in 2026.** If you're still only doing XML, it's time to switch.

### Learning Path
| Resource | Level | Link |
|---|---|---|
| Jetpack Compose Basics Codelab | 🟢 Beginner | [developer.android.com/codelabs/jetpack-compose-basics](https://developer.android.com/codelabs/jetpack-compose-basics) |
| Compose Pathway | 🟢 Beginner | [developer.android.com/courses/pathways/compose](https://developer.android.com/courses/pathways/compose) |
| Thinking in Compose | 🟡 Intermediate | [developer.android.com/jetpack/compose/mental-model](https://developer.android.com/jetpack/compose/mental-model) |
| Compose API Guidelines | 🔴 Advanced | [github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md](https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md) |
| Advanced Compose State | 🔴 Advanced | [developer.android.com/jetpack/compose/state-advanced](https://developer.android.com/jetpack/compose/state-advanced) |

### Key Compose Topics
- Composable functions & recomposition
- State management (`remember`, `rememberSaveable`, `State<T>`)
- Side effects (`LaunchedEffect`, `DisposableEffect`, `SideEffect`)
- Layouts (`Box`, `Row`, `Column`, `LazyColumn`, `LazyGrid`)
- Material 3 (M3) design system
- Custom theming (colors, typography, shapes)
- Navigation (Navigation Compose)
- Animations (`AnimatedVisibility`, `animate*AsState`, `Transition`)
- Custom `Layout` and `Canvas` drawing
- Compose interoperability with Views

---

## 4. 🏛 Architecture Patterns

> Good architecture = maintainable apps. This is what separates junior from senior.

### Resources
| Resource | Level | Link |
|---|---|---|
| Guide to App Architecture (Official) | 🟡 Intermediate | [developer.android.com/topic/architecture](https://developer.android.com/topic/architecture) |
| MVVM in Android | 🟡 Intermediate | [developer.android.com/topic/architecture#recommended-app-arch](https://developer.android.com/topic/architecture#recommended-app-arch) |
| MVI Architecture | 🔴 Advanced | [hannesdorfmann.com/android/model-view-intent](http://hannesdorfmann.com/android/model-view-intent) |
| Modularization Guide | 🔴 Advanced | [developer.android.com/topic/modularization](https://developer.android.com/topic/modularization) |

### Patterns Overview

| Pattern | Use Case | Complexity |
|---|---|---|
| MVVM | Standard apps, recommended by Google | 🟡 Medium |
| MVI | Complex state, unidirectional data flow | 🔴 High |
| Clean Architecture | Large-scale, multi-module apps | 🔴 High |

### Layers You Should Know
```
UI Layer         → Composables + ViewModels + UI State
Domain Layer     → UseCases + Repository Interfaces
Data Layer       → Repository Impls + Room + Retrofit + DataStore
```

---

## 5. 📚 Jetpack Libraries

> The backbone of modern Android apps.

| Library | Purpose | Docs |
|---|---|---|
| **ViewModel** | Survive config changes, manage UI state | [link](https://developer.android.com/topic/libraries/architecture/viewmodel) |
| **LiveData / StateFlow** | Reactive state observation | [link](https://developer.android.com/topic/libraries/architecture/livedata) |
| **Navigation Component** | In-app navigation, deep links | [link](https://developer.android.com/guide/navigation) |
| **Room** | Local SQLite database (ORM) | [link](https://developer.android.com/training/data-storage/room) |
| **DataStore** | Replace SharedPreferences | [link](https://developer.android.com/topic/libraries/architecture/datastore) |
| **WorkManager** | Background tasks, guaranteed execution | [link](https://developer.android.com/topic/libraries/architecture/workmanager) |
| **Paging 3** | Load large data sets efficiently | [link](https://developer.android.com/topic/libraries/architecture/paging/v3-overview) |
| **CameraX** | Camera features, unified API | [link](https://developer.android.com/training/camerax) |
| **Biometric** | Fingerprint / face auth | [link](https://developer.android.com/training/sign-in/biometric-auth) |
| **Compose BOM** | Bill of Materials for Compose versions | [link](https://developer.android.com/jetpack/compose/bom) |

---

## 6. 🌐 Networking & Data

### Networking
| Library | Docs | Notes |
|---|---|---|
| **Retrofit 2** | [square.github.io/retrofit](https://square.github.io/retrofit/) | Standard HTTP client |
| **OkHttp** | [square.github.io/okhttp](https://square.github.io/okhttp/) | Retrofit's engine, interceptors |
| **Ktor Client** | [ktor.io/docs/client-create-new-application.html](https://ktor.io/docs/client-create-new-application.html) | Kotlin-native, great for KMP |
| **Kotlinx.serialization** | [github.com/Kotlin/kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) | Kotlin-first JSON parsing |
| **Gson / Moshi** | — | Legacy JSON options |

### Local Storage
| Library | Use Case | Docs |
|---|---|---|
| **Room** | Structured DB queries, migrations | [link](https://developer.android.com/training/data-storage/room) |
| **DataStore (Preferences)** | Key-value settings | [link](https://developer.android.com/topic/libraries/architecture/datastore) |
| **DataStore (Proto)** | Typed settings with protobuf | [link](https://developer.android.com/topic/libraries/architecture/datastore#proto-datastore) |

### Image Loading
| Library | Link |
|---|---|
| **Coil 3** (Kotlin-first, Compose-native) | [coil-kt.github.io/coil](https://coil-kt.github.io/coil/) |
| **Glide** | [bumptech.github.io/glide](https://bumptech.github.io/glide/) |

---

## 7. ⚡ Coroutines & Flow

> Asynchronous programming in Kotlin. **Non-negotiable skill for any Android job.**

### Resources
| Resource | Level | Link |
|---|---|---|
| Coroutines Guide (Official) | 🟡 Intermediate | [kotlinlang.org/docs/coroutines-guide.html](https://kotlinlang.org/docs/coroutines-guide.html) |
| Kotlin Flow in Android | 🟡 Intermediate | [developer.android.com/kotlin/flow](https://developer.android.com/kotlin/flow) |
| StateFlow & SharedFlow | 🔴 Advanced | [developer.android.com/kotlin/flow/stateflow-and-sharedflow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow) |
| Coroutines Best Practices | 🔴 Advanced | [developer.android.com/kotlin/coroutines/coroutines-best-practices](https://developer.android.com/kotlin/coroutines/coroutines-best-practices) |
| Manuel Vivo — Coroutines Course | 🟡 Intermediate | [youtube.com/watch?v=Mj5P47F6nJg](https://www.youtube.com/watch?v=Mj5P47F6nJg) |

### Must-Know Concepts
- `suspend` functions, `async`/`await`
- `CoroutineScope`, `viewModelScope`, `lifecycleScope`
- Dispatchers (`Main`, `IO`, `Default`)
- `Flow`, `StateFlow`, `SharedFlow`
- Cold vs Hot flows
- Flow operators: `map`, `filter`, `flatMapLatest`, `combine`, `zip`
- Exception handling (`try/catch`, `CoroutineExceptionHandler`)
- Structured concurrency

---

## 8. 💉 Dependency Injection

### Hilt (Recommended)
| Resource | Level | Link |
|---|---|---|
| Hilt Official Docs | 🟡 Intermediate | [developer.android.com/training/dependency-injection/hilt-android](https://developer.android.com/training/dependency-injection/hilt-android) |
| Hilt Codelab | 🟡 Intermediate | [developer.android.com/codelabs/android-hilt](https://developer.android.com/codelabs/android-hilt) |
| DI in Android (Overview) | 🟡 Intermediate | [developer.android.com/training/dependency-injection](https://developer.android.com/training/dependency-injection) |

### Koin (Alternative, popular in KMP)
| Resource | Link |
|---|---|
| Koin Official Site | [insert.koin.io](https://insert.koin.io) |
| Koin for KMP | [insert.koin.io/docs/setup/kmp](https://insert.koin.io/docs/setup/kmp) |

---

## 9. 🧪 Testing

> You can't be a senior dev without solid testing skills.

### Resources
| Resource | Level | Link |
|---|---|---|
| Testing in Android (Official) | 🟡 Intermediate | [developer.android.com/training/testing](https://developer.android.com/training/testing) |
| Testing Codelab | 🟡 Intermediate | [developer.android.com/codelabs/advanced-android-kotlin-testing-basics](https://developer.android.com/codelabs/advanced-android-kotlin-testing-basics) |
| Compose Testing Docs | 🟡 Intermediate | [developer.android.com/jetpack/compose/testing](https://developer.android.com/jetpack/compose/testing) |

### Testing Libraries
| Library | Use Case |
|---|---|
| **JUnit 4/5** | Unit tests |
| **MockK** | Kotlin mocking |
| **Turbine** | Flow testing |
| **Espresso** | UI tests (View system) |
| **Compose Test** | UI tests for Compose |
| **Robolectric** | Android unit tests on JVM |
| **Truth** | Fluent assertions (Google) |

### Testing Pyramid
```
        ⬡ E2E Tests      (few, slow, expensive)
       ⬡⬡⬡ Integration Tests
     ⬡⬡⬡⬡⬡⬡ Unit Tests    (many, fast, cheap)
```

---

## 10. 🚀 Performance & Optimization

| Resource | Link |
|---|---|
| Android Performance Patterns (YouTube) | [youtube.com/playlist?list=PLWz5rJ2EKKc9CBxr3BVjPTPoDPLdPIFCE](https://www.youtube.com/playlist?list=PLWz5rJ2EKKc9CBxr3BVjPTPoDPLdPIFCE) |
| Baseline Profiles (Official) | [developer.android.com/topic/performance/baselineprofiles/overview](https://developer.android.com/topic/performance/baselineprofiles/overview) |
| App Startup Library | [developer.android.com/topic/libraries/app-startup](https://developer.android.com/topic/libraries/app-startup) |
| Compose Performance | [developer.android.com/jetpack/compose/performance](https://developer.android.com/jetpack/compose/performance) |
| Android Profiler Guide | [developer.android.com/studio/profile](https://developer.android.com/studio/profile) |
| Memory Optimization | [developer.android.com/topic/performance/memory-overview](https://developer.android.com/topic/performance/memory-overview) |

### Key Topics
- Baseline Profiles & Macrobenchmark
- `@Stable` and `@Immutable` in Compose for recomposition control
- Lazy layout performance (`key` parameter, `contentType`)
- R8 / ProGuard shrinking and obfuscation
- App size reduction strategies
- ANR detection and prevention
- Battery optimization

---

## 11. 🔒 Security

| Resource | Link |
|---|---|
| Android Security Best Practices | [developer.android.com/topic/security/best-practices](https://developer.android.com/topic/security/best-practices) |
| Security-crypto library | [developer.android.com/topic/security/data](https://developer.android.com/topic/security/data) |
| Network Security Config | [developer.android.com/training/articles/security-config](https://developer.android.com/training/articles/security-config) |
| OWASP Mobile Top 10 | [owasp.org/www-project-mobile-top-10](https://owasp.org/www-project-mobile-top-10/) |

### Key Topics
- EncryptedSharedPreferences / EncryptedFile
- Android Keystore System
- Certificate pinning
- Proguard / R8 code obfuscation
- Root detection
- Biometric authentication
- Secure IPC (Binder security)

---

## 12. 🤖 AI & ML on Device

> **The hottest topic in 2026.** Companies want engineers who can integrate AI into mobile apps.

### On-Device AI (Google)
| Resource | Link |
|---|---|
| **Gemini Nano (AICore)** — On-device LLM | [developer.android.com/ai/aicore](https://developer.android.com/ai/aicore) |
| **LiteRT** (formerly TensorFlow Lite) | [ai.google.dev/edge/litert](https://ai.google.dev/edge/litert) |
| **ML Kit** — Ready-made ML APIs | [developers.google.com/ml-kit](https://developers.google.com/ml-kit) |
| **MediaPipe** — Real-time ML pipelines | [developers.google.com/mediapipe](https://developers.google.com/mediapipe) |
| **Google AI Edge Gallery** (Sample App) | [github.com/google-ai-edge/gallery](https://github.com/google-ai-edge/gallery) |

### Gemini API (Cloud)
| Resource | Link |
|---|---|
| Gemini API Quickstart for Android | [ai.google.dev/gemini-api/docs/quickstart?lang=android](https://ai.google.dev/gemini-api/docs/quickstart?lang=android) |
| Google AI SDK for Android | [github.com/google/generative-ai-android](https://github.com/google/generative-ai-android) |
| Firebase AI Logic (Vertex AI) | [firebase.google.com/docs/vertex-ai](https://firebase.google.com/docs/vertex-ai) |

### Features to Build in 2026
- Image analysis & object detection (ML Kit)
- On-device text summarization (Gemini Nano)
- Smart reply / prompt suggestions
- Real-time translation
- Document scanning & OCR

---

## 13. 📦 Modern App Distribution

| Topic | Resource |
|---|---|
| **CI/CD with GitHub Actions** | [docs.github.com/en/actions](https://docs.github.com/en/actions) |
| **Fastlane** (Automate deployments) | [fastlane.tools](https://fastlane.tools) |
| **Firebase App Distribution** | [firebase.google.com/docs/app-distribution](https://firebase.google.com/docs/app-distribution) |
| **Play Store Publishing Guide** | [developer.android.com/distribute/googleplay/start](https://developer.android.com/distribute/googleplay/start) |
| **Android App Bundle (AAB)** | [developer.android.com/guide/app-bundle](https://developer.android.com/guide/app-bundle) |
| **Version Catalogs (Gradle)** | [docs.gradle.org/current/userguide/platforms.html](https://docs.gradle.org/current/userguide/platforms.html) |

---

## 14. 🔥 Industry Hot Topics 2026

These are what top companies are looking for right now:

### 1. Kotlin Multiplatform (KMP)
Build shared business logic for Android, iOS, Desktop, Web.
- [kotlinlang.org/docs/multiplatform.html](https://kotlinlang.org/docs/multiplatform.html)
- [kmp.jetbrains.com](https://kmp.jetbrains.com) — Project wizard
- 🏆 **Hot libraries:** Koin, Ktor, SQLDelight, Compose Multiplatform

### 2. Compose Multiplatform
Share UI across Android, iOS, Desktop, Web with Compose.
- [jb.gg/compose](https://www.jetbrains.com/lp/compose-multiplatform/)
- [github.com/JetBrains/compose-multiplatform](https://github.com/JetBrains/compose-multiplatform)

### 3. On-Device Generative AI
See Section 12 — Gemini Nano + LiteRT integration.

### 4. Predictive Back Gesture
The new Android back navigation paradigm.
- [developer.android.com/guide/navigation/custom-back/predictive-back-gesture](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture)

### 5. Android 15+ APIs
- Health Connect 2.0
- Large Screen / Foldable optimization
- Satellite connectivity APIs
- Adaptive icons & theming

### 6. Privacy Sandbox on Android
New privacy-preserving ad and analytics APIs.
- [developer.android.com/design-for-safety/privacy-sandbox](https://developer.android.com/design-for-safety/privacy-sandbox)

### 7. Wear OS & Google TV Development
- [developer.android.com/training/wearables](https://developer.android.com/training/wearables)
- [developer.android.com/training/tv](https://developer.android.com/training/tv)

---

## 🏆 Example GitHub Projects to Study

These are real, production-quality projects. Read the code, not just the README.

### 🟢 Beginner-Friendly Projects

| Project | What to Learn | Link |
|---|---|---|
| **NowInAndroid** (Google) | Complete MVVM + Compose + Hilt + Room + CI | [github.com/android/nowinandroid](https://github.com/android/nowinandroid) |
| **Sunflower** (Google) | Compose, Navigation, Room, Hilt basics | [github.com/android/sunflower](https://github.com/android/sunflower) |
| **Jetpack Compose Samples** (Google) | 20+ UI pattern examples | [github.com/android/compose-samples](https://github.com/android/compose-samples) |
| **Architecture Samples** (Google) | MVVM, MVI, MVC variants | [github.com/android/architecture-samples](https://github.com/android/architecture-samples) |

### 🟡 Intermediate Projects

| Project | What to Learn | Link |
|---|---|---|
| **Tivi** | Paging 3, Compose, KMP, Hilt, coroutines | [github.com/chrisbanes/tivi](https://github.com/chrisbanes/tivi) |
| **Iosched** (Google I/O App) | Production-level architecture | [github.com/google/iosched](https://github.com/google/iosched) |
| **Pokedex** by skydoves | Hilt + Compose + Retrofit + Room | [github.com/skydoves/Pokedex](https://github.com/skydoves/Pokedex) |
| **Marvel Villains** | Clean Architecture, MVI, Compose | [github.com/enginebai/MovieHunt](https://github.com/enginebai/MovieHunt) |

### 🔴 Advanced Projects

| Project | What to Learn | Link |
|---|---|---|
| **NowInAndroid** (deep dive) | Modularization, Baseline Profiles, multi-module CI | [github.com/android/nowinandroid](https://github.com/android/nowinandroid) |
| **Kotlin Multiplatform Wizard App** | KMP architecture, shared ViewModels | [github.com/JetBrains/kmp-app-template](https://github.com/JetBrains/kmp-app-template) |
| **Google AI Edge Gallery** | On-device LLM, Gemini Nano, LiteRT | [github.com/google-ai-edge/gallery](https://github.com/google-ai-edge/gallery) |
| **Compose-Rich-Editor** | Complex custom Compose UI | [github.com/MohamedRejeb/compose-rich-editor](https://github.com/MohamedRejeb/compose-rich-editor) |

### 🔥 Trending Libraries to Follow

| Library | Description | Link |
|---|---|---|
| **Coil 3** | Kotlin-first image loading | [github.com/coil-kt/coil](https://github.com/coil-kt/coil) |
| **Orbit MVI** | MVI framework for Android/KMP | [github.com/orbit-mvi/orbit-mvi](https://github.com/orbit-mvi/orbit-mvi) |
| **Decompose** | Component-based navigation for KMP | [github.com/arkivanov/Decompose](https://github.com/arkivanov/Decompose) |
| **SQLDelight** | Type-safe SQL for KMP | [github.com/cashapp/sqldelight](https://github.com/cashapp/sqldelight) |
| **Molecule** | Compose-driven state machines | [github.com/cashapp/molecule](https://github.com/cashapp/molecule) |
| **Turbine** | Flow testing | [github.com/cashapp/turbine](https://github.com/cashapp/turbine) |
| **MockK** | Kotlin mocking library | [github.com/mockk/mockk](https://github.com/mockk/mockk) |
| **Showkase** | Composable browser + screenshot testing | [github.com/airbnb/Showkase](https://github.com/airbnb/Showkase) |

---

## 📺 YouTube Channels

| Channel | Focus |
|---|---|
| [Android Developers (Google)](https://www.youtube.com/@AndroidDevelopers) | Official, cutting-edge |
| [Philipp Lackner](https://www.youtube.com/@PhilippLackner) | Kotlin, Compose, architecture — very practical |
| [Stevdza-San](https://www.youtube.com/c/StevdzaSan) | Compose UI, MongoDB, KMP |
| [Coding with Mitch](https://www.youtube.com/channel/UCoNZZLhPuuRteu02rh7bzsw) | In-depth Android projects |
| [Daniel Atitienei](https://www.youtube.com/@Daniel_Atitienei) | Compose animations & UI |
| [Simplified Coding](https://www.youtube.com/c/SimplifiedcodingNetOfficial) | Firebase, projects |

---

## 🌐 Official Resources

| Resource | Link |
|---|---|
| Android Developer Site | [developer.android.com](https://developer.android.com) |
| Kotlin Official Docs | [kotlinlang.org](https://kotlinlang.org) |
| Android Codelabs | [codelabs.developers.google.com](https://codelabs.developers.google.com) |
| Jetpack Release Notes | [developer.android.com/jetpack/androidx/versions](https://developer.android.com/jetpack/androidx/versions) |
| Android Studio Release Notes | [developer.android.com/studio/releases](https://developer.android.com/studio/releases) |
| Kotlin Weekly | [kotlinweekly.net](https://kotlinweekly.net) |
| Android Weekly | [androidweekly.net](https://androidweekly.net) |

---

## ✍️ Newsletters & Blogs

| Name | Link |
|---|---|
| **Android Weekly** | [androidweekly.net](https://androidweekly.net) |
| **Kotlin Weekly** | [kotlinweekly.net](https://kotlinweekly.net) |
| **ProAndroidDev** (Medium) | [proandroiddev.com](https://proandroiddev.com) |
| **The Pragmatic Engineer** | [blog.pragmaticengineer.com](https://blog.pragmaticengineer.com) |
| **Droidcon Blog** | [droidcon.com/articles](https://www.droidcon.com/articles) |
| **Manuel Vivo's Blog** | [medium.com/@manuelvicnt](https://medium.com/@manuelvicnt) |
| **Florina Muntenescu** | [medium.com/@florina.muntenescu](https://medium.com/@florina.muntenescu) |

---

## 🎯 Practice & Challenges

| Platform | What You Get |
|---|---|
| [Advent of Code](https://adventofcode.com) | Kotlin algorithmic challenges |
| [Exercism — Kotlin Track](https://exercism.org/tracks/kotlin) | Mentored Kotlin exercises |
| [LeetCode](https://leetcode.com) | DSA for interviews (use Kotlin!) |
| [Android Dev Challenge](https://developer.android.com/dev-challenge) | Google-run Compose challenges |
| [Droidcon Talks](https://www.droidcon.com/videos) | Conference talks from experts |
| Build a clone app | Clone WhatsApp / Twitter / YouTube — the best way to learn |

---

## 🎓 Structured Learning Plans

### 🟢 Beginner Plan (3–4 months)
```
Week 1–2   → Kotlin basics (Koans + docs)
Week 3–4   → Android Basics (Google Codelabs course)
Week 5–6   → Jetpack Compose basics
Week 7–8   → Build a simple app (Todo / Weather)
Week 9–10  → ViewModel + Room + Retrofit
Week 11–12 → Navigation Component + Hilt basics
Month 4    → Build a real portfolio project
```

### 🟡 Intermediate Plan (2–3 months)
```
Week 1–2   → MVVM architecture deep dive + Clean Architecture
Week 3–4   → Coroutines + Flow mastery
Week 5–6   → Advanced Compose (animations, custom layouts)
Week 7–8   → Testing (JUnit + MockK + Compose Test)
Week 9–10  → Performance profiling + Baseline Profiles
Week 11–12 → Build + ship an app to Play Store
```

### 🔴 Senior / Advanced Plan (ongoing)
```
Month 1  → Kotlin Multiplatform (KMP) + Compose Multiplatform
Month 2  → On-device AI (Gemini Nano, ML Kit, LiteRT)
Month 3  → CI/CD pipeline + modularization
Month 4+ → Contribute to open source, write articles, speak at meetups
```

---

## 🤝 Contributing

Found a great resource? Want to add an example project or fix something outdated?

1. Fork this repo
2. Create a branch: `git checkout -b add-awesome-resource`
3. Make your changes
4. Submit a PR with a clear description

**Guidelines:**
- Only add resources that are high quality and relevant to 2026
- Prefer official docs, well-maintained repos, and proven content creators
- Keep descriptions concise

---

## ⭐ Star This Repo

If this helped you, star it so others can find it. Share it with your Android dev friends!

---

<div align="center">

**Made with ❤️ for the Android community**

*Last updated: 2026 — contributions welcome*

</div>
# android_dev_mastery_hub_2026
