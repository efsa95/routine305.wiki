## Purpose
Describe the user experience flow, including the navigation and interaction within the app.

---

![Error loading](https://github.com/efsa95/routine305/blob/main/wikiFiles/wikiWorkflowChart.png)



## App Screen Flow

The app is structured around a set of key screens and components that guide users through workout tracking and fitness goal setting. Below is a textual representation of the screen navigation flow as depicted in the app’s flowchart.

### 📱 Screens and Navigation Flow

1. **AccountCreationPage**
   - ➡️ Navigates to: `MainPage`

2. **MainPage**
   - ➡️ Navigates to:
     - `WorkoutDashboard`
     - `onboarding`
     - `RunTracker`

3. **onboarding**
   - ➡️ Navigates to: `RunTracker`

4. **WorkoutDashboard**
   - ➡️ Navigates to:
     - `SubmitWorkout`
     - `exerciseEditPage`
     - `createWorkoutComponent` (component)

5. **SubmitWorkout**
   - ➡️ Navigates to:
     - `exerciseEditPage`

6. **exerciseEditPage**
   - ➡️ Uses: `addExerciseComponent` (component)

7. **RunTracker**
   - ➡️ Navigates to:
     - `RunProgressPage`
     - `timer`
     - `ProgressPage`

---

## Reusable Components

- **createWorkoutComponent** – Used in `WorkoutDashboard`
- **addExerciseComponent** – Used in `exerciseEditPage`

---

## Notes

- All navigation logic is handled within **FlutterFlow**.
- The UX is streamlined for workout creation, tracking, and progress review.
