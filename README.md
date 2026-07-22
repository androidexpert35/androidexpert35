<!-- Header Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=Hey%20there%2C%20I'm%20Tony%20👋&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Android%20Engineer%20%7C%20Performance%20Obsessed%20%7C%20Kotlin%20Purist&descAlignY=55&descSize=18" width="100%"/>
</p>

<!-- Typing SVG -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=7F52FF&center=true&vCenter=true&multiline=true&repeat=true&width=700&height=100&lines=Building+high-performance+Android+apps+%F0%9F%9A%80;Clean+Architecture+%E2%80%A2+MVVM+%E2%80%A2+Jetpack+Compose;Turning+coffee+into+Kotlin+since+2017+%E2%98%95" alt="Typing SVG" />
  </a>
</p>

<!-- Social Badges -->
<p align="center">
  <a href="https://github.com/androidexpert35?tab=followers">
    <img src="https://img.shields.io/github/followers/androidexpert35?label=Followers&style=for-the-badge&logo=github&logoColor=white&color=1a1b27" alt="GitHub Followers"/>
  </a>
  <a href="https://github.com/androidexpert35?tab=repositories">
    <img src="https://img.shields.io/badge/Public%20Repos-10+-1a1b27?style=for-the-badge&logo=github&logoColor=white" alt="Repos"/>
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.tony.appbooster">
    <img src="https://img.shields.io/badge/Google%20Play-Published-brightgreen?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"/>
  </a>
  <img src="https://komarev.com/ghpvc/?username=androidexpert35&style=for-the-badge&color=7F52FF&label=Profile+Views" alt="Profile Views"/>
</p>

---

## 🧑‍💻 About Me

```kotlin
object Tony {
    val role       = "Senior Android Engineer"
    val languages   = listOf("Kotlin", "Java", "C", "JavaScript", "HTML/CSS")
    val spoken      = mapOf("Italian" to "C2 🇮🇹", "English" to "C1 🇬🇧", "Spanish" to "C1 🇪🇸")
    val architecture = listOf("Clean Architecture", "MVVM", "UDF", "SOLID")
   val techStack   = mapOf(
        "UI"         to "Jetpack Compose + Material 3 Expressive",
        "DI"         to "Hilt • Koin",
        "Async"      to "Coroutines + StateFlow / SharedFlow",
        "Multiplatform" to "Kotlin Multiplatform (KMP)",
        "Storage"    to "DataStore • Room • SQLite • Firestore",
        "Backend"    to "RESTful APIs • OpenAPI",
        "Testing"    to "JUnit • MockK • Turbine • Instrumented Tests",
        "CI/CD"      to "GitHub Actions • Gitflow",
        "Firebase"   to "Firestore • Analytics",
        "Shell"      to "Shizuku • ADB • Magisk"
    )

    val motto = "Performance first. Clean code always. Ship it. 🚀"
}
```

> I'm **Tony**, a Senior Android Engineer. I specialize in designing and delivering innovative, high-quality Android applications with a passion for excellence. I build production-grade apps using **Clean Architecture**, **MVVM + UDF**, and **Jetpack Compose**, while maintaining rigorous testing strategies.I love diving deep into the Android runtime, optimizing every frame, and crafting pixel-perfect Material 3 UIs. When I'm not shipping apps to Google Play, you'll find me creating Magisk modules that push Android devices to their absolute limits.

---

## 🚀 Featured Projects

<table>
<tr>
<td width="100" align="center">
  <img src="https://img.shields.io/badge/🎧-Audiophile-7F52FF?style=for-the-badge" alt="Audiophile"/>
</td>
<td>

### [Audiophile Music Player](https://github.com/androidexpert35/audiophile-music-player) — *Bit-perfect, offline-first playback for people who can hear the difference*

An audiophile-grade Android music player that **decodes audio itself and bypasses the Android system mixer entirely**. When a class-compliant USB DAC is connected, it drives it over raw `libusb` UAC2 isochronous transfers — skipping AudioFlinger completely — and reports, in real time, exactly what path your music took to reach your ears.

<p>
  <img src="https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=jetpackcompose&logoColor=white" alt="Compose"/>
  <img src="https://img.shields.io/badge/FFmpeg-JNI/NDK-007808?logo=ffmpeg&logoColor=white" alt="FFmpeg JNI"/>
  <img src="https://img.shields.io/badge/Architecture-Clean_+_MVVM_+_UDF-orange" alt="Architecture"/>
  <img src="https://img.shields.io/badge/Google_Play-Published-brightgreen?logo=googleplay&logoColor=white" alt="Play Store"/>
