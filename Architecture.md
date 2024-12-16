# Front End
[Front end Diagram](https://www.figma.com/design/a5CyUfmxRj6rWRUCfJC9J3/CSC-305-CurbAlert!?node-id=14-81&t=WKKbFZ6sZ9oUJ72H-1)
# Backend Architecture 
## Server
### Firebase Cloud Functions
* Purpose: Acts as the serverless backend for your app. Handles business logic such as user activity tracking, DAU updates, and responding to Firebase events.
* How It Works: Firebase Cloud Functions are triggered by events like user login (via Firebase Authentication) or updates in Firestore.
## Database
### Firebase Firestore
 * Purpose: A NoSQL cloud database to store user-related data and DAU tracking information.
 * How It Works: Stores data such as user profiles (e.g., name, email) and login timestamps to track DAU.
 * Collections: Stores basic user information and tracks the user's login time for DAU purposes.
 * Firestore syncs data in real-time across devices and automatically scales based on app usage.
## Third-Party Services.
### Firebase Analytics
 * Purpose: Tracks app usage data and custom events, such as user logins, to monitor DAU.
 * How It Works: Logs custom events like user_logged_in whenever a user logs in.
 * These events are tracked to measure DAU and other app interactions.
