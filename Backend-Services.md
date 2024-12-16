## Authentication Method: 
* Email and password
## Cloud Functions. 
* User Delete: allows firebase to delete users in the storage 
## Database Security.
* Only current developers of the app are allowed to modify the app
* Only users who posted items are allowed to modify their items
* Only the user who posted the item and the user who claimed the item can see the messages
## Metrics/Analytics. 
* Metrics are collected thanks to Google Firebase's analytics, where in Flutterflow, we create an analytics event tied to each of the buttons that send a user to a screen and posts/claims an item. When the user visits the screen or posts/claims an item, Firebase shows that the event happened
* There is also a Net Promoter Score survey that gets asked the first time a user visits the messages screen that asks the user if they would share the app to others
