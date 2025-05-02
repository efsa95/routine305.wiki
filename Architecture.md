## Purpose:  
Detail the structure and components of the app, both frontend and backend. This section outlines how FitForge is organized to support custom workouts, habit tracking, and real-time user interactions across devices.

### Frontend Architecture:  
The frontend of FitForge is developed using **Flutterflow**, a visual app builder for Flutter. It allows rapid development of a cross-platform mobile UI while also supporting custom Dart functions for added flexibility. Key elements of the frontend include:

- **Authentication Screens** – login, signup  
- **Dashboard** – displays workout stats, progress, and habits  
- **Workout Builder** – interface to create and modify workout plans  
- **Run Tracker** – GPS-enabled screen for tracking outdoor runs  
- **Habit Tracker** – log daily habits and view streaks  

### Backend Architecture:  
The backend is powered by **Firebase**, a suite of cloud services by Google. It handles authentication, analytics, and serverless data storage. The data layer uses **Firestore**, a real-time NoSQL cloud database, enabling responsive updates across user devices. Components include:

- **Firebase Authentication** – secure sign-up and login with email/password  
- **Firestore Database** – stores user profiles, workout plans, run history, and habits  
- **Firebase Analytics** – tracks app usage patterns and user engagement  


