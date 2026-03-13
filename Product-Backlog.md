This page lists all user stories for the Event Lottery System, including story point estimates, risk level, and whether the feature is included in the midway release.

Completion criteria are provided to clearly define what components and functionality must be implemented in order to complete each user story.
## Estimation Process

### Story point

Story points are a unit of measurement used in Agile frameworks to estimate the relative effort, complexity, risk, and uncertainty required to complete a user story.

Scale Used:

| Points | Meaning |
|--------|---------|
| 2–3 | Very small feature |
| 5 | Medium feature |
| 8 | Large/complex feature |

### Risk level

Risk level in a user story is a subjective, qualitative rating (typically High, Medium, Low) of the uncertainty, complexity, or potential negative impact associated with implementing that story.

Risk Levels:

- Low: Low probability and minimal impact
- Medium: Moderate complexity or integration
- High: High probability and catastrophic impact

## Story Point Summary

| Role      | Number of Stories | Total Points |
|-----------|------------------|--------------|
| Entrant   | 19 | 75 |
| Organizer | 19 | 86 |
| Admin     | 8  | 31 |
| **Total** | **46** | **192** |

## Entrant
| ID | User Story | Points | Risk | Midway Release |
|----|------------|:--------:|------|:---------------:|
| US 01.01.01 | Join waiting list for an event | 5 | Medium | Yes |
| US 01.01.02 | Leave waiting list | 3 | Low | Yes |
| US 01.01.03 | View available events | 5 | Medium | Yes |
| US 01.01.04 | Filter events by interests/availability | 5 | Medium | No |
| US 01.02.01 | Provide personal info | 3 | Low | Yes |
| US 01.02.02 | Update profile | 3 | Low | Yes |
| US 01.02.03 | View event participation history| 5 | Medium | No |
| US 01.02.04 | Delete profile | 3 | Low | No |
| US 01.04.01 | Win notification | 5 | Medium | Yes |
| US 01.04.02 | Lose notification | 3 | Low | Yes |
| US 01.04.03 | Opt out notifications | 2 | Low | No |
| US 01.05.01 | Get replacement chance | 8 | High | No |
| US 01.05.02 | Accept invitation | 3 | Low | Yes |
| US 01.05.03 | Decline invitation | 3 | Low | Yes |
| US 01.05.04 | View waiting count | 2 | Low | Yes |
| US 01.05.05 | View lottery criteria | 2 | Low | No |
| US 01.06.01 | View event via QR scan | 5 | Medium | Yes |
| US 01.06.02 | Sign up from event details | 3 | Low | Yes |
| US 01.07.01 | Device ID | 5 | Medium | No |

## Organizer

| ID | User Story | Points | Risk | Midway Release |
|----|------------|:--------:|------|:---------------:|
| US 02.01.01 | Create event + QR | 8 | High | Yes |
| US 02.01.04 | Set registration period | 3 | Low | Yes |
| US 02.02.01 | View waiting list | 3 | Low | Yes |
| US 02.02.02 | View entrants on map | 8 | High | No |
| US 02.02.03 | Enable/disable geolocation | 3 | Medium | No |
| US 02.03.01 | Limit waiting list size | 5 | Medium | Yes |
| US 02.04.01 | Upload poster | 5 | Medium | Yes |
| US 02.04.02 | Update poster | 3 | Low | Yes |
| US 02.05.01 | Notify winners | 5 | Medium | Yes |
| US 02.05.02 | Configure lottery | 8 | High | No |
| US 02.05.03 | Draw replacement | 8 | High | No |
| US 02.06.01 | View invited entrants | 3 | Low | Yes |
| US 02.06.02 | View cancelled entrants | 2 | Low | Yes |
| US 02.06.03 | Final entrants list | 3 | Low | Yes |
| US 02.06.04 | Cancel non-responders | 5 | Medium | No |
| US 02.06.05 | Export final entrants list CSV | 5 | Medium | No |
| US 02.07.01 | Notify waiting entrants  | 3 | Low | Yes |
| US 02.07.02 | Notify selected entrants  | 3 | Low | Yes |
| US 02.07.03 | Notify cancelled entrants  | 3 | Low | Yes |

