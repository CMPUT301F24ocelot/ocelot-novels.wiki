# Event

## EventActivity
|Responsibilities| Collaborators |
|:---|:---|
|Display event details (description, date, location, and poster).|EventController|
|Allow entrants to join or leave the event waiting list. | EntrantActivity |
| Display a QR code that allows scanning for event sign-up. | EventEditActivity |
|Provide a button to navigate to eventEditActivity for editing the event (for organizers). | QR Code |

## EventController
|Responsibilities| Collaborators |
|:---|:---|
|Handle the logic for creating and managing events | EventActivity |
|Fetch event details from EventDB and pass them to EventActivity | EventDB |
|Manage the waiting list (add/remove entrants) and send updates to EventDB | EntrantController |
|Randomly select entrants for the lottery and notify them via NotificationController | NotificationController |
|Handle event edits and update the database via EventDB | |
|Check for geolocation restrictions (if applicable) | |

## EventEditActivity
|Responsibilities| Collaborators |
|:---|:---|
|Allow organizers to edit event details (title, description, date, capacity, etc.).| EventController |
|Allow organizers to upload or update event posters| EventDB |
|Allow organizers to enable/disable geolocation requirements||
|Provide a button to delete an event||

## EventDB
|Responsibilities| Collaborators |
|:---|:---|
|Store event data such as title, description, location, capacity, and waiting list | EventController |
|Save, update, and delete event information in Firebase Firestore | Firebase Firestore |
|Retrieve the list of entrants and their geolocation (if required) from Firebase ||
|Manage event capacity (limit the number of entrants if set by the organizer)||
|Store the event poster image||

***

# Entrant

## EntrantActivity
|Responsibilities| Collaborators |
|:---|:---|
| Display entrant’s profile information | EntrantController |
| Show the list of events the entrant has joined | EventActivity |
| Allow the entrant to view details about events they have joined | NotificationActivity |
| Provide options to edit profile or upload profile picture ||
| Display notifications to the entrant (lottery results, new event invites, etc.)||

## EntrantController
|Responsibilities| Collaborators |
|:---|:---|
|Manage the entrant’s profile (name, email, profile picture).| EntrantActivity |
|Fetch entrant details from EntrantDB and pass them to EntrantActivity| EntrantDB |
|Handle logic for joining or leaving events by interacting with EventController| EventController |
|Update entrant information (profile edits) and send the changes to EntrantDB| NotificationController |
|Manage the process of receiving and processing notifications||

## EntrantDB
|Responsibilities| Collaborators |
|:---|:---|
| Store entrant data, including profile information, events joined, and notification preferences | EntrantController |
| Save and update profile pictures in Firebase Firestore | Firebase Firestore |
| Retrieve data related to entrants’ participation in events ||
| Store the entrant’s notification preferences (opt-in/opt-out) ||

***

# Organizer

### OrganizerDB

| Responsibilities | Collaborators |
| --- | --- |
| Creates a new organizer profile with details like email, password, and facility information in the Firebase Firestore database.|OrganizerDBConnector|
Updates organizer profile values in the Firebase Firestore database.|Organizer|
Reads organizer details from the Firebase Firestore database.
Deletes an organizer profile from the Firebase Firestore database.

### OrganizerDBConnector

| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database to handle operations related to the organizer.|OrganizerDB|

### Organizer

| Responsibilities | Collaborators |
| --- | --- |
| Stores the organizer’s email and password.|EventController|
Manages facility details (such as name, location, and contact information).|EntrantController|
Creates, publishes, and manages events.|NotificationController|
Uploads, updates, and manages event posters.|PoolingSystem|
Views and manages the entrants on the waiting list.|QR Code|
Sets and enforces limits on the number of entrants for an event.
Draws participants for events based on available spots.
Sends notifications to entrants about event invitations, cancellations, and updates.
Replaces canceled participants by re-sampling from the waiting list.

### OrganizerProfileManager

| Responsibilities | Collaborators |
| --- | --- |
| Allows organizers to update and manage their profile details (name, email, contact information, and facility).|OrganizerDB|
Provides access to the organizer’s event history and facility information.|EventController|
Enables the organizer to edit or delete event-related details as necessary.|NotificationController|

### OrganizerManagementController

| Responsibilities | Collaborators |
| --- | --- |
| Manages the organizer’s responsibilities related to event creation and management.|EventController|
Facilitates the relationship between events and the waiting list for the organizer.|PoolingSystem|
Provides an interface for the organizer to view and monitor waiting list participants and event status.|QR Code|


***


# Admin

### AdminDB

| Responsibilities | Collaborators |
| --- | --- |
| Creates a new admin with an email and a password in the Firebase Firestore database.|AdminDBConnector|
Updates the value of the admin stored in the Firebase Firestore database.|Admin|
Reads the value of the Admin from the Firebase Firestore database.
Deletes an Admin from the Firebase Firestore database.

### AdminDBConnector

| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database.|AdminDB|

### Admin

| Responsibilities | Collaborators |
| --- | --- |
| Stores the admin’s email and password.|User|

