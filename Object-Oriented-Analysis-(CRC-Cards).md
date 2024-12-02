# Event

## EventActivity
|Responsibilities| Collaborators |Akshay, Gareth|
|:---|:---|
|Display event details (description, date, location, and poster).|EventDetails|
|Allow entrants to join or leave the event waiting list. | WaitingListActivity |
| Display a QR code that allows scanning for event sign-up. | QRCodeUtlis |
|Provide a button to navigate to add for the event (for organizers). | OrganizerMainActivity |

## EventDetails
|Responsibilities| Collaborators | Gareth |
|:---|:---|
|Handle the logic for creating and managing events | Event |
|Fetch event details from EventDetails and pass them to Event | OrganizerEventAdapter |
|Manage the waiting list (add/remove entrants) and send updates to Event | OrganizerWaitingListAdapter|
|Handle event edits and update the database via Event |CreateEventActivity |
|Check for geolocation restrictions (if applicable) |CreateEventActivity |

## EventEditActivity
|Responsibilities| Collaborators |Akshay, Gareth|
|:---|:---|
|Allow organizers to edit event details (title, description, date, capacity, etc.).| EventDetailsActivity |
|Allow organizers to upload or update event posters| OrganizerMainActivity |
|Allow organizers to enable/disable geolocation requirements|CreateEventActivity|
|Provide a button to delete an event|EventDetailsActivity|

## Event
|Responsibilities| Collaborators | Akshay, Gareth|
|:---|:---|
|Store event data such as title, description, location, capacity, and waiting list | OrganizerMainActivity |
|Save, update, and delete event information in Firebase Firestore | Firebase Firestore |
|Retrieve the list of entrants and their geolocation (if required) from Firebase ||
|Manage event capacity (limit the number of entrants if set by the organizer)||
|Store the event poster image||

***

# Entrant

## EntrantActivity
|Responsibilities| Collaborators | Dipen, Rishav |
|:---|:---|
| Display entrant’s profile information | Entrant |
| Show the list of events the entrant has joined | EventDetails |
| Allow the entrant to view details about events they have joined | |
| Provide options to edit profile or upload profile picture ||
| Display notifications to the entrant (lottery results, new event invites, etc.)||

## EntrantEventAdapter
|Responsibilities| Collaborators | Dipen, Rishav|
|:---|:---|
|Manage the entrant’s profile (name, email, profile picture).| ProfileActivity|
|Fetch entrant details from EntrantDB and pass them to EntrantActivity| ProfileActivity|
|Handle logic for joining or leaving events by interacting with EventController| Entrant.WaitingListActivity|
|Update entrant information (profile edits) and send the changes to EntrantDB| ProfileActivity|
|Manage the process of receiving and processing notifications|MyFirebaseMessagingService|

## EntrantDB
|Responsibilities| Collaborators | Dipen, Rishav |
|:---|:---|
| Store entrant data, including profile information, events joined, and notification preferences | ProfileActivity|
| Save and update profile pictures in Firebase Firestore | FirebaseUtils |
| Retrieve data related to entrants’ participation in events |Entrant.WaitingListActivity|
| Store the entrant’s notification preferences (opt-in/opt-out) |ProfileActivity|

***

# Organizer

### OrganizerMainActivity

| Responsibilities | Collaborators |Akshay, Gareth|
| --- | --- |
| Creates a new organizer profile with details like email, password, and facility information in the Firebase Firestore database.|FacilityProfileActivity|
Updates organizer profile values in the Firebase Firestore database.|FacilityProfileActivity|
Reads organizer details from the Firebase Firestore database. |FacilityProfileActivity|

### OrganizerEventAdapter

| Responsibilities | Collaborators | Gareth, Akshay|
| --- | --- |
| Connects to the Firebase Firestore database to handle operations related to the organizer.|OrganizerEventAdapter|

### Organizer

