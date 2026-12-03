# SmartPointer — GPA & CGPA Target Forecaster

**SmartPointer** is a native Android utility application developed in Kotlin using Material Design 3 principles for **ICT602 (Mobile Technology and Development)**. Designed specifically for university students, the app calculates the minimum Grade Point Average (GPA) required in the current semester to achieve a desired Cumulative Grade Point Average (CGPA) milestone.

> **Academic Disclaimer:** All GPA and CGPA calculations assume a standard **4.00 grading scale** with equal credit weighting across courses. This utility does not account for credit exemptions, transfer credits, or repeated courses, and should be used strictly as an academic planning guide.

---

## Table of Contents
1. [Problem Statement & Target User](#problem-statement--target-user)
2. [Key Features & Technical Architecture](#key-features--technical-architecture)
3. [Calculation Formula & Processing Rules](#calculation-formula--processing-rules)
4. [Input Validation & Error Handling](#input-validation--error-handling)
5. [Project Structure](#project-structure)
6. [Setup & Installation Guide](#setup--installation-guide)
7. [Screenshots](#screenshots)
8. [Known Limitations](#known-limitations)
9. [Developer Information](#developer-information)

---

## Problem Statement & Target User
* **Target User:** Undergraduate and diploma students tracking semester-by-semester academic standing (e.g., Good Standing, Dean's List, or First Class Honours).
* **Problem Solved:** Students often struggle to estimate how hard they need to score in their current semester to recover or maintain a target CGPA, especially when total accumulated credits vary each semester. **SmartPointer** automates cumulative grade-point calculations and immediately classifies whether a target is realistic, challenging, or mathematically unachievable within a single semester.

---

## Key Features & Technical Architecture
* **Modern Material Design 3 UI:** Styled with a high-contrast **Deep Navy (`#0F172A`)** and **Teal (`#0D9488`)** color palette, custom launcher icon, and responsive `ScrollView` + `MaterialCardView` layouts adaptable across multiple screen sizes.
* **Three-Destination Navigation:** Seamless switching between **Dashboard** (`MainActivity`), **History** (`HistoryActivity`), and **About** (`AboutActivity`) via `BottomNavigationView`.
* **Diverse Input Widgets (4 Inputs, 3 Widget Types):**
  1. **Current CGPA:** Decimal numeric `EditText` (`0.00` – `4.00`).
  2. **Completed Credit Hours:** Integer numeric `EditText` (`0` and above).
  3. **Current Semester Credits:** Interactive `SeekBar` slider (`1` – `25` credit hours) with live label updates.
  4. **Target CGPA Milestone:** Dropdown `Spinner` offering common academic benchmarks (e.g., `3.00 Good Standing`, `3.50 Dean's List`, `3.75 First Class`, `4.00 Maximum`).
* **Multi-Record Local Persistence:** Automatically saves every valid calculation result into a local `JSONArray` stored inside Android `SharedPreferences`, allowing users to review past simulations or clear all history anytime.
* **Android Share Intent (`Intent.ACTION_SEND`):** Enables users to share concise calculation summaries or the direct APK download link via messaging apps without exposing sensitive personal records.

---

## Calculation Formula & Processing Rules
The application computes the required semester GPA using cumulative quality points:

$$\text{Required GPA} = \frac{(\text{Target CGPA} \times (\text{Completed Credits} + \text{Semester Credits})) - (\text{Current CGPA} \times \text{Completed Credits})}{\text{Semester Credits}}$$

Based on the computed result, SmartPointer applies **four classification rules** to generate status indicators and study recommendations:

| Condition | Feasibility Status | UI Card Indicator | Actionable Recommendation |
| :--- | :--- | :--- | :--- |
| $\text{Required GPA} \le 0.00$ | **Target Surpassed** | Teal / Blue | Target milestone is already secured; maintain consistent study habits. |
| $0.00 < \text{Required GPA} \le 3.49$ | **Realistic** | Green | Achievable with steady coursework and regular revision. |
| $3.50 \le \text{Required GPA} \le 4.00$ | **Challenging** | Amber / Yellow | Requires Dean's List-level performance across all current subjects. |
| $\text{Required GPA} > 4.00$ | **Unachievable in One Semester** | Red | Exceeds the 4.00 maximum; plan a multi-semester recovery target. |

---

## Input Validation & Error Handling
To prevent runtime crashes and invalid math operations (such as division by zero), the app enforces strict input guards:
* **Empty CGPA Field:** Displays inline error `"Please enter your current CGPA"`.
* **Out-of-Range CGPA (`< 0.00` or `> 4.00`):** Displays `"Valid CGPA is between 0.00 and 4.00"`.
* **Empty or Negative Completed Credits:** Displays `"Please enter valid completed credit hours"`.
* **Zero Semester Credits:** `SeekBar` enforces a minimum of `1` credit hour to prevent division-by-zero exceptions.

---

## Project Structure
```text
SmartPointer/
├── app/
│   └── src/
│       └── main/
│           ├── java/com/example/smartpointer/
│           │   ├── MainActivity.kt        # Core GPA calculation, validation & JSON saving
│           │   ├── HistoryActivity.kt     # Retrieves & renders saved JSONArray records
│           │   └── AboutActivity.kt       # Developer profile, GitHub link & Share App intent
│           ├── res/
│           │   ├── layout/
│           │   │   ├── activity_main.xml
│           │   │   ├── activity_history.xml
│           │   │   ├── activity_about.xml
│           │   │   ├── item_history_card.xml
│           │   │   └── spinner_item.xml
│           │   ├── menu/
│           │   │   └── bottom_nav_menu.xml
│           │   └── values/
│           │       ├── colors.xml
│           │       ├── strings.xml
│           │       └── themes.xml
│           └── AndroidManifest.xml
└── README.md
```

---

## Setup & Installation Guide

### Option 1: Direct APK Installation (Android Device)
1. Download the latest release APK directly from GitHub Releases:  
   [Download SmartPointer.apk (v1.0)](https://github.com/syuqrullah0503/SmartPointer/releases/download/v1.0/SmartPointer.apk)
2. Open the downloaded `SmartPointer.apk` file on your Android smartphone (Android 7.0 / API 24 or higher).
3. If prompted by Android security settings, enable **Allow from this source** under **Install unknown apps**, then tap **Install**.

### Option 2: Run from Source Code (Android Studio)
1. Clone this repository or extract `SmartPointer.zip`:
   ```bash
   git clone [https://github.com/syuqrullah0503/SmartPointer.git](https://github.com/syuqrullah0503/SmartPointer.git)
   ```
2. Open **Android Studio**, select **Open**, and choose the `SmartPointer` root folder.
3. Wait for Gradle sync and dependency resolution to finish.
4. Select a physical Android device or emulator (e.g., Pixel 8 API 34+) and click **Run (`▶`)**.

---

## Screenshots

| Dashboard (Calculator) | Saved Records (History) | Developer Profile (About) |
| :---: | :---: | :---: |
|<img width="407" height="877" alt="image" src="https://github.com/user-attachments/assets/f9d98c2b-1000-490a-95ff-cb6cef51323c" />
 |<img width="417" height="883" alt="image" src="https://github.com/user-attachments/assets/3b932def-f004-46d8-81b0-f4f5ecd4cd5e" />
 | <img width="422" height="877" alt="image" src="https://github.com/user-attachments/assets/c82f9fd0-d827-4151-92c1-c8d79f2a439f" />
 |

---

## Known Limitations
* **Standard 4.00 Scale Only:** Does not support universities using 5.00 or percentage-based grading systems.
* **No Course-Level Breakdown:** Calculates aggregate semester GPA rather than individual course letter grades (`A+`, `A`, `A-`, etc.).
* **Local-Only Storage:** History records are stored locally via `SharedPreferences` and are cleared if the user uninstalls the app or clears app storage.

---

## Developer Information
* **Name:** Muhammad Syahir Syuqrullah bin Shamsuddin
* **Student ID:** 2025430408
* **Group:** T5CS2703B1
* **Programme:** CS270 — Bachelor of Computer Science (Hons.) Mobile Computing
* **Institution:** Universiti Teknologi MARA (UiTM)
* **GitHub Repository:** [https://github.com/syuqrullah0503/SmartPointer](https://github.com/syuqrullah0503/SmartPointer)
