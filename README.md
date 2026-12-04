# Agri Corn – A Simple Corn Farming Guidance Application

<p align="center">
  <img src="assets/images/logo.png" alt="Agri Corn Logo" width="150"/>
</p>

<h3 align="center">Smart Digital Guidance for Better Corn Farming</h3>

<p align="center">
  A Flutter-based mobile application designed to help farmers access practical corn cultivation guidance, educational resources, and farming tools in their preferred language.
</p>

---

## About the Project

**Agri Corn** is a mobile application developed to make corn farming knowledge more accessible to farmers, particularly in Bangladesh.

The application supports both **Bengali and English**, making agricultural knowledge more accessible to local farmers and general users.

---

## Features

### 1. Multilingual Support

- Supports Bengali (বাংলা) and English.
- Language selection during the initial application setup.
- Dynamic language switching using GetX localization.
- Language preference is maintained for subsequent sessions.

### 2. Role-Based Personalization

Users can select their preferred role:

- **Farmer:** Provides access to farmer-oriented guidance and farming tools.
- **General User:** Provides educational information and corn-related facts.

The selected role helps personalize the dashboard and available learning options.

### 3. Interactive Home Dashboard

- User-friendly dashboard with a corn farming theme.
- Organized learning cards for different stages of corn cultivation.
- Easy navigation between farming modules.
- Responsive layout for different screen sizes.
- Sidebar navigation for additional utilities.

### 4. Comprehensive Corn Cultivation Guidance

The application provides educational content covering different stages of corn cultivation:

| Module | Description |
|---|---|
| Soil Preparation | Land preparation and suitable soil conditions. |
| Seed Selection | Information about different corn seed varieties. |
| Growing Plants | Guidance on early plant growth. |
| Growth Conditions | Suitable environmental and growing conditions. |
| Watering | Irrigation and water management guidance. |
| Flowering | Information about the flowering stage. |
| Plant Care | Crop maintenance and management practices. |
| Pest Management | Educational information about pests and diseases. |
| Corn Collection | Guidance on harvesting corn. |
| Ripe Corn | Information about corn maturity. |
| Marketing | Post-harvest marketing guidance. |

### 5. Interactive Farming Tools

The application includes practical tools to support farmers:

- **Seed Rate Calculator:** Estimates seed requirements and plant population based on field size, row spacing, plant spacing, and expected emergence rate.
- **Soil Selector:** Helps users explore suitable soil types.
- **Pest and Disease Advisor:** Provides educational guidance about common corn cultivation problems and their management.

### 6. Advanced Planning and Support

- **Seasonal Alerts:** Educational information about weather, pests, market intelligence, and seasonal farming considerations.
- **Field Planner:** Supports farming task organization, field planning, and budget tracking.
- **Profile Overview:** Provides a structured overview of farming-related information and production goals.
- **Help and Support:** Provides access to supporting agricultural resources.

### 7. Text-to-Speech (TTS) Narration

- Audio narration of dashboard introductions and educational content.
- Language-specific speech configuration.
- Bengali speech rate customization.
- Play, pause, and stop narration controls.
- Feedback when speech synthesis is unavailable.

### 8. Light and Dark Themes

### 9.  Responsive User Interface

---


## Application Screenshots

The following screenshots demonstrate the main interfaces, features, and navigation of the Agri Corn application.

### 1. Language Selection

Users can select their preferred application language (Bengali or English).

<p align="center">
  <img src="screenshots/Language.jpg" alt="Language Selection Screen" width="280"/>
</p>

### 2. User Type Selection

Users can choose their role as a Farmer or General User to access a personalized application experience.

<p align="center">
  <img src="screenshots/User type.jpg" alt="User Type Selection Screen" width="280"/>
</p>

### 3. Home Dashboard

The home dashboard provides access to different corn cultivation topics, educational resources, and farming features.

<p align="center">
  <img src="screenshots/home page.jpg" alt="Agri Corn Home Dashboard" width="280"/>
