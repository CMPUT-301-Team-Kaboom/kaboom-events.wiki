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

### AdminsProfilesListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the entrants stored in the database | ProfileArrayAdapter |
| Allow deletion of the entrants stored in the database | ProfileArrayAdapter |

### AdminsOrganizersListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the organizers stored in the database | OrganizerArrayAdapter |
| Allow deletion of the organizers stored in the database | OrganizerArrayAdapter |

### AdminsImagesActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the images stored in the database | ImageArrayAdapter |
| Allow deletion of the images stored in the database | ImageArrayAdapter |

