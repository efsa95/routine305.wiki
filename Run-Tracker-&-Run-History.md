## Description:
The Run Tracker in FitForge allows the user to track the distance, pace and time of a run, while simultaneously viewing their location on a map. 

## Logic – Behind the scenes

### 1. Page Setup
When the user opens the Run Tracker page, the app initializes these Page State Variables:

runningTime	Integer	Tracks elapsed run time (seconds).
runDistance	Double	Tracks total distance run (miles).
locationPoints	List<LatLng>	Stores GPS points for the route.
isRunning	Boolean	True if the run is active.
currentLocation	LatLng	Latest known location of the user.
runPace	String	Calculates and stores the pace (e.g., "8:30/mi").

### 2. User Clicks Start
When the Start Button is tapped:

Update Page State:
Set isRunning = true, reset runningTime and runDistance to 0.

Start Timer:
Begin a background timer that ticks every second to update runningTime.

Conditional Check:
If isRunning == true, trigger:

Start Periodic Action:

Periodically (every few seconds) update:

currentLocation

Add new currentLocation to locationPoints list.

Calculate distance from previous location → Add to runDistance.

Update runPace based on time and distance.

✅ Update Page State → Timer → IsRunning → Periodic Update of distance/location/pace.

### 3. During the Run
While running:

The map widget constantly updates the current marker based on currentLocation.

runningTime, runDistance, and runPace are updated live and displayed on the UI.

### 4. User Clicks Save
When the Save Button is tapped:

Create Firestore Document in the completedRuns collection:

Fields being saved:

user → Reference to current user.

durationSeconds → Total run time.

distanceMiles → Total run distance.

routePoints → List of LatLng points recorded.

dateOfRun → Timestamp when the run was completed.

Navigate to Run History Page:
After saving, the app moves the user to their list of saved runs.

✅ Backend Call (Create Document) → Navigate to Run History Page.

### 5. Run History Page
Queries the completedRuns collection.

Displays each past run with:

Date

Distance

Time

Pace


## Full Logic Visual Flow
User opens Run Tracker Page

 ↓

App initializes Page State Variables

 ↓

User taps Start

 ↓

Set isRunning = true, start timer, track locations

 ↓

Periodically update distance, pace, and path

 ↓

User taps Save

 ↓

Create new document in Firestore (completedRuns)

 ↓

Navigate to Run History

 ↓

Display past runs