</p>

### 4. Navigation Sidebar

The sidebar allows users to navigate through different application sections and access additional features.

<p align="center">
  <img src="screenshots/side bar.jpg" alt="Navigation Sidebar" width="280"/>
</p>

### 5. Soil Preparation

Provides educational guidance about soil preparation before planting corn.

<p align="center">
  <img src="screenshots/soil prep.jpg" alt="Soil Preparation Guide" width="280"/>
</p>

### 6. Soil Preparation Video Tutorial

Users can access video-based educational resources to better understand soil preparation techniques.

<p align="center">
  <img src="screenshots/soil prep video tutorial.jpg" alt="Soil Preparation Video Tutorial" width="280"/>
</p>

### 7. Soil Type

Provides information about different soil types suitable for corn cultivation.

<p align="center">
  <img src="screenshots/soil type.jpg" alt="Soil Type Information" width="280"/>
</p>

### 8. Pest Management

Provides educational information about pest management practices in corn cultivation.

<p align="center">
  <img src="screenshots/pest management.jpg" alt="Pest Management Guide" width="280"/>
</p>

### 9. Disease Management

Provides guidance about identifying and managing common diseases affecting corn plants.

<p align="center">
  <img src="screenshots/disease management .jpg" alt="Disease Management Guide" width="280"/>
</p>

### 10. Dark Mode

The application supports a dark theme for a comfortable viewing experience in low-light environments.

<p align="center">
  <img src="screenshots/Dark mode.jpg" alt="Agri Corn Dark Mode Interface" width="280"/>
</p>

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Primary programming language |
| GetX | State management, navigation, and localization |
| SharedPreferences | Persistent user preferences |
| Material Design 3 | Modern application interface |
| JSON | Language translation resources |
| Lottie | Animated interface elements |
| Text-to-Speech | Audio narration of educational content |
| YouTube Embedding | Educational video resources |

### Development Tools

- Android Studio
- Visual Studio Code
- Flutter SDK
- Dart SDK
- Git and GitHub

---

## Project Structure

```text
corn_farming/
│
├── android/                  # Android platform configuration
├── ios/                      # iOS platform configuration
├── linux/                    # Linux platform configuration
├── macos/                    # macOS platform configuration
├── web/                      # Web platform configuration
├── windows/                  # Windows platform configuration
│
├── assets/
│   ├── images/               # Application images and illustrations
│   ├── language/             # Bengali and English translation files
│   │   ├── bn.json
│   │   └── en.json
│   └── lottie/               # Lottie animation files
│
├── lib/
│   ├── controller/           # Application controllers
│   │   ├── localization_controller.dart
│   │   └── theme_controller.dart
│   │
│   ├── models/               # Application data models
│   │
│   ├── screens/              # Application screens
│   │   ├── alerts_screen.dart
│   │   ├── collecting_corns.dart
│   │   ├── corn_facts.dart
│   │   ├── flowering_plants.dart
│   │   ├── growing_plants.dart
│   │   ├── growth_conditions.dart
│   │   ├── language_screen.dart
│   │   ├── marketing_corns.dart
│   │   ├── nursing_plants.dart
│   │   ├── pest_management.dart
│   │   ├── planner_screen.dart
│   │   ├── profile_overview.dart
│   │   ├── ripe_corns.dart
│   │   ├── role_screen.dart
│   │   ├── soil_type.dart
│   │   ├── tool_guide.dart
│   │   └── watering_info.dart
│   │
│   ├── utils/                # Shared utilities and helpers
│   │   ├── app_constants.dart
│   │   ├── app_route.dart
│   │   ├── corn_header.dart
│   │   ├── dep.dart
│   │   ├── detail_page.dart
│   │   ├── help.dart
│   │   ├── messages.dart
│   │   ├── seed_type.dart
│   │   ├── sidebar.dart
│   │   └── tts_utils.dart
│   │
│   ├── widgets/              # Reusable application widgets
│   │   ├── pest_disease_advisor_card.dart
│   │   ├── seed_calculator_card.dart
│   │   └── soil_selector_card.dart
│   │
│   ├── home_page.dart
│   └── main.dart
│
├── screenshots/              # GitHub README screenshots
│   ├── language-selection.png
│   ├── role-selection.png
│   ├── home-dashboard.png
│   ├── navigation-sidebar.png
│   ├── farming-guidance.png
│   └── detail-page.png
│
├── test/
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

---

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Flutter SDK (Dart SDK constraint: `>=3.4.1 <4.0.0`)
- Android Studio or Visual Studio Code
- Android Emulator or a physical Android device
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/elmahtoasean/corn_farming.git
```