| Responsibilities | Collaborators | Akshay, Gareth, Dipen, Rishav |
| --- | --- |
Manages facility details (such as name, location, and contact information).|FacilityProfileActivity|
Creates, publishes, and manages events.|CreateEventActivity|
Uploads, updates, and manages event posters.|CreateEventActivity |
Views and manages the entrants on the waiting list.|OrganizerWaitingListActivity|
Sets and enforces limits on the number of entrants for an event.|CreateEventActivity|
Draws participants for events based on available spots.|OrganizerWaitingListActivity|
Sends notifications to entrants about event invitations, cancellations, and updates.|MyFirebaseMessagingServices|
Replaces canceled participants by re-sampling from the waiting list.|OrganizerWaitingListActivity|


### OrganizerEventAdapter

| Responsibilities | Collaborators |Akshay, Gareth|
| --- | --- |
| Manages the organizer’s responsibilities related to event creation and management.|EventArrayAdapter|
Facilitates the relationship between events and the waiting list for the organizer.|OrganizerMainActivity|
Provides an interface for the organizer to view and monitor waiting list participants and event status.|OrganizerWaitingListActivity|


***


# Admin

### AdminDB

| Responsibilities | Collaborators |Nathan|
| --- | --- |
Updates the value of the admin stored in the Firebase Firestore database.|AdminBrowseActivity|
Reads the value of the Admin from the Firebase Firestore database.|AdminBrowseActivity|



### AdminProfileManager

| Responsibilities | Collaborators |Nathan|
| --- | --- |
| Allows administrators to browse and remove profiles that violate app policies.|FacilityProfileActivityAdmin|
Removes user profiles and related data (e.g., event participations, profile picture) if necessary.|EntrantProfileAdminView, ImageAdapterAdmin |
Provides administrators with access to view profile details, including contact information.|AdminBrowseActivity|




***


# Notification

### NotificationActivity

| Responsibilities | Collaborators |Rishav|
| --- | --- |
| Displays notifications to users (entrants and organizers).|MyFirebaseMessagingService|
Allows users to view details about notifications (e.g., lottery results, event updates).|MyFirebaseMessagingService|
Provides a user interface for dismissing or marking notifications as read.|MyFirebaseMessagingService|

### NotificationDB

| Responsibilities | Collaborators |Rishav|
| --- | --- |
| Stores notification data, including message content, recipient details, and read/unread status.|MyFirebaseMessagingService|
Saves, updates, and retrieves notifications in the Firebase Firestore database.|MyFirebaseMessagingService|
Retrieves notifications based on recipient (entrant or organizer) and status.|MyFirebaseMessagingService|

### NotificationPreferences

| Responsibilities | Collaborators |
| --- | --- |
| Stores and manages user preferences for receiving notifications.|ProfileActivity|
Allows users to enable or disable notifications for specific events and types.|ProfileActivity|
Tracks user preferences for notification delivery (e.g., app notifications).|ProfileActivity|


***


# Profile

### ProfileActivity

| Responsibilities | Collaborators | Dipen, Rishav|
| --- | --- |
| Displays the user’s profile information, including name, email, and profile picture.|ProfileActivity|
Allows users to edit their profile details and update their profile picture.|ProfileActivity|
Offers access to notification settings.|SettingActivity|


***


# WaitingList

| Responsibilities | Collaborators |Dipen, Gareth|
| --- | --- |
| Stores a list of entrants who have expressed interest in an event.|OrganizerWaitingListActivity|
Provides methods to remove entrants from the list who haven't accepted or rejected the invitation.|OrganizerSelectedListActivity|
Updates the list based on the selection or cancellation results from PoolingSystem.|OrganizerSelectedListActivity, OrganizerCancelledListActivity|


***


# QRCode 

| Responsibilities | Collaborators |Rishav, Akshay|
| --- | --- |
| Generates unique QR codes for each event, linking to the event’s details page. |CreateEventActivity|
Allows entrants to scan QR codes to access event details or register for the event. |MainActivity|
Stores and manages QR code data (hash values) in Firebase Firestore.|CreateEventActivity|


***


# GeoLocation

| Responsibilities | Collaborators |Gareth|
| --- | --- |
| Shows the entrants location on the map |MapsActivity|
Enforces location-based restrictions if set by the event organizer.|CreateEventActivity|
Tracks the entrant’s location at the time of registration or access if required by the event.|MapsActivity|














 




















