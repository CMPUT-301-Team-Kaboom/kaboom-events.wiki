### Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Join or leave an Event WaitingList | WaitingList, UserProfile |
| View and filter Events that are open for registration | Event |
| Receive lottery results | NotificationManager |
| Accept or decline an invite for an Event | EventRegistration |
| Manage their own UserProfile (create, update, delete) | UserProfile |
| Be identified from device credentials | DeviceIdentity | 




### Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create an Event or Event series | Event |
| Upload and update a poster image for their Event | PosterImageHandler |
| View and update an Event WaitingList  | WaitingList |
| Run sampling or draw a replacement Entrant for an Event from its WaitingList | LotteryManager, EventRegistration, WaitingList |
| View, cancel, or export an Event's chosen Entrants | EventRegistration |
| Send Event notifications | NotificationManager | 




### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| View and remove Events | Event |
| View and remove UserProfiles | UserProfile |
| View and remove poster images | PosterImageHandler |
| View and remove Organizers | Organizer |
| Review notifications sent in app| NotificationManager | 





### UserProfile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store, update, and delete personal information | DeviceIdentity |
| Know notification settings | NotificationManager |
| Track history of Event participation | EventRegistration | 




### DeviceIdentity

| Responsibilities | Collaborators |
|------------------|---------------|
| Identify an Entrant using their device | Entrant |
| Link a device ID to a UserProfile | UserProfile | 




### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store details (name, description, schedule, capacity, registration period) | Organizer | 
| Define eligibility and registration constraints (dates, capacity, geolocation) | GeoVerification |
| Own and manage an Event WaitingList | WaitingList |
| Request poster images | PosterImageHandler |
| Provide Event data for QR code generation and Event views | QRCodeService |
| Track accepted and registered Entrants | EventRegistration |




### WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Add and remove Entrants to and from Event WaitingLists | UserProfile | 
| Maintain an ordered collection of interested Entrants | Event |
| Report total Entrant count and WaitingList status | Event |
| Provide Entrant pool data for lottery sampling | LotteryManager |
| Be provided to NotificationManager to send out notifications when Entrant joins or leaves a WaitingList | NotificationManager |




### LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Select a set of Entrants from an Event WaitingList | WaitingList |
| Creates EventRegistration to store invited Entrant statuses 
| EventRegistration |
| Draw replacement Entrant when someone declines or is cancelled | EventRegistration, WaitingList |
| Ensure the lottery is only run when registration is closed | Event |
| Provide draw results to Organizer | Organizer |




### EventRegistration

| Responsibilities | Collaborators |
|------------------|---------------|
| Track invitation status for Entrants (invited, accepted, declined, cancelled) | UserProfile, Event |
| Allow Entrants to accept or decline invitations within the registration period | UserProfile |
| Add accepted Entrants to the final Event attendee list | Event |
| Record cancellations so replacements can be drawn | LotteryManager |
| Provide registration statuses to Organizers (invited, accepted, declined, cancelled) | Organizer |




### NotificationManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Send notifications to Entrants (lottery result, updates, status confirmations) | EventRegistration, UserProfile |
| Send Organizer messages to Entrant groups (all, selected, cancelled) | Organizer, UserProfile |
| Respect Entrant notification preferences (opt out or allowed) | UserProfile |
| Log notifications for Administrator review | Administrator |





### QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR codes for each Event | Event |
| Decode scanned QR codes and navigate an Entrant to the Event view | Event |




### PosterImageHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload, create, or delete poster images | Organizer |
| Only allow Administartors or Organizers to edit the poster image| Organizer, Administrator, Event |




### GeoVerification

| Responsibilities | Collaborators |
|------------------|---------------|
| Verify the location an Entrant is joining an Event from | DeviceIdentity, Event |
| Be enabled or disabled for an Event | Event |
