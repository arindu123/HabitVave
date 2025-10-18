# HabitWave

**Building Better Habits, One Wave at a Time**

A beautiful, intuitive Android application designed to help users form, track, and maintain positive daily routines through motivation, visualization, and mindful reflection.

---

## 🌟 Overview

HabitWave is an Android habit-tracking companion that transforms routine-building from a chore into an engaging, rewarding experience. By combining daily habit tracking, mood journaling, hydration monitoring, and streak visualization, HabitWave motivates users to stay consistent with their personal goals.

Built with **Kotlin** and **Android Studio**, HabitWave demonstrates modern mobile development practices including fragment-based navigation, local data persistence, and meaningful notifications.

---

## ✨ Key Features

### 📋 Custom Habit Manager
Create and manage personalized daily routines like "Read for 20 minutes," "Practice yoga," or "Limit screen time." Track completion with an intuitive daily checklist, with all data persisting across sessions.

### 💭 Reflection Journal with Icons
Log your feelings and daily reflections using expressive emojis and icons. Track not just physical habits, but your mental well-being with timestamped entries that grow into a meaningful journal.

### 🔔 Smart Notifications
Flexible reminders powered by AlarmManager/WorkManager keep you accountable. Receive motivational messages like "Keep your streak alive!" that persist even after app restarts.

### 📊 Streak & Progress Visualization
Built-in charts using MPAndroidChart showcase your consistency and progress. Visual trends highlight your accomplishments and inspire you to keep the wave going.

### 💧 Hydration Tracker
Monitor daily water intake with customizable goals and reminder intervals. Stay hydrated with periodic nudges throughout your day.

### ⚙️ Personalized Settings
Control notification preferences, set daily goals, and customize reminders to fit your lifestyle. Export or reset your data anytime.

---

## 🏗️ Technical Architecture

### Project Structure
```
HabitWave/
├── MainActivity (Fragment Host)
├── Fragments/
│   ├── HabitFragment
│   ├── ReflectionFragment
│   ├── HydrationFragment
│   └── SettingsFragment
├── Data Management (SharedPreferences)
└── Notifications (AlarmManager/WorkManager)
```

### Core Technologies
- **Language:** Kotlin
- **UI Framework:** Android Jetpack (Fragments, Navigation)
- **Data Storage:** SharedPreferences (lightweight, reliable)
- **Notifications:** AlarmManager & WorkManager
- **Charts:** MPAndroidChart
- **Layout:** ConstraintLayout (responsive design)

### Data Persistence
SharedPreferences securely stores:
- User's created habits and metadata
- Reflection entries with emojis and timestamps
- Reminder intervals and notification settings
- Hydration intake and goals
- User preferences and app settings

### Navigation & State Management
- Fragment-based navigation for modular screen design
- State preservation across device rotations
- Explicit intents for in-app navigation
- Implicit intents for external sharing

### Responsive Design
Fully adaptive layouts support:
- Multiple device sizes (phones & tablets)
- Portrait and landscape orientations
- Touch-optimized interface elements

---

## 🎨 User Interface & Design

### Visual Identity
HabitWave features a modern, energetic design:
- **Primary Color:** Modern Teal (#00897B)
- **Secondary Color:** Soft Indigo (#5C6BC0)
- **Mood-Specific Colors:** Dedicated palette for emotional tracking
- **Dynamic Icons & Emojis:** Engaging visual feedback throughout

### Interface Components
- Bottom navigation for seamless section access
- Card-based layouts for visual hierarchy
- Animated progress indicators and streak counters
- Motivational messaging integrated throughout

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (latest version)
- Android SDK (API level 24 and above)
- Kotlin compiler

### Installation
1. Clone the repository
2. Open in Android Studio
3. Sync Gradle dependencies
4. Build and run on emulator or device

### Permissions Required
- `android.permission.POST_NOTIFICATIONS` (for reminders)
- `android.permission.SCHEDULE_EXACT_ALARM` (for notifications)

---

## 📊 Evaluation Criteria

| Requirement | Implementation |
|---|---|
| **Functionality** | Custom habits, mood journaling, hydration tracking, notifications |
| **User Interface** | Modern, colorful design with responsive layouts |
| **Code Quality** | Well-organized, documented Kotlin code following Android best practices |
| **Data Persistence** | SharedPreferences for habits, reflections, reminders, and settings |
| **Advanced Features** | Progress visualization and streak tracking with MPAndroidChart |

---

## 🔮 Future Enhancements

- 📱 Integration with wearable data (steps, sleep tracking)
- ☁️ Cloud backup and cross-device synchronization
- 🤖 Personalized insights and AI-driven habit recommendations
- 🏆 Social sharing and community challenges
- 📈 Advanced analytics and trend predictions

---

## 👨‍💻 Development Info

**Student ID:** IT23817562  
**Batch:** WD_B3.01  
**Course:** IT2010 – Mobile Application Development  
**Institution:** SLIIT, Faculty of Computing  
**Assessment:** Lab Exam 03

---

## 📝 License

This project is developed as part of academic coursework at SLIIT.

---

## 🤝 Contributing

Feedback and suggestions are welcome. Feel free to fork and submit pull requests for improvements.

---

**HabitWave: Your Personal Habit Wave Starts Here** 🌊
