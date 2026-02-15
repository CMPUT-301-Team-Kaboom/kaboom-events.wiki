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
| Upload and update a PosterImage for their Event | PosterImage |
| View and update an Event WaitingList  | WaitingList |
| Run sampling or draw a replacement Entrant for an Event from its WaitingList | LotteryManager |
| View, cancel, or export an Event's chosen Entrants | EventRegistration |
| Send Event notifications | NotificationManager | 




### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| View and remove Events | Event |
| View and remove UserProfiles | UserProfile |
| View and remove PosterImages | PosterImage |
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
| Store event details (name, description, schedule, capacity, registration period) | Organizer | 
| Associate and manage an event waiting list | WaitingList |
| Associate an event poster image | PosterImage |
| Define eligibility and registration constraints (dates, capacity, geolocation) | GeoVerification |
| Provide event data for QR code generation and event views | QRCodeService |
| Track accepted and registered entrants | EventRegistration |




### WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Add and remove entrants to/from event waiting lists | UserProfile | 
| Maintain an ordered set of interested entrants | Event |
|  Provide entrant pool data for lottery sampling | LotteryManager |
| Report total entrant count and waiting list status | Event |



### LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Select a random set of entrants from an event waiting list based on event capacity and draw size | WaitingList, Event |
| Create and update invitation outcomes (invited, not selected, replacement invited) | EventRegistration |
| Trigger replacement draws when a selected entrant declines or is cancelled | EventRegistration, WaitingList |
| Enforce lottery rules and constraints (e.g., registration window closed before drawing) | Event |
| Provide draw results for organizer views and exports | EventRegistration, Organizer |




### EventRegistration

| Responsibilities | Collaborators |
|------------------|---------------|
| Record invitation status for entrants (invited, accepted, declined, expired, cancelled) | UserProfile, Event |
| Allow entrants to accept or decline invitations within the registration period | UserProfile, Event |
| Promote accepted entrants to the final enrolled/attendee list | Event |
| Record cancellations and expose them for replacement draws | LotteryManager |
| Provide final lists for organizer monitoring and CSV export (invited, accepted, cancelled) | Organizer, Event |




### NotificationManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Notify entrants of lottery outcomes (selected, not selected, replacement selected) | LotteryManager, UserProfile |
| Notify entrants of invitation updates (accepted confirmation, decline confirmation, cancellation) | EventRegistration, UserProfile |
| Respect entrant notification preferences (opt out / allowed) | UserProfile |
| Log notifications for administrator review and auditing | Administrator |
| Send organizer-initiated messages to entrant groups (all, selected, cancelled) | Organizer, EventRegistration |




### QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR codes for each Event | Event |
| Decode scanned QR codes and navigate an Entrant to the Event details | Entrant |




### PosterImage

| Responsibilities | Collaborators |
|------------------|---------------|
| Be created or updated by the Organizer | Organizer |
| Represent poster data for an event | Event |




### GeoVerification

| Responsibilities | Collaborators |
|------------------|---------------|
| Verify the location and Entrant is joining an Event from | DeviceIdentity |
| Be enabled or disabled for an Event | Event |
