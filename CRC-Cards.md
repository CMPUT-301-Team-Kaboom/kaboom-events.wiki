### Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Join or leave an Event WaitingList | WaitingList |
| View and filter Events that are open for registration | Event |
| Receive lottery results | NotificationManager |
| Accept or decline an invite for an Event | EventRegistration |
| Create, update, or delete their own UserProfile | UserProfile |
| Be identified from device credentials | DeviceIdentity | 




### Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create an Event or Event series | Event |
| Upload and update a PosterImage for their Event | PosterImageHandler |
| View and update an Event WaitingList  | WaitingList |
| Run sampling or draw a replacement Entrant for an Event from its WaitingList | LotteryManager |
| View, cancel, or export an Event's chosen Entrants | EventRegistration |
| Send Event notifications | NotificationManager | 




### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| View and remove Events | Event |
| View and remove UserProfiles | UserProfile |
| View and remove PosterImages | PosterImageHandler |
| View and remove Organizers | Organizer |
| Review notifications | NotificationManager | 





### UserProfile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store, update, and delete personal information | DeviceIdentity |
| Know notification settings | NotificationManager|
| History of event participation | EventRegistration| 




### DeviceIdentity

| Responsibilities | Collaborators |
|------------------|---------------|
| Identify an Entrant using their device | Entrant |
| Link a device ID to a UserProfile | UserProfile | 




### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store Event details (name, description, schedule, capacity, registration period) | Organizer | 
| Associate and manage an Event WaitingList | WaitingList |
| Request Poster updates/deletes | PosterImageHandler |
| Define eligibility and registration constraints (dates, capacity, geolocation) | GeoVerification |
| Provide Event data for QR code generation and Event views | QRCodeService |
| Track accepted and registered Entrants | EventRegistration |




### WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Add and remove Entrants to/from event WaitingLists | UserProfile | 
| Maintain an ordered set of interested Entrants | Event |
| Provide Entrant pool data for lottery sampling | LotteryManager |
| Report total Entrant count and WaitingList status | Event |



### LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Select a set of Entrants from an Event WaitingList (event capacity, draw size) | WaitingList |
| Create and update invitation for selected Entrants (invited, not selected, replacement invited) | EventRegistration |
| Select replacement Entrant when someone declines or cancels | EventRegistration, WaitingList |
| Ensure the lottery is only run when registration is closed | Event |
| Provide draw results to Organizer | Organizer |




### EventRegistration

| Responsibilities | Collaborators |
|------------------|---------------|
| Track invitation status for Entrants (invited, accepted, declined, cancelled) | UserProfile, Event |
| Allow Entrants to accept or decline invitations within the registration period | UserProfile |
| Add accepted Entrants to the final Event attendee list | Event |
| Record cancellations so replacements can be drawn | LotteryManager |
| Provide registration lists to Organizers (invited, accepted, cancelled) | Organizer |




### NotificationManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Notify Entrants of lottery results (selected, not selected, replacement selected) | LotteryManager, UserProfile |
| Notify Entrants of invitation and registration updates (accepted confirmation, decline confirmation, cancellation) | EventRegistration, UserProfile |
| Respect Entrant notification preferences (opt out / allowed) | UserProfile |
| Log notifications for Administrator review | Administrator |
| Send Organizer-initiated messages to Entrant groups (all, selected, cancelled) | Organizer |




### QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR codes for each Event | Event |
| Decode scanned QR codes and navigate an Entrant to the Event details | Entrant |




### PosterImageHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload/Create/Delete poster assets | Organizer |
| Only allow Admins/organizers to edit the poster Image| Organizer, Administrator, Event |




### GeoVerification

| Responsibilities | Collaborators |
|------------------|---------------|
| Verify the location, and Entrant is joining an Event from | DeviceIdentity |
| Be enabled or disabled for an Event | Event |