</p>

**Key Highlights:**
- 🎯 Dual playback engine — battery-friendly ExoPlayer + a custom FFmpeg (JNI) decoder for bit-perfect / hi-res / DSD, hot-swappable mid-track
- 🔌 Total Android bypass over USB — claims the DAC via `libusb` and drives raw UAC2 isochronous transfers, plus DSD / DoP passthrough
- 🩹 Lossy Audio Restoration & Hi-Res Dynamic Remaster — real FFmpeg `libavfilter` DSP that rebuilds detail lost to compression and over-loud masters
- 📊 Honest, live telemetry — a genuine `isBitPerfect` flag that's only `true` when the OS confirmed it, never assumed

<a href="https://play.google.com/store/apps/details?id=com.androidexpert35.audiophilemusicplayer">
  <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" width="180"/>
</a>

</td>
</tr>
<tr>
<td width="100" align="center">
  <img src="https://img.shields.io/badge/🧩-CoreUI-4285F4?style=for-the-badge" alt="CoreUI"/>
</td>
<td>

### [CoreUI](https://github.com/androidexpert35/CoreUI) — *A Jetpack Compose foundation for state-driven, event-based apps*

A reusable presentation-layer library that provides the foundational building blocks for **Clean Architecture + MVVM + UDF** apps: a typed `UIState<T>`, a coroutine-safe `BaseViewModel`, command-based navigation that decouples ViewModels from `NavController`, and ready-to-use screen scaffolds. Published to **GitHub Packages**.

<p>
  <img src="https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=jetpackcompose&logoColor=white" alt="Compose"/>
  <img src="https://img.shields.io/badge/Architecture-Clean_+_MVVM_+_UDF-orange" alt="Architecture"/>
  <img src="https://img.shields.io/badge/Distribution-GitHub_Packages-181717?logo=github&logoColor=white" alt="GitHub Packages"/>
</p>

**Key Highlights:**
- 🧱 Typed `UIState<T>` with explicit IDLE / LOADING / SUCCESS / ERROR phases — no scattered boolean flags
- 🧠 Abstract `BaseViewModel` with built-in coroutine safety, loading/error lifecycle & effect emission
- 🧭 Command-based `NavigationManager` — compile-time-safe typed routes, ViewModels never touch `NavController`
- 🩹 Structured error model — seven `ResourceError` categories auto-mapped to user-facing `UIError`, DI optional (Hilt / Koin)

<a href="https://github.com/androidexpert35/CoreUI">
  <img src="https://img.shields.io/badge/📦_View_on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="View on GitHub"/>
</a>

</td>
</tr>
<tr>
<td width="100" align="center">
  <img src="https://img.shields.io/badge/🤖-NotifAI-FF6F00?style=for-the-badge" alt="NotifAI"/>
</td>
<td>

### [NotifAI](https://github.com/androidexpert35/ai-notification-resume) — *Your notifications, summarized by AI — never leaving your device*

An intelligent Android app that captures incoming notifications and generates concise, human-friendly summaries **powered entirely by on-device AI**. No cloud, no servers, no data ever leaves your phone. A multi-engine architecture auto-selects the best model for your hardware — zero configuration required.

<p>
  <img src="https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=jetpackcompose&logoColor=white" alt="Compose"/>
  <img src="https://img.shields.io/badge/AI-100%25_On--Device-FF6F00?logo=google&logoColor=white" alt="On-Device AI"/>
  <img src="https://img.shields.io/badge/Google_Play-Published-brightgreen?logo=googleplay&logoColor=white" alt="Play Store"/>
</p>

**Key Highlights:**
- 🧠 Multi-engine on-device inference — Gemma 4 (E2B / E4B) and Gemini Nano, auto-picked from your device's RAM & capabilities
- 🛡️ Privacy by design — all AI runs locally, works in airplane mode, no PII ever written to logs
- 🎯 Automatic best-model suggestion — profiles your hardware during onboarding, no technical choices required
- 🗑️ Full data control — per-app exclusion, retention limits, and one-tap wipe of all stored history

<a href="https://play.google.com/store/apps/details?id=com.androidexpert35.notifai">
  <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" width="180"/>
</a>

</td>
</tr>
<tr>
<td width="100" align="center">
  <img src="https://img.shields.io/badge/🚀-OptiDroid-7F52FF?style=for-the-badge" alt="OptiDroid"/>
</td>
<td>

### [OptiDroid](https://github.com/androidexpert35/AppBooster) — *Supercharge your Android device performance*

