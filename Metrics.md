## Metrics Description – HEART Framework

This section outlines how FitForge uses the HEART framework to measure success across five key user experience categories: Happiness, Engagement, Adoption, Retention, and Task Success.

| **HEART Framework** | **Goals**                                                                 | **Signals**                                                                                     | **Metrics**                                                                                   |
|---------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| **Happiness**        | User is able to reach their goals and progress fluidly                    | - Users can demonstrate their happiness via social media or our leaderboard branch              | - Goals that are set are achieved  <br> - Frequency and percentage of users reaching goals    |
| **Engagement**       | User is creating workouts and using the app regularly to track progress   | - At least 1 workout created  <br> - Has used the app for two weeks                             | - Multiple workouts recorded <br> - Workout history checked regularly <br> - Longer completion times |
| **Adoption**         | Users create accounts and sign up to use the app                          | - Users create accounts <br> - Users complete onboarding                                         | - Account creation count <br> - Onboarding completion rate                                   |
| **Retention**        | Users return to the app each time they work out                           | - Consistent app usage from users                                                               | - Multiple logins per week <br> - Multiple workouts logged per week                          |
| **Task Success**     | Users successfully track workouts and set/complete fitness goals           | - Users complete workouts without logging out early <br> - Users reach the final workout step   | - % of users logging workouts <br> - % of successful device connections                       |


# [Heart Framework](https://docs.google.com/presentation/d/1sFD5LBsgFg1o2OLPEOdqMxO5248AhKwhmHrn1zC6zEc/edit?usp=sharing)

#### NPS
    - A pop up will display after each first workout of the week is completed asking the user to rate their experience on a scale of 1-10. This is logged in the backend in Firebase.
#### Adoption
    - Account is created and is tracked through the create account button.  once authentication is set up the next action sends to google analytics.
#### Daily Active Users
    - Firebase is notified when a workout is started 
    - Firebase is notified when a newly created workout is started for the first time
    - Firebase is notified when user attempts to create a workout but decides not to finish
    - Firebase is notified each time a user logs a workout
    - Firebase is notified by how many consecutive days a user logs a workout
    - Firebase is notified if a user returns after 3, 7, or 14 days of inactivity.
#### Retention 
#### CTR for an event on the Golden Path. This is done with Firebase Analytics custom event.

#### Task Success
    - Firebase logs when a user starts but doesn’t finish a workout creation.
    - Helps identify where users drop off during the creation process.
    - Firebase identifies when a user starts creating a workout vs. when they successfully save it.
    - Firebase identifies if a user exits the workout creation screen without saving or if an error occurs.
    