## Admin

| ID | User Story | Points | Risk | Midway Release |
|----|------------|:--------:|------|:---------------:|
| US 03.01.01 | Remove events | 3 | Low | Yes |
| US 03.02.01 | Remove profiles | 3 | Low | Yes |
| US 03.03.01 | Remove images | 3 | Low | Yes |
| US 03.04.01 | Browse events | 3 | Low | Yes |
| US 03.05.01 | Browse profiles | 3 | Low | Yes |
| US 03.06.01 | Browse images | 3 | Low | Yes |
| US 03.07.01 | Remove organizers | 5 | Medium | No |
| US 03.08.01 | Review notification logs | 8 | High | No |

---

## Completion Criteria

Completion criteria define the required functionality that must be implemented to satisfy each user story.


### US 01.01.01 — Join Waiting List

**Completion Criteria**

- Event detail page displays a **Join Waiting List** button  
- Entrant can tap the button to join the waiting list  
- Entrant device ID is stored in the event waiting list in Firestore  
- Duplicate entries are prevented  
- Waiting list count updates correctly  


### US 01.01.02 — Leave Waiting List

**Completion Criteria**

- Event detail page displays a **Leave Waiting List** option  
- Entrant can remove themselves from the waiting list  
- Entrant device ID is removed from Firestore waiting list  
- Waiting list count updates accordingly  


### US 01.01.03 — View Available Events

**Completion Criteria**

- App displays a list of available events  
- Each event displays title, poster, and registration status  
- Entrant can tap an event to open event details  

### US 01.01.04 — Filter Events

**Completion Criteria**

- Entrant can filter events by interests or availability  
- Event list updates dynamically according to filters  


### US 01.02.01 — Provide Personal Information

**Completion Criteria**

- Entrant profile page allows entering name, email, and optional phone number  
- Information is stored in Firestore  
- Required fields are validated  

### US 01.02.02 — Update Profile

**Completion Criteria**

- Entrant can edit profile information  
- Updated information replaces previous data in Firestore  
- Changes persist after app restart  


### US 01.02.03 — View Event Participation History

**Completion Criteria**

- Entrant profile displays previously joined events  
- Each entry shows event name and result  


### US 01.02.04 — Delete Profile

**Completion Criteria**

- Entrant can delete their profile  
- Entrant data is removed from Firestore  
- App returns to initial state  


### US 01.04.01 — Win Notification

**Completion Criteria**

- Entrant receives notification when selected in the lottery  
- Notification includes event information  
- Notification opens event page when tapped  


### US 01.04.02 — Lose Notification

**Completion Criteria**

- Entrant receives notification if not selected  
- Notification clearly indicates the result  


### US 01.04.03 — Opt Out Notifications

**Completion Criteria**

- Entrant can disable notifications in settings  
- System stops sending notifications when disabled  

### US 01.05.01 — Replacement Invitation

**Completion Criteria**

- Entrant receives notification if selected as replacement  
- Notification includes response options  


### US 01.05.02 — Accept Invitation

**Completion Criteria**

- Entrant can accept invitation from notification or event page  
- Status updates to confirmed entrant  


### US 01.05.03 — Decline Invitation

**Completion Criteria**

- Entrant can decline invitation  
- Entrant is removed from invited list  


### US 01.05.04 — View Waiting Count

**Completion Criteria**

- Event detail page displays waiting list size  


### US 01.05.05 — View Lottery Criteria

**Completion Criteria**

- Event detail page displays lottery rules and capacity  


### US 01.06.01 — View Event via QR Scan

**Completion Criteria**

- App allows QR code scanning  
- QR code resolves to event identifier  
- Event detail screen opens after scan  


### US 01.06.02 — Sign Up from Event Details

**Completion Criteria**

- Entrant can join waiting list directly from event detail page  


### US 01.07.01 — Device ID

**Completion Criteria**

- App generates a unique device identifier  
- Device ID is used as entrant identifier in Firestore  


## Organizer


### US 02.01.01 — Create Event and QR Code

**Completion Criteria**

- Organizer can create event with title, description, capacity, and registration period  
- Event is stored in Firestore  
- System generates QR code for the event  


### US 02.01.04 — Set Registration Period

**Completion Criteria**

- Organizer can define start and end time for registration  
- System prevents joining outside the period  


### US 02.02.01 — View Waiting List

**Completion Criteria**

- Organizer can view entrants currently on waiting list  
- Entrant profile information is displayed  

### US 02.02.02 — View Entrants on Map

**Completion Criteria**

- Organizer can view entrant locations on map  
- Only entrants who enabled geolocation appear  


### US 02.02.03 — Enable/Disable Geolocation

**Completion Criteria**

- Organizer can toggle geolocation collection for the event  


### US 02.03.01 — Limit Waiting List Size

**Completion Criteria**

- Organizer can set maximum waiting list capacity  
- System blocks additional entrants when limit is reached  



### US 02.04.01 — Upload Poster

**Completion Criteria**

- Organizer can upload event poster image  
- Image is stored in Firebase Storage  


### US 02.04.02 — Update Poster

**Completion Criteria**

- Organizer can replace the existing poster  
- Updated image replaces previous image in storage  


### US 02.05.01 — Notify Winners

**Completion Criteria**

- Organizer can notify selected entrants  
- Notification includes event information  


### US 02.05.02 — Configure Lottery

**Completion Criteria**

- Organizer can configure lottery selection size and rules  


### US 02.05.03 — Draw Replacement

**Completion Criteria**

- Organizer can run replacement draw  
- System selects next entrant from waiting list  


### US 02.06.01 — View Invited Entrants

**Completion Criteria**

- Organizer can view list of invited entrants  


### US 02.06.02 — View Cancelled Entrants

**Completion Criteria**

- Organizer can view entrants who declined invitation  


### US 02.06.03 — Final Entrants List

**Completion Criteria**

- Organizer can view confirmed entrants list  


### US 02.06.04 — Cancel Non-Responders

**Completion Criteria**

- Organizer can cancel invitations if entrants do not respond within time limit  


### US 02.06.05 — Export Final Entrants List CSV

**Completion Criteria**

- Organizer can export confirmed entrants list  
- File format is CSV  


### US 02.07.01 — Notify Waiting Entrants

**Completion Criteria**

- Organizer can notify entrants still on waiting list  


### US 02.07.02 — Notify Selected Entrants

**Completion Criteria**

- Organizer can notify entrants selected in lottery  


### US 02.07.03 — Notify Cancelled Entrants

**Completion Criteria**

- Organizer can notify entrants whose invitations were cancelled  


## Admin


### US 03.01.01 — Remove Events

**Completion Criteria**

- Admin can browse through list of events
- Admin can remove events permanently from database
- Admin can see if event was deleted successfully


### US 03.02.01 — Remove Profiles

**Completion Criteria**

- Admin can browse through entrant profiles
- Admin can remove entrants permanently from the database
- Admin can see if entrant was removed successfully


### US 03.03.01 — Remove Images

**Completion Criteria**

- Admin can browse through all uploaded images
- Admin can identify associated event from image
- Admin can remove images permanently from database
- Admin can see if an image was removed successfully


### US 03.04.01 — Browse Events

**Completion Criteria**

- Admin can see a list of all events
- Admin can see summarized event in a list
- Admin can see full event details  


### US 03.05.01 — Browse Profiles

**Completion Criteria**

- Admin can see a list of all profiles
- Admin can scroll through entire list of profiles
- Admin can view full profile details
- Admin sees updated list if profiles are removed


### US 03.06.01 — Browse Images

**Completion Criteria**

- Admin can browse through all uploaded images
- Admin can identify the associated events from images
- Admin can remove images
- Admin can see if image was successfully removed


### US 03.07.01 — Remove Organizers

**Completion Criteria**

- Admin can identify the organizers associated with events
- Admin can browse through organizer profiles
- Admin can remove organizers permanently from the database
- Admin can see if organizer was removed successfully


### US 03.08.01 — Review Notification Logs

**Completion Criteria**
- Admin can see a list of all sent notifications
- Admin can see notification details 
- Admin can see who the notification was sent to and who sent it 