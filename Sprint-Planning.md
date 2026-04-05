Each week covers what team members worked on and completed in the previous week.

# Week 1 Meeting Feb 24
Attendance: Anna, Ash, Ben, Liz, Kevin

## Discussion:
Team discussed outcome of Project Part 2 and began planning upcoming work for Project Part 3. User stories were divided for each team member with goals set for the next week and further for Project Part 3.


# Week 2 Meeting March 3
Attendance: Alyssa, Anna, Ash, Ben, Liz, Kevin

## Discussion:
Team talked about progress over the previous week and laid out steps to be completed for next.

## Updates:
### Ben
Completed:
- UI for Registration and Event details activities as well as shallow event creation fragment (related to Issue #48)
- UI Templates for project wide reusability
- Java code for Event details, Shallow event creation and connecting event list with event Details (related to Issues #21, #25)
- PR Reviews
- Issues closed: 
- #48: Shallow Event Creation
- #21: US 02.01.04: Organizer set registration period
- #25: US 02.03.01: Organizer limit num of entrants

Blockers: n/a  

Working on next:
- finishing event details functionality (related to #15, #21, #25)

### Kevin
Completed:
- US 01.07.01: Entrant device identification
- US 01.05.05: Entrant view criteria/guidelines for lottery selection process

Blockers:
- None

Working on Next:
- Code event listeners for lottery criteria page
- Admin related user stores

### Elizabeth
Completed: 
- Fetched events from db
- US 01.01.03: Entrant event list

 Blockers:
- The Event class should store the name of the event organizer for easier display
- Don’t know how to show posters yet

Working on Next:
- Setup event lists for all roles

### Anna
Completed: 
- US: 01.02.01 Entrant add personal Info 
- US: 01.02.02 Entrant update person Info 

Blockers:
- None 

Working on Next:
- US 01.02.04: Entrant delete profile
- US 01.01.02: Entrant Leave waiting list for specific event
- US 01.01.01: Entrant Join waiting list for specific event

### Alyssa
Completed:
- US 02.01.04 As an organizer, I want to set a registration period.

Blockers:
- QR Code - need to figure out logic of bringing the user to an event view specific to either entrant or organizer or admin 
- Geolocation, database connecting

Working on next:
- US 02.01.01 As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app.
- US 03.01.01 As an administrator, I want to be able to remove events.
- US 03.02.01 As an administrator, I want to be able to remove profiles.
- US 03.05.01 As an administrator, I want to be able to browse profiles.
- US 03.07.01 As an administrator I want to remove organizers that violate app policy.

### Ashley
Completed: 
- US 02.04.01: Organizer upload event poster to details
- US 02.04.02: Organizer event poster update

Blockers:
- Waiting on event UI for connecting the button functionality

Working on Next:
- US 03.06.01: Admin browse images
- US 03.03.01: Admin remove images


# Week 3 Meeting March 10
Attendance: Alyssa, Anna, Ash, Ben, Liz, Kevin

## Discussion:
Asked TA for clarification on admin profiles, notifications and image handling.
Discussed team assignments heading into project part 3 deadline.

## Updates:
### Ben
Completed: 
- Event class logic updates
- GlobalUser logic
- Button actions for EventDetailsActivity
- Event Creation db integration
- PR reviews

Blockers: n/a

Working on Next:
- Lottery code
- Javadocs
- PR reviews and support leading into PP3

### Ashley
Completed:
- US 02.02.01: Organizer view list of entrants in wait list
- US 03.06.01: Admin browse images
- US 03.03.01: Admin remove images
- Integrating image uploading with admin image browsing
- PR reviews :D

Blockers:
- Firebase payment upgrade

Working on Next:
- Hooking up image uploading to the database
- Javadocs and Unit tests

### Kevin
Completed:
- Admin home page
- Finished criteria page

Working on next:
- US 03.08.01: Admin review logs of notifications sent by orgs
- Javadocs :(

### Elizabeth
Completed: 
- Organizer event list display connected to db
- US 03.04.01: Admin browse events
- A few pr reviews

Blockers:
- Couldn’t get a button to work

Working on Next:
- US 01.01.04: Entrant filter events list
- Javadocs to my classes

### Anna 
Completed: 
- US: 01.01.01 Entrant join waiting list 
- US: 01.01.02 Entrant leave waiting list 
- US: 01.02.04 Entrant delete profile 

Working on next: 
- Javadocs to classes
- Update CRC

### Alyssa:
Completed:
- US 03.01.01 As an administrator, I want to be able to remove events.
- US 03.02.01 As an administrator, I want to be able to remove profiles.
- US 03.05.01 As an administrator, I want to be able to browse profiles.
- US 03.07.01 As an administrator I want to remove organizers that violate app policy.

Blockers:

Working on next:
- Testing
- Javadocs for my own stuff
- Update UI screens for UI Explained and UI Flowchart

# Week 4 Meeting March 17

## Discussion
Planning assignments for Week 5 and discussion on team improvements for Project Part 4  
Project Part 3 demo with Mentor TA

## Updates

### Ben
Completed:
- PR Reviews
- UML Diagram
- Documentation
- Event Filtering by Tags and Enrollment status (#4)
- DB integration for Entrant joining/leaving waitlist (#1, #2)
- Updated UI elements and information for event guidelines (#16)
- Refactored package hierarchy
- Refactored entrant primary button behaviour
- Closed Issues:
 #4: US 01.01.04: Entrant filter events list (co-closed with Elizabeth)


### Ashley
Completed:
- US 02.06.01: Organizer view invited entrants
- US 02.06.03: Organizer see final enrolled entrants
- US 02.06.02: Organizer list of cancelled entrants
- Unit Tests
Blockers:
- Figuring out Mockito and how to stub nested tasks
Working on next:
US 02.08.02: Organizer comment on own events
US 01.08.02: Entrant view comments on event
US 01.08.01: Entrant comment on event

### Elizabeth 
Completed: 
- US 01.01.04: Filtering of events (with Ben)
- Update part of UML
- Update most CRC

Blockers:
- Didn’t have time to get all filtering functionality working myself

Working on Next:
- US 01.0.1.05 and US 01.01.06: Updating filtering for the new requirements
- Test updated filtering

### Alyssa
Completed:
- Intent testing
- UI storyboard 
Next:
- QR Codes (finally)
- Co-organizers on event


### Kevin
Completed: 
- Admin notifications list
Next:
- All of notifications user stories from second half

# Project Part 4
# Week 5 Meeting March 24

## Discussion
Outlined work for the next week; goal to complete app code and functionality by next Tuesday.

## Updates over previous work week

### Ben 
Completed:
- US 02.05.02 Sampling waitlist for event creation
- US 02.01.02 Private event creation
- US 01.06.02 Entrant sign up for an event
- US 01.05.02 Entrant accept invitation when chosen
- US 01.05.03 Entrant decline invitation
- #155 Database utilities refactor
- Updated UI to show drawDate
- Authentication methods

### Kevin
Completed:
- All of notifications

Next:
- Make alyssa do the rest ( :( - alyssa)
- Jk im not evil i will collaborate


### Ashley
Completed:
- US 02.08.02: Organizer comment on own events
- US 01.08.02: Entrant view comments on event
- US 01.08.01: Entrant comment on event

Blockers:
- None

Working on Next:
- US 02.06.05: Organizer export list of entrants to CSV
- US 02.06.04: Organizer cancel entrants that didn't sign up

### Anna 
Completed: 
- US 02.02.0: Organizer Map of entrants

Working on Next: 
- Bugs
- WOW factor
- US 02.02.03: Organizer Toggle geolocation requirement

### Elizabeth
Completed: 
- US 01.01.05 and US 01.01.06: Updated filtering to match new user stories.
- Wrote test cases for the filtering
- US 01.02.03: Started entrant event history.

Blockers:
- None

Working on Next:
- US 01.02.03: Finish entrant event history.
- Test entrant event history.
- Bugs

### Alyssa
Completed:
- US 02.01.01 As an organizer I want to create a new public event and generate a unique promotional QR code that links to the event description and event poster in the app.
- Fix tags in edit events

Next
- Fix edit events to refresh
- Finish co-organizer (organizer add co-organizer)
- US 02.09.01 As an organizer, I want to assign an entrant as a co-organizer for my event, which prevents them from joining the entrant pool for that event.
- device id -> add guard for relevant entrant given organizer id
- Add QR to db (create upon creation of public event)

# Week 6 Meeting March 31

## Discussion
Discussed work completed over the past week, did tests of all user stories, planned and began rehearsal of presentation

## Updates over previous work week

### Ben 
- Cleaned up EventDetailsUI
- fixed Admin EventDetails activity buttons
- co-completed with e-seto US 01.05.07: Entrant accept/decline private event invitation

### Ashley
- US 02.06.05: Organizer export list of entrants to CSV
- US 02.06.04: Organizer cancel entrants that didn't sign up
- Updated UML diagram
- Partially updated CRC cards

### Elizabeth
- US 01.02.03: Finish entrant event history
- US 02.01.03: Allow searching for entrants and sending private invites
- US 01.05.07: Entrant accept/decline private event invitation (with Ben)
- Partially updated CRC cards

### Alyssa
- US 02.01.02: No QR code for private events
- US 01.06.01: Entrant view event details by scanning QR code
- US 02.09.01: Refined co-organizer functionality
- Bug fixes
- Partially updated UI flowchart & UI explained page