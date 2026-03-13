# Start Flow

### RegistrationActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Take in as input user sign up information (name, email, phone, role) | User |
| Store device ID | User |
| Add a user to the database | User |
| Direct user to their appropriate home page upon successful sign up | User, AdminHomeActivity, EventsList Activity |

### LogInActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Recognize a user by their device ID | User |
| Direct user to their appropriate home page upon successful login | User, AdminHomeActivity, EventsList Activity |

### User

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user info (id, name, email, phone, role) | User |
| Allow access to user info | EventsListActivity, AdminHomeActivity, EventDetailsActivity |

### MyApp

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user as a global variable so it can be accessed throughout the app | User, EventsListActivity, AdminHomeActivity, EventDetailsActivity |

### EventUtils

| Responsibilities | Collaborators |
|------------------|---------------|
| Perform event-related database operations | Event, User, EntrantListType, EventsListFragment |

### FirestoreUtils

| Responsibilities | Collaborators |
|------------------|---------------|
| Perform fetch-related database operations | CreateEventDialogFragment |

### FirebaseDB

| Responsibilities | Collaborators |
|------------------|---------------|
| Perform user-related database operations | Role |


# Entrant Flow

### EventsListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display info buttons | CriteriaAppGuideActivity |
| Accept filters to pass along | FilterEventsDialogFragment, FilterEventsDialogFragment |
| Display scan QR, profile, and notification buttons | EntrantSettingsActivity |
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
| Display events as list items with organizer, name, draw date, attendees | Event, EventsListFragment |

### EventDetailsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display details (organizer, name, draw date, registration period, attendees count, tags, description) | Event |
| Display control options based on user role and status (entrant can join or leave waitlist, organizer can view waitlist or edit their event) | User,  OrganizerWaitlistActivity, EditEventActivity, |

### FilterEventsDialogFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Take as input filters (name, status, tags, registration dates, draw date) from user for events | User, Event |
| Allow the removal of previously set filters | EventsListActivity |
| Pass filters along | EventsListActivity |

### EntrantSettingsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the user's details (name, email, phone) | FirebaseDB |
| Allow user to log out | User |
| Allow user to delete their account | MyApp |
| Allow user to update their details |  |

### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details (id, name, organizer, draw date, registration period, attendees, waitlist, tags, description, poster) | EventDetailsActivity, EventArrayAdapter, EventsListFragment |

### CriteriaAppGuideActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display lottery selection rules | EventsListActivity |


# Organizer Flow

### CreateEventDialogFragment

| Responsibilities | Collaborators |
|------------------|---------------|
| Take as input event details (name, registration period, draw date, attendee limit)  | Event |
| Create an event from the details and store it in the database | Event, FirestoreUtils|

### EditEventActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Take in as input details of an event (name, organizer, draw date, registration period, attendees, waitlist, tags, description, poster) to update the database with | Event, EventUtils |

### OrganizerWaitlistActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch an organizer's event's waitlist info  | OrganizerWaitlistAdapter |
| Display an organizer's event's waitlist info  | OrganizerWaitlistAdapter, EventDetailsActivity |

### OrganizerWaitlistAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetches an organizer's event's entrants on waitlist  | OrganizerWaitlistActivity |
| Display an organizer's event's entrants on waitlist  | OrganizerWaitlistActivity |


# Admin Flow

### AdminHomeActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display button to view admin user's profile | AdminActivity |
| Display buttons to view events, entrants, organizers, images | AdminEventsActivity, AdminProfilesListActivity, AdminOrganizersListActivity, AdminImagesActivity |

### AdminActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the admin user's profile | User |

### AdminEventsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the events stored in the database | EventsListFragment |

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
| Allow deletion of the images stored in the database | PosterImageHandler |

### AdminImagesArrayAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display poster images in a grid | Image, AdminImagesActivity |

### PosterImageHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch all poster images in the database | Image, AdminImagesActivity |
| Delete functionality of poster images from the database | Image, AdminImagesArrayAdapter, AdminImagesActivity |
| Upload functionality of poster images to the database | Image |

### Image

| Responsibilities | Collaborators |
|------------------|---------------|
| Store a path to an image url | PosterImageHandler, AdminImagesActivity, AdminImagesArrayAdapter |