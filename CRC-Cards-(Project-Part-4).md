# Start Flow

### RegistrationActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Take in as input user sign up information (name, email, phone, role) | User |
| Store device ID | User |
| Add a user to the database | User |
| Direct user to their appropriate home page upon successful sign up | User, HomeActivity, EventsList Activity |
| If registering an admin account, user must enter a passkey in order to do so | AdminRegistrationFragment |

### AdminRegistrationFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows a registering admin to enter a passkey to register | RegistrationActivity |

### LogInActivity 
| Responsibilities | Collaborators |
|------------------|---------------|
| Recognize a user by their device ID | User |
| Direct user to their appropriate home page upon successful login | User, AdminHomeActivity, EventsList Activity |

### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details (id, name, organizer, start date, registration period, attendees, waitlist, tags, description, poster) | EventDetailsActivity, EventArrayAdapter, EventsListFragment |

### User

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user info (id, name, email, phone, role) | User |
| Allow access to user info | EventsListActivity, AdminHomeActivity, EventDetailsActivity |

### Image

| Responsibilities | Collaborators |
|------------------|---------------|
| Store a path to an image url | PosterImageHandler, AdminImagesActivity, AdminImagesArrayAdapter |

### MyApp

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user as a global variable so it can be accessed throughout the app | User, EventsListActivity, AdminHomeActivity, EventDetailsActivity |

### EventsFilter

| Responsibilities | Collaborators |
|------------------|---------------|
| Checks events for a filter match | Event |

### EventUtils

| Responsibilities | Collaborators |
|------------------|---------------|
| Perform event-related database operations | Event, User, EntrantListType, EventsListFragment |

### FirestoreUtils

| Responsibilities | Collaborators |
|------------------|---------------|
| Perform fetch-related database operations | CreateEventDialogFragment |

### UserUtils

| Responsibilities | Collaborators |
|------------------|---------------|
| Perform user-related database operations | Role |

### PosterImageHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch all poster images in the database | Image, AdminImagesActivity |
| Delete functionality of poster images from the database | Image, AdminImagesArrayAdapter, AdminImagesActivity |
| Upload functionality of poster images to the database | Image |

# Entrant Flow

### EventsListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display info buttons | CriteriaAppGuideActivity |
| Accept filters to pass along | FilterEventsDialogFragment, EventsListFragment |
| Display scan QR, profile, and notification buttons | EntrantSettingsActivity, NotificationsListActivity |
| Display create event button if user is organizer or filter tabs if user is entrant | User, CreateEventDialogFragment |
| Display events from the database according to user role | User, EventsListFragment |

### EventsListFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch events from database according to user role (all events for an entrant, personally made events for an organizer) | User, Event |
| Filter events when user applies filters | Event, EventArrayAdapter, EventsListActivity, FilterEventsDialogFragment |
| Display fetched events | Event, EventArrayAdapter, EventsListActivity |
| Allow events to be clickable to get more details | Event, EventDetailsActivity |

### EventArrayAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display events as list items with organizer, name, start date, attendees and if tab is set to History display an entrant's status for the event  | Event, EventsListFragment |

### EventDetailsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display details (organizer, name, start date, registration period, attendees count, tags, description) | Event |
| Display control options based on user role and status (entrant can join or leave waitlist, organizer can view waitlist or edit their event) | User,  OrganizerWaitlistActivity, EditEventActivity, |

### FilterEventsDialogFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Take as input a filter (name, status, tags, registration dates, start date) from user for events | User, Event, EventsFilter |
| Allow the removal of previously set filters | EventsListActivity |
| Pass filters along | EventsListActivity, EventsFilter |

### EntrantSettingsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the user's details (name, email, phone) | FirebaseDB |
| Allow user to log out | User |
| Allow user to delete their account | MyApp |
| Allow user to update their details |  |
| Allow user to opt out of notifications | NotificationManager |

### CriteriaAppGuideActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display lottery selection rules | EventsListActivity |

### QRCodeManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR codes for each Event | Event, CreateEventDialogFragment | 
| Return QR Image for display or saving | PosterImageHandler, CreateEventDialogFragment |
| Decode scanned QR codes and navigate to the Event details| User |

### GeolocationManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Request device location permissions | User |
| Store entrant join location in database | EventUtils, Event, User |
| Check whether geolocation is enabled for an event | Event |
| Retrieve device location when entrant joins waitlist | EventDetailsActivity, User | 

### EventGeolocation

| Responsibilities | Collaborators |
|------------------|---------------|
| Store Event geolocation settings | Event, GeoLocationManager |
| Store whether geolocation requirement is enabled | Event |

### EventCommentsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows entrants to view comments on an event | EventCommentArrayAdapter, EventDetailsActivity |
| Allows organizers to view comments on their events | EventCommentArrayAdapter, EventDetailsActivity |
| Allows entrants to comment on an event | EventUtils |
| Allows organizers to comment on their events | EventUtils|

