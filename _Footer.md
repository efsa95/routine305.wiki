Summary
# ✅ Habit Tracker – Logic Behind the Scenes

The **Habit Tracker** page in FitForge allows users to log daily health habits—such as running, drinking water, and lifting weights. The app tracks daily streaks and stores this data in Firestore, motivating users to build consistent routines.

---

## 1. Page Setup

When the user opens the **Habit Tracker** page, the app initializes the following state and backend variables:

- **HabitsCounter** (Integer): Tracks the user’s streak of completed daily habits.
- **UserID** (String): Unique ID linking data to the current user.
- **LastCompleted** (Integer): Unix timestamp of the last date habits were logged.
- **[Checkboxes]**: UI toggles for:
  - `Did you run today?`
  - `Did you drink water today?`
  - `Did you lift weights today?`

---

## 2. User Logs Habits

When all three checkboxes are selected and the **Return** button is tapped:

- The app uses the `getCurrentDate()` custom function to get today's date as a Unix timestamp.
- It uses `getYesterdayDate()` to calculate yesterday's date.
- It compares `LastCompleted` to determine if the streak should **continue** or **reset**:
  - If `LastCompleted == yesterday`: Increment `HabitsCounter`.
  - Else: Reset `HabitsCounter` to 1.

---

## 3. Backend Logic

On submission:

- Firestore updates the **Habits** collection with:
  - `HabitsCounter`: Incremented or reset based on streak logic.
  - `LastCompleted`: Updated to today’s timestamp.
- Custom Dart functions used:
  - `getCurrentDate()` – returns today’s Unix timestamp.
  - `getYesterdayDate()` – returns yesterday’s Unix timestamp.
  - `getCurrentWeek()` – (optional) for weekly analytics.

---

## 4. Streak Display

At the top of the page:

- The **Current Streak** card shows `[X] Days`.
- This value is fetched from `HabitsCounter` in Firestore.
- The UI is updated in real-time when the user logs habits.

---

## Full Logic Visual Flow – Habit Tracker Page

```plaintext
User opens Habit Tracker Page
↓
App fetches Page State and Firestore values:
    - HabitsCounter
    - LastCompleted
↓
User checks all 3 daily habits:
    - Did you run today?
    - Did you drink water today?
    - Did you lift weights today?
↓
User taps "Return"
↓
App executes custom functions:
    → getCurrentDate() → returns today's date (Unix)
    → getYesterdayDate() → returns yesterday's date (Unix)
↓
Conditional Logic:
    - If today is not already logged:
        - If LastCompleted == yesterday:
              → Increment HabitsCounter
        - Else:
              → Reset HabitsCounter to 1
↓
Update Firestore:
    - LastCompleted = today’s date
    - HabitsCounter = updated streak
↓
Refresh UI with new HabitsCounter
↓
Display “Current Streak: [X] Days”


