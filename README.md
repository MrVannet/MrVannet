<div align="center">

# FLUTTER DEVELOPER

🚀 **Senior Flutter Mobile Developer | Phnom Penh, Cambodia 🇰🇭**

📬 EMAIL **[VANNET.DEV@GMAIL.COM](mailto:vannet.dev@gmail.com)**

![Visitor Count](https://img.shields.io/badge/SYSTEM_ACCESSES-302-00E676?style=flat-square&labelColor=2C2C2C)

</div>

---

## 🛠️ Tech Stack & Ecosystem

<table width="100%">
<tr>
<td width="50%" valign="top">

### 📱 Mobile & Architecture
![Flutter](https://img.shields.io/badge/FLUTTER-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/DART-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![BLoC](https://img.shields.io/badge/BLOC-00B4D8?style=for-the-badge&logo=bloc&logoColor=white)
![Feature-First MVVM](https://img.shields.io/badge/MVVM-14213D?style=for-the-badge)
![Swift / Native](https://img.shields.io/badge/SWIFT_NATIVE-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Kotlin / Native](https://img.shields.io/badge/KOTLIN_NATIVE-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

</td>
<td width="50%" valign="top">

### ⚙️ CI/CD & Infrastructure
![Firebase](https://img.shields.io/badge/FIREBASE-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![App Store](https://img.shields.io/badge/APP_STORE-0D96F6?style=for-the-badge&logo=app-store&logoColor=white)
![Google Play](https://img.shields.io/badge/GOOGLE_PLAY-414141?style=for-the-badge&logo=google-play&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GITLAB_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GH_ACTIONS-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

</td>
</tr>
</table>

---

## ⚙️ Core Architecture Pipeline

> Based on [`MrVannet/flutter_project_structure`](https://github.com/MrVannet/flutter_project_structure) — Feature-First MVVM with BLoC & Dio

```mermaid
flowchart TD
    classDef client fill:#00E676,stroke:#00C853,stroke-width:2px,color:#000,font-weight:bold
    classDef api fill:#424242,stroke:#616161,stroke-width:1px,color:#fff
    classDef core fill:#FF3D00,stroke:#D50000,stroke-width:2px,color:#fff,font-weight:bold

    subgraph Feature ["lib/features/feature_name/"]
        A["view/ (UI Screens & Widgets)"]:::client
        B["viewmodel/ (BLoC & Equatable)"]:::api
        C["repository/ (Data Abstraction)"]:::api
        D["model/ (DTOs & Entities)"]:::api
        A -->|"Events / States"| B
        B -->|"Calls"| C
        C -->|"Maps"| D
    end

    subgraph Core ["lib/core/network/"]
        E["app_services.dart (Dio Client)"]:::core
        F["api_endpoints.dart (Routes)"]:::api
        G["network_error_model.dart"]:::api
        E --- F
        E --- G
    end

    C -->|"HTTP Requests"| E
    E -->|"SIT / UAT / PreProd / Prod"| H["REST APIs & Firebase"]:::core

    style Feature fill:#121212,stroke:#444,stroke-width:1.5px,color:#fff
    style Core fill:#1A1A1A,stroke:#555,stroke-width:1.5px,color:#fff
