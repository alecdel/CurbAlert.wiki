## Visual representation of the collections and documents.
![image](https://github.com/user-attachments/assets/e1bb63cf-1a44-4f34-964f-8ab164b44469)
## Chats Collection
### Purpose: This collection stores chat-related data for user interactions. Each document represents a specific chat session.
Document Structure:
* chat_photo: URL to the image associated with the chat.
* chat_title: Title of the chat (e.g., "Sofa chair").
* createdby_ref: Reference to the user who created the chat (stored in the users collection).
* date: The timestamp when the chat was created.
* enabled: A boolean indicating if the chat is active or not.
* itemOwner: Identifier for the user who owns the associated item.
* item_ref: Reference to an item stored in the items collection.
* members_ref: List of user references participating in the chat.
* recent_update: Timestamp of the last update to the chat.
## Items Collection
### Purpose: This collection stores information about items listed in the app. Each document represents a unique item.
Document Structure:
* categories: Array of categories the item belongs to (e.g., "Accessories").
* created_time: Timestamp of when the item was created.
* details: Additional description of the item.
* image: URL to the item’s image stored in Firebase Storage.
* listingOwner: ID of the user who listed the item.
* location: Coordinates of the item’s location in latitude and longitude.
* name: Name of the item (e.g., "AI Bear man").
* pickedUp: Boolean indicating if the item has been picked up.
* pickedUpBy: ID of the user who picked up the item.
## Users Collection
### Purpose: This collection stores user profile data. Each document corresponds to a specific user.
Document Structure:
* created_time: Timestamp of when the user profile was created.
* display_name: The display name of the user (e.g., "JohnDoe").
* email: User's email address (e.g., JohnDoe@gmail.com).
* net_promoter_score: A numerical score representing user satisfaction.
* photo_url: URL to the user's profile picture (if available).
* uiDarkMode: Boolean indicating if the user prefers dark mode in the app.
* uid: Unique user identifier assigned by Firebase Authentication.
* user_name: The username chosen by the user.
## Relationships Between Collections:
chats and users:
- The createdby_ref and members_ref fields in chats reference documents in the users collection.
chats and items:
- The item_ref in chats links to a document in the items collection.
items and users:
- The listingOwner and pickedUpBy fields in items reference user documents in the users collection.