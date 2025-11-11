## SkyCast Weather (Demo20Application)

![Java](https://img.shields.io/badge/Language-Java-blue) ![API](https://img.shields.io/badge/API-Open--Meteo-brightgreen) ![License: MIT](https://img.shields.io/badge/License-MIT-green)

A small, single-activity Android app demonstrating a clean, performant weather UI using the Open-Meteo APIs. It provides current conditions and a 7-day forecast with a focus on clarity, responsiveness, and maintainable Java code.

## Table of contents

- Features
- Quick start
- Project layout
- Tech stack
- API references
- Contributing & License

## Features

- Debounced location search with suggestions (reduces unnecessary API calls)
- Current weather (temperature + human-readable condition)
- 7-day forecast (daily high/low and conditions)
- Dark-themed Material UI
- Simple, single-activity architecture for easy reasoning and maintenance

## Quick start

Prerequisites

- Android Studio (Hedgehog or newer recommended)
- JDK 17

Steps

1. Clone the repo:

   git clone <your-repository-url>

2. Open the project in Android Studio.

3. Let Gradle sync and download dependencies.

4. Run the app on an emulator or device via the Run button.

Notes

- The app uses the Open-Meteo public APIs (no API key required).

## Project layout (important files)

app/src/main/

- java/com/example/demo20application/
  - MainActivity.java â€” core activity handling UI, network calls and parsing

- res/
  - layout/activity_main.xml â€” main screen layout
  - drawable/ â€” app icons & vector assets
  - values/strings.xml, themes.xml â€” strings and styles

## Tech stack

- Language: Java
- Android SDK (AppCompat)
- Networking: Volley
- JSON parsing: Gson
- UI: Material components (ConstraintLayout, CardView, TextInputLayout)

## APIs

- Open-Meteo Forecast & Geocoding â€” https://open-meteo.com/en/docs

## Contributing

- Feel free to open issues or PRs. Small improvements that help clarity (README, comments, small refactors) are welcome.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

---

If you'd like, I can also add a screenshot section, badges for CI, and a short Usage GIF â€” tell me which you'd prefer and I'll add them.


## Project Philosophy

> **Clarity, Efficiency, and User Experience** are the three pillars of this project. Every architectural decision, from the choice of libraries to the implementation of UI components, was made to serve these principles.

1.  **Clean & Maintainable Code**: Emphasizes readability, modern Java features (lambdas), and a logical code structure to ensure the application is easy to understand and maintain.
2.  **Performance & Efficiency**: Built to be fast and responsive. Asynchronous network calls, debounced user input, and careful memory management are prioritized.
3.  **User-Centric Design**: The UI is designed to be simple and intuitive. Information is presented clearly, and interactions are smooth and predictable.


## Key Features

-   **Debounced Location Search**: An `AutoCompleteTextView` provides location suggestions as the user types. A 500ms debounce mechanism, implemented with a `Handler`, minimizes API calls and provides a fluid user experience.
-   **Real-time Weather Report**: Fetches and displays the current temperature and a human-readable weather description for the selected location.
-   **7-Day Forecast**: Presents a detailed daily forecast, including max/min temperatures and weather conditions.
-   **Robust Error Handling**: Provides clear feedback for network errors or invalid user input via Android `Toast` messages, ensuring the user is always informed.
-   **Dark-Theme UI**: A modern, aesthetically pleasing dark theme is implemented using Material Design components, providing a comfortable viewing experience in all lighting conditions.


## Architecture & Technical Deep Dive

The application utilizes a **single-activity architecture**, a deliberate choice for an application of this scope to maintain simplicity and reduce complexity. `MainActivity.java` acts as the central controller.

-   **Networking**: **Volley** is used for its simplicity and efficiency in handling asynchronous network requests. All API calls are non-blocking, ensuring the UI remains responsive.

-   **Data Serialization**: **Gson** is employed for seamless, type-safe parsing of JSON API responses into Java objects. 
    > **Memory Safety**: The data model classes (`WeatherResponse`, `LocationResult`, etc.) are defined as `static` inner classes. This is a critical design choice to prevent memory leaks, as it ensures they do not hold an implicit reference to the `MainActivity` context.

-   **UI & Event Handling**: The UI is constructed with a `ConstraintLayout` for flexibility and `CardView` components for a clean, organized presentation. User interactions are handled with concise Java lambdas for `onClick` and `onItemClick` listeners, promoting modern, readable code.


## Technology Stack

| Category                | Technology / Library                                      |
| ----------------------- | --------------------------------------------------------- |
| **Core Language**       | Java                                                      |
| **Development Framework** | Android SDK (`AppCompat`)                                 |
| **Networking**          | Volley                                                    |
| **JSON Parsing**        | Gson                                                      |
| **UI Components**       | Material Design Components (CardView, TextInputLayout)    |
| **APIs**                | Open-Meteo (Weather Forecast & Geocoding)               |


## Code & Resource Structure

```
.
â”œâ”€â”€ app
â”‚   â”œâ”€â”€ src
â”‚   â”‚   â”œâ”€â”€ main
â”‚   â”‚   â”‚   â”œâ”€â”€ java/com/example/demo20application/
â”‚   â”‚   â”‚   â”‚   â””â”€â”€ MainActivity.java       # Core Activity: Manages UI, state, network calls, and data parsing.
â”‚   â”‚   â”‚   â”œâ”€â”€ res
â”‚   â”‚   â”‚   â”‚   â”œâ”€â”€ drawable/               # Contains all graphical assets.
â”‚   â”‚   â”‚   â”‚   â”‚   â”œâ”€â”€ ic_app_logo.xml     # Vector drawable for the application logo.
â”‚   â”‚   â”‚   â”‚   â”‚   â””â”€â”€ divider.xml       # A simple shape drawable for creating clean separators.
â”‚   â”‚   â”‚   â”‚   â”œâ”€â”€ layout/
â”‚   â”‚   â”‚   â”‚   â”‚   â””â”€â”€ activity_main.xml   # Defines the layout and UI hierarchy for the main screen.
â”‚   â”‚   â”‚   â”‚   â””â”€â”€ values/
â”‚   â”‚   â”‚   â”‚       â”œâ”€â”€ strings.xml         # Centralized string resources for easy localization.
â”‚   â”‚   â”‚   â”‚       â””â”€â”€ themes.xml          # Application styles and the primary dark theme definition.
â”‚   â”‚   â”‚   â””â”€â”€ AndroidManifest.xml         # Declares app components and necessary permissions (e.g., INTERNET).
â”‚   â””â”€â”€ build.gradle.kts                    # App-level build script: Manages all project dependencies.
â””â”€â”€ README.md                               # This documentation file.
```


## Getting Started

### Prerequisites

-   Android Studio (Hedgehog or newer recommended)
-   Java Development Kit (JDK) 17

### Installation & Setup

1.  **Clone the Repository**:
    ## SkyCast Weather (Demo20Application)

    ![Java](https://img.shields.io/badge/Language-Java-blue) ![API](https://img.shields.io/badge/API-Open--Meteo-brightgreen) ![License: MIT](https://img.shields.io/badge/License-MIT-green)

    A small, single-activity Android app demonstrating a clean, performant weather UI using the Open-Meteo APIs. It provides current conditions and a 7-day forecast with a focus on clarity, responsiveness, and maintainable Java code.

    ## Table of contents

    - Features
    - Quick start
    - Project layout
    - Tech stack
    - API references
    - Contributing & License

    ## Features

    - Debounced location search with suggestions (reduces unnecessary API calls)
    - Current weather (temperature + human-readable condition)
    - 7-day forecast (daily high/low and conditions)
    - Dark-themed Material UI
    - Simple, single-activity architecture for easy reasoning and maintenance

    ## Quick start

    Prerequisites

    - Android Studio (Hedgehog or newer recommended)
    - JDK 17

    Steps

    1. Clone the repo:

       git clone <your-repository-url>

    2. Open the project in Android Studio.

    3. Let Gradle sync and download dependencies.

    4. Run the app on an emulator or device via the Run button.

    Notes

    - The app uses the Open-Meteo public APIs (no API key required).

    ## Project layout (important files)

    app/src/main/

    - java/com/example/demo20application/
      - MainActivity.java â€” core activity handling UI, network calls and parsing

    - res/
      - layout/activity_main.xml â€” main screen layout
      - drawable/ â€” app icons & vector assets
      - values/strings.xml, themes.xml â€” strings and styles

    ## Tech stack

    - Language: Java
    - Android SDK (AppCompat)
    - Networking: Volley
    - JSON parsing: Gson
    - UI: Material components (ConstraintLayout, CardView, TextInputLayout)

    ## APIs

    - Open-Meteo Forecast & Geocoding â€” https://open-meteo.com/en/docs

    ## Contributing

    - Feel free to open issues or PRs. Small improvements that help clarity (README, comments, small refactors) are welcome.

    ## License

    This project is licensed under the MIT License. See the LICENSE file for details.

    ---

    If you'd like, I can also add a screenshot section, badges for CI, and a short Usage GIF â€” tell me which you'd prefer and I'll add them.