### EventCommentArrayAdapter 

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays comments with text, timestamp, and username | UserUtils, EventCommentsActivity |
| Allows organizers to delete comments on their events | EventUtils |
| Allows admins to delete comments from all events | EventUtils |

### NotificationsListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetches a list of notifications received by entrant |  |
| Fetches a list of notifications sent by organizer |  |
| Displays notification logs for user |  |
| Allows user to view full notification window | FullNotificationWindowFragment |

### FullNotificationWindowFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays the full notification window | NotificationsListActivity |
| Allows entrants to go to the event for which the notification was sent | EventDetailsActivity |


# Organizer Flow

### CreateEventDialogFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Take as input event details (name, registration period, start date, attendee limit, privacy)  | Event |
| Create an event from the details and store it in the database | Event, EventUtils |

### EditEventActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Take in as input details of an event (name, organizer, start date, registration period, attendees, waitlist, tags, description, poster) | Event, PosterImageHandler |
| Update event in database | EventUtils |
| Allows organizers to add a co-organizer to an event |  |

### OrganizerWaitlistActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch an organizer's event's waitlist info  | OrganizerEntrantListAdapter, EventDetailsActivity |
| Display an organizer's event's waitlist info  | OrganizerEntrantListAdapter |
| Allows organizer to send notifications to entrants on waitlist | CreateNotificationDialogFragment |
| Allows organizer to send notifications to entrants to join the event if it is private | OrganizerPrivateInvitationsActivity |

### OrganizerInvitedActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch an organizer's event's invited list info  | OrganizerEntrantListAdapter, EventDetailsActivity |
| Display an organizer's event's invited list info  | OrganizerEntrantListAdapter |
| Allows organizers to send notifications to entrants who won the lottery | CreateNotificationDialogFragment |
| Allows organizers to manually uninvite entrants who cancelled | EventUtils |

### OrganizerEnrolledActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch an organizer's event's enrolled list info  | OrganizerEntrantListAdapter |
| Display an organizer's event's enrolled list info  | OrganizerEntrantListAdapter |
| Allows organizers to send notifications to entrants who enrolled to the event | EventDetailsActivity |
| Allows organizers to export a list of enrolled entrants to a CSV file | CreateNotificationDialogFragment |

### OrganizerDeclinedActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch an organizer's event's declined list info  | OrganizerEntrantListAdapter, EventDetailsActivity |
| Display an organizer's event's declined list info  | OrganizerEntrantListAdapter |
| Allows organizer to send notifications to entrants who didn't sign up | CreateNotificationDialogFragment |

### OrganizerEntrantListAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetches an organizer's event's entrants on a list  |  |
| Display an organizer's event's entrants on a list  | OrganizerWaitlistActivity, OrganizerInvitedActivity, OrganizerEnrolledActivity, OrganizerDeclinedActivity |

### OrganizerPrivateInvitationsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows organizers to search for entrants to invite based on name, email, or phone number |  |
| Sends notification to entrants who were invited to the event | CreateNotificationDialogFragment |

### PrivateInviteEntrantArrayAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays entrants that organizer can invite to private event |  |
| Allows organizers to invite entrants to a private event | OrganizerPrivateInvitationsActivity |

### CreateNotificationDialogFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Take as input text to send to an entrant as a notification | User, Event, OrganizerPrivateInvitationsActivity, OrganizerWaitlistActivity, OrganizerDeclinedActivity, OrganizerEnrolledActivity, OrganizerInvitedActivity |

### MapActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows organizers to see a map of entrants in the event waitlist |  |

# Admin Flow

### AdminHomeActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display button to view admin user's profile | EntrantSettingsActivity |
| Display buttons to view events, entrants, organizers, images | AdminEventsActivity, AdminProfilesListActivity, AdminOrganizersListActivity, AdminImagesActivity |

### AdminEventsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetches the events stored in the database | EventUtils, AdminEventArrayAdapter |
| Displays the events stored in the database | AdminEventArrrayAdapter |
| Allow clicking the events to see more details | Event, EventDetailsActivity |

### AdminEventArrayAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display events as list items | Event, AdminEventsActivity |
| Allow deletion of the events stored in the database | Event |

### AdminProfilesListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetches the entrants stored in the database | ProfileArrayAdapter |
| Displays the entrants stored in the database | ProfileArrayAdapter |

### ProfileArrayAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrant profiles as list items with name and email | User, AdminProfilesListActivity |
| Allow deletion of the entrants stored in the database | User |

### AdminOrganizersListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetches the organizers stored in the database | OrganizerArrayAdapter |
| Displays the organizers stored in the database | OrganizerArrayAdapter |

### OrganizerArrayAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display organizer profiles as list items with name and email | User, AdminOrganizersListActivity |
| Allow deletion of the organizers stored in the database | User |

### AdminImagesActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the images stored in the database | ImageArrayAdapter |

### AdminImagesAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display poster images in a grid | Image, AdminImagesActivity |

| Allow deletion of the images stored in the database | PosterImageHandler |

### AdminNotificationsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch all Notification Logs |  |
| Display Notification Logs for admin views | AdminHomeActivity |