### AdminProfileManager

| Responsibilities | Collaborators |
| --- | --- |
| Allows administrators to browse and remove profiles that violate app policies.|UserStorageController|
Removes user profiles and related data (e.g., event participations, profile picture) if necessary.|UserDB|
Provides administrators with access to view profile details, including contact information.|AdminDB|

### AdminController

| Responsibilities | Collaborators |
| --- | --- |
| Oversees admin functions like removing inappropriate users, events, and facilities.|UserController|
Allows admins to manage facilities, users, and events at a higher level.|EventController|
Provides administrative control over system components for moderation and compliance with policies.|NotificationController|


***


# Notification

### NotificationActivity

| Responsibilities | Collaborators |
| --- | --- |
| Displays notifications to users (entrants and organizers).|NotificationController|
Allows users to view details about notifications (e.g., lottery results, event updates).|EntrantActivity|
Provides a user interface for dismissing or marking notifications as read.|EventActivity|

### NotificationController

| Responsibilities | Collaborators |
| --- | --- |
| Manages the creation, delivery, and status tracking of notifications for users.|NotificationActivity|
Sends notifications to entrants when they are selected or not selected in the lottery.|EntrantController|
Sends event updates to entrants and organizers (e.g., cancellations, schedule changes).|EventController|
Manages notification preferences for each user by interacting with NotificationPreferences.|ProfileController|
Allows other controllers (e.g., ProfileController) to access and update notification preferences.|NotificationPreferences|
Tracks read/unread status of notifications.|Firebase Firestore|
Applies notification preferences for each user when sending notifications.

### NotificationDB

| Responsibilities | Collaborators |
| --- | --- |
| Stores notification data, including message content, recipient details, and read/unread status.|NotificationController|
Saves, updates, and retrieves notifications in the Firebase Firestore database.|Firebase Firestore|
Retrieves notifications based on recipient (entrant or organizer) and status.
Deletes notifications related to events or users who have been removed.

### NotificationPreferences

| Responsibilities | Collaborators |
| --- | --- |
| Stores and manages user preferences for receiving notifications.|NotificationController|
Allows users to enable or disable notifications for specific events and types.|ProfileController|
Tracks user preferences for notification delivery (e.g., app notifications).
Applies preferences during notification creation and delivery.


***


# Profile

### ProfileActivity

| Responsibilities | Collaborators |
| --- | --- |
| Displays the user’s profile information, including name, email, and profile picture.|ProfileController|
Allows users to edit their profile details and update their profile picture.|EntrantActivity|
Provides options to view the list of events the user has joined.|NotificationController|
Offers access to notification settings, which are managed via NotificationController.

### ProfileController

| Responsibilities | Collaborators |
| --- | --- |
| Manages profile information for users (entrants and organizers).|ProfileActivity|
Fetches profile details from ProfileDB and passes them to ProfileActivity.|ProfileDB|
Handles updates to profile information (e.g., name, email, profile picture).|NotificationController|
Manages profile picture uploads and changes, storing them in ProfileDB.
Interacts with NotificationController to access and update user notification settings as part of the profile.

### ProfileDB

| Responsibilities | Collaborators |
| --- | --- |
| Stores user profile data, including name, email, and profile picture.|ProfileController|
Saves, updates, and retrieves profile information from Firebase Firestore.|Firebase Firestore|
Manages profile picture data, including uploads, updates, and removals.

### NotificationController

| Responsibilities | Collaborators |
| --- | --- |
| Manages NotificationPreferences and provides access to user-specific settings.|ProfileController|
Allows other classes (such as ProfileController) to enable or disable notifications for specific events and types based on user preferences.|NotificationPreferences|
Applies notification settings when sending notifications.


***


# PoolingSystem

| Responsibilities | Collaborators |
| --- | --- |
| Randomly selects entrants from the waiting list based on the number of available spots for an event.|WaitingList|
Manages re-selection if a selected entrant cancels or declines the invitation.|EventController|
Communicates results to NotificationController to notify selected entrants.|NotificationController|


***


# WaitingList

| Responsibilities | Collaborators |
| --- | --- |
| Stores a list of entrants who have expressed interest in an event.|EventController|
Provides methods to add or remove entrants from the list.|EntrantController|
Updates the list based on the selection or cancellation results from PoolingSystem.|PoolingSystem|
Maintains the current count of entrants on the waiting list for capacity management.|EventDB|


***


# QRCode

| Responsibilities | Collaborators |
| --- | --- |
| Generates unique QR codes for each event, linking to the event’s details page. |EventActivity|
Allows entrants to scan QR codes to access event details or register for the event. |EventController|
Stores and manages QR code data (hash values) in Firebase Firestore.|Firebase Firestore|


***


# GeoLocation

| Responsibilities | Collaborators |
| --- | --- |
| Verifies the geographic location of entrants attempting to join an event.|EventController|
Enforces location-based restrictions if set by the event organizer.|EntrantController|
Tracks the entrant’s location at the time of registration or access if required by the event.|Firebase Firestore|














 




















