

## Purpose:  
Detail the configuration and usage of various services integrated into the app.

### Authentication:  
FitForge uses a simple **email and password** authentication method configured through **Firebase Authentication**. This allows users to securely register, log in, and manage their sessions. No third-party sign-ins (Google, Facebook, etc.) are currently integrated. Authentication is managed entirely through Flutterflow’s built-in support for Firebase, with no custom rules or logic added.

### Cloud Functions:  
No Cloud Functions are currently implemented in FitForge. All backend logic is handled through Firebase and Flutterflow's native features.

### Database Security:  
**Database security rules** are managed through **Flutterflow**, which automatically sets appropriate read/write permissions based on the authenticated state of the user. These rules are tied to Firebase Firestore and ensure that users only have access to their own data.

### Metrics/Analytics:  
**Firebase Analytics** is integrated into the app via Flutterflow. It tracks key user interactions such as:
- Account creation and login events  
- Workout plan creation  
- Run tracking usage  
- App session duration  

This data helps monitor engagement and identify areas for improvement.

### A/B Testing:  
Visual A/B tests were conducted during development. These included:
- Changing the text label of the "Create Account" button to assess user response  
- Planning to bundle a default workout plan with new accounts (though this feature was never implemented)

### Remote Configuration:  
Remote Config is **not currently used** in this version of the app. All configuration is static and handled within the Flutterflow UI.