### Step 2: Navigate to the Project Directory

```bash
cd corn_farming
```

### Step 3: Install Dependencies

```bash
flutter pub get
```

### Step 4: Check Flutter Environment

```bash
flutter doctor
```

### Step 5: Run the Application

Connect your Android device or start an emulator, then execute:

```bash
flutter run
```

The application will launch with the language selection screen.

**Note:** An active internet connection may be required to access embedded YouTube educational videos.

---

## User Manual

### Step 1: Select Your Language

- Launch the application.
- Choose either Bengali or English.
- Tap the Next button to continue.

### Step 2: Choose Your Role

- Select Farmer or General User.
- Preview the selected role.
- Continue to the home dashboard.

### Step 3: Explore the Dashboard

- Browse the available learning cards.
- Select a corn cultivation topic.
- Open the corresponding detail page to explore educational content.

### Step 4: Access Farming Guidance

Explore different cultivation stages, including:

1. Soil preparation.
2. Seed selection.
3. Plant growth.
4. Growth conditions.
5. Irrigation.
6. Flowering.
7. Crop maintenance.
8. Pest and disease management.
9. Harvesting.
10. Marketing.

### Step 5: Use Farming Tools

Farmer users can access the available tools, including:

- Seed Rate Calculator.
- Soil Selector.
- Pest and Disease Advisor.

Use the provided inputs and options to explore the available farming guidance and calculations.

### Step 6: Access Additional Utilities

Open the navigation sidebar to explore:

- Seasonal Alerts.
- Field Planner.
- Profile Overview.
- Help and Support.

### Step 7: Use Audio Narration

- Open a supported dashboard or educational page.
- Tap the narration control.
- Listen to the available educational content.
- Pause or stop narration whenever necessary.

### Step 8: Change Application Theme

Use the theme control to switch between light and dark modes.

---

## Future Improvements

Potential future enhancements include:

- Integration of AI-powered farming recommendations.
- Real-time corn market price tracking.
- Weather-based irrigation recommendations.
- More advanced pest and disease identification.
- Expansion to additional crops beyond corn.
- Farmer community and knowledge-sharing features.
- Additional regional languages.
- Improved offline multimedia accessibility.

---

## Contributors

This project was developed as part of the **Mobile Apps Development Lab (CSE-618)** at the Department of Computer Science and Engineering, University of Chittagong.

| Contributor | Roll ID |
|---|---|
| Toasean Elmah | 20701051 |
| Fatema Mallik Tanzim | 21701048 |

**Project Supervisor:**

Dr. Mohammad Osiur Rahman  
Professor  
Department of Computer Science & Engineering  
University of Chittagong

---

## Academic Information

- **Project Name:** Agri Corn – A Simple Corn Farming Guidance Application for Farmers
- **Course:** Mobile Apps Development Lab
- **Course Code:** CSE-618
- **Group Number:** 04
- **Submission Date:** September 24, 2025
- **Institution:** University of Chittagong

---

## License

This project was developed for academic purposes as part of the Mobile Apps Development Lab.

---

<p align="center">
  <b> Agri Corn: A Simple corn Farming Guidance Application for Farmers </b>
  <br/>
  Making agricultural knowledge more accessible, one farmer at a time.
</p>