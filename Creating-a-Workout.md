## Workout Dashboard
- The workout dashboard first calls the user document from Firebase to display currently stored workout plans.
- If no workouts are stored, nothing is displayed.
- The **"+"** icon calls the "createWorkoutComponent".

### createWorkout Component
- This component simply displays a text box to enter a "workout name".
- The "Create Workout" button makes a backend call to Firestore and stores the workout name and user ID to be used later.

### workoutDisplay Component
- This component queries the "workouts" collection and retrieves a list of user documents containing workout names.
- The workout names are passed into the `workoutDoc` parameter, which is used to display the various names.
- The "Details" button transitions to the `exerciseEditPage` and passes the name of the selected workout to a page parameter to display it at the top of the page.

## Exercise Edit Page
- This page works almost identically to the "workoutDashboard".
- The `workoutName` text at the top comes from the page parameter `workoutPageName`, which is passed in from the `workoutDashboard`.
- The **"+"** icon calls the "addExercise" Component.
- A query to the user collection is made with two filters:
  1. The authenticated user ID.
  2. The workout name associated with each added exercise.

### addExercise Component
- Much like the `createWorkout` Component, this component includes text boxes for the exercise name, desired reps, and desired sets.
- When the "Add Exercise" button is clicked, the entered information is saved into the `exercises` collection, along with the workout name to be cross-referenced and displayed in the `exerciseDisplay` component.

### exerciseDisplay Component
- A query is made to the "exercises" collection, passing the exercise names to the `exerciseDoc` parameter.
- The exercise name, reps, and sets are then displayed.

## Optional Components:
- **Modular Components**: The `createWorkoutComponent` and `addExerciseComponent` are designed to be reusable across different pages of the app, allowing for modular functionality.
- **Navigation**: The transition to the `exerciseEditPage` and passing of parameters (e.g., workout name) is handled using FlutterFlow’s built-in navigation methods.