A modern Android app that optimizes the ART (Android Runtime) compilation of every installed app on your device. It leverages `dex2oat` — Android's ahead-of-time compiler — to re-compile apps with aggressive optimization profiles, resulting in **faster app launches**, **smoother scrolling**, and **better overall performance**.

<p>
  <img src="https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=jetpackcompose&logoColor=white" alt="Compose"/>
  <img src="https://img.shields.io/badge/Architecture-MVVM_+_Clean-orange" alt="Architecture"/>
  <img src="https://img.shields.io/badge/Google_Play-Published-brightgreen?logo=googleplay&logoColor=white" alt="Play Store"/>
</p>

**Key Highlights:**
- ⚡ One-tap batch optimization with real-time progress streaming
- 🔐 Privileged shell access via Shizuku — no root required
- 🎨 Material Design 3 Expressive with dynamic color & 60fps animations
- 🏗️ Clean Architecture with strict layer separation & full KDoc

<a href="https://play.google.com/store/apps/details?id=com.tony.appbooster">
  <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" width="180"/>
</a>

</td>
</tr>
</table>

---

## 🛠️ Tech Stack & Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=kotlin,java,androidstudio,gradle,git,github,githubactions,firebase,figma,idea,wordpress,linux&theme=dark" alt="Tech Stack"/>
</p>

| Category | Technologies |
|:--------:|:------------|
| **Languages** | ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **UI** | ![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white) ![Material 3](https://img.shields.io/badge/Material_3-757575?style=flat-square&logo=materialdesign&logoColor=white) ![XML Layouts](https://img.shields.io/badge/XML_Layouts-0D47A1?style=flat-square) |
| **Architecture** | ![MVVM](https://img.shields.io/badge/MVVM-FF6F00?style=flat-square) ![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-00897B?style=flat-square) ![UDF](https://img.shields.io/badge/UDF-5C6BC0?style=flat-square) ![SOLID](https://img.shields.io/badge/SOLID-E91E63?style=flat-square) |
| **DI** | ![Hilt](https://img.shields.io/badge/Hilt-34A853?style=flat-square&logo=google&logoColor=white) ![Koin](https://img.shields.io/badge/Koin-FFC107?style=flat-square) |
| **Multiplatform** | ![KMP](https://img.shields.io/badge/Kotlin_Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white) |
| **Async** | ![Coroutines](https://img.shields.io/badge/Coroutines-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![StateFlow](https://img.shields.io/badge/StateFlow_/_SharedFlow-7F52FF?style=flat-square) |
| **Storage** | ![Room](https://img.shields.io/badge/Room-4285F4?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![DataStore](https://img.shields.io/badge/DataStore-34A853?style=flat-square) ![Firestore](https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **Backend** | ![REST](https://img.shields.io/badge/RESTful_APIs-009688?style=flat-square) ![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) |
| **Testing** | ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white) ![MockK](https://img.shields.io/badge/MockK-FF6D00?style=flat-square) ![Turbine](https://img.shields.io/badge/Turbine-1565C0?style=flat-square) ![Instrumented](https://img.shields.io/badge/Instrumented_Tests-3DDC84?style=flat-square&logo=android&logoColor=white) |
| **CI/CD** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Gitflow](https://img.shields.io/badge/Gitflow-F05032?style=flat-square&logo=git&logoColor=white) |
| **Firebase** | ![Firestore](https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black) ![Analytics](https://img.shields.io/badge/Analytics-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **System** | ![Shizuku](https://img.shields.io/badge/Shizuku-00BCD4?style=flat-square) ![ADB](https://img.shields.io/badge/ADB-3DDC84?style=flat-square&logo=android&logoColor=white) ![Magisk](https://img.shields.io/badge/Magisk-00AF9C?style=flat-square) |
| **OS** | ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white) |

## 📂 All Projects

| Project | Description | Tech |
|:--------|:------------|:-----|
| 🎧 **[Audiophile Music Player](https://github.com/androidexpert35/audiophile-music-player)** | Bit-perfect, offline-first player — USB DAC direct path, FFmpeg decoder, DSD/DoP | Kotlin, Compose, FFmpeg/NDK, Clean Arch |
| 🧩 **[CoreUI](https://github.com/androidexpert35/CoreUI)** | Jetpack Compose presentation library — typed UIState, BaseViewModel, command-based navigation & screen scaffolds | Kotlin, Compose, Clean Arch |
| 🤖 **[NotifAI](https://github.com/androidexpert35/ai-notification-resume)** | On-device AI notification summaries — 100% private, multi-engine (Gemma / Gemini Nano) | Kotlin, Compose, On-Device AI |
| 🚀 **[OptiDroid (AppBooster)](https://github.com/androidexpert35/AppBooster)** | ART runtime optimizer — batch compile all apps via dex2oat | Kotlin, Compose, Shizuku, Clean Arch |
| 📄 **[DocuFlow](https://github.com/androidexpert35/docuflow)** | Sleek client-side Markdown-to-PDF converter with live preview, real-time editor syntax highlighting & clickable TOC | HTML, CSS, JavaScript, Prism.js |
| 🔊 **[XTREMEMusic Magisk](https://github.com/androidexpert35/XTREMEMusic-magisk-official)** | Multi-engine audio enhancement Magisk module | Magisk, Shell |
| 🎵 **[SoundEnhancement Unlocker](https://github.com/androidexpert35/SoundEnhancement-Unlocker)** | Unlock ClearPhase™, xLOUD™ & ClearStereo™ on Xperia | Magisk, Shell |
| 🎧 **[Magisk aptX HD Enabler](https://github.com/androidexpert35/Magisk-aptX-HD-Enabler)** | Enable Hi-Res Bluetooth aptX™ HD systemlessly | Magisk, Shell |
| 🎶 **[Hi-Performance DAC Enabler](https://github.com/androidexpert35/Hi-Performance-DAC-Enabler)** | Enable high-performance DAC output on Android | Magisk, Shell |
| ⚙️ **[Magisk init.d](https://github.com/androidexpert35/Magisk-init.d)** | First Magisk module to enable init.d on any device | Magisk, Shell |

---

## 🏗️ Architecture Philosophy

I believe in building apps that are **fast**, **maintainable**, and **testable**. Every project follows these principles:

```
┌──────────────────────────────────────────────────────────────┐
│                    🎨 Presentation Layer                      │
│         Jetpack Compose  •  ViewModels  •  UiState           │
├──────────────────────────────────────────────────────────────┤
│                    🧠 Domain Layer (Pure Kotlin)              │
│         Use Cases  •  Repository Interfaces  •  Entities     │
├──────────────────────────────────────────────────────────────┤
│                    💾 Data Layer                              │
│         Repository Impls  •  DataSources  •  API Clients     │
└──────────────────────────────────────────────────────────────┘

        State flows ⬇️ down  |  Events flow ⬆️ up
```

> **SOLID foundations** — every class has one reason to change. **UDF everywhere** — predictable state, zero surprises. **Test it or it doesn't exist** — Unit + Instrumented coverage on every critical path - **Performance first** — 60fps or bust. **Clean code always** — strict layer separation with zero shortcuts. **Ship it** — CI/CD with automated releases on every merge.

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=androidexpert35&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=7F52FF&icon_color=7F52FF&text_color=c9d1d9&ring_color=7F52FF" alt="GitHub Stats" height="180"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=androidexpert35&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=7F52FF&text_color=c9d1d9" alt="Top Languages" height="180"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=androidexpert35&theme=tokyonight&hide_border=true&background=0d1117&ring=7F52FF&fire=7F52FF&currStreakLabel=7F52FF&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=555555" alt="GitHub Streak" width="700"/>
</p>

---

## 🏆 GitHub Trophies

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=androidexpert35&theme=discord&no-frame=true&no-bg=true&column=7&margin-w=10" alt="Trophies"/>
</p>

---

## 📈 Contribution Graph

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=androidexpert35&theme=tokyo-night&hide_border=true&bg_color=0d1117&color=7F52FF&line=7F52FF&point=ffffff&area=true&area_color=7F52FF" alt="Activity Graph" width="100%"/>
</p>

---

## 💬 Let's Connect

<p align="center">
  <a href="https://github.com/androidexpert35">
    <img src="https://img.shields.io/badge/GitHub-androidexpert35-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/antonio-cirielli">
    <img src="https://img.shields.io/badge/LinkedIn-Antonio%20Cirielli-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:business@antoniocirielli.it">
    <img src="https://img.shields.io/badge/Email-business@antoniocirielli.it-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.tony.appbooster">
    <img src="https://img.shields.io/badge/Google%20Play-Developer-brightgreen?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"/>
  </a>
  <a href="https://play.google.com/store/apps/dev?id=7477304117395410284">
    <img src="https://img.shields.io/badge/Google%20Play-Developer-brightgreen?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"/>
  </a>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" width="100%"/>
</p>

<p align="center">
  <strong>Made with ❤️ and Kotlin</strong>
  <br/>
  <sub>⭐ Star my repos if you find them useful!</sub>
</p>
