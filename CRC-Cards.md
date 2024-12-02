| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **AdminImageArrayAdapter**          |   Custom adapter for displaying a list of images to administrators. | browseImages                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **BrowseImages**          | Displays images on the screen for admin to scroll through | AdministratorDashboardActivity                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Entrant**          | Stores entrant wait list, accepted list, declined list, and registered list | User                            |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **EntrantListArrayAdapter**          | Displays list of entrants with their information (name, phone number, and location | Entrant, User                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Event**          | Stores event details: title, description, facility location/name, dates, capacity (max number of participants), Barcode, Waitlist of entrants | Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **EventAdminArrayAdapter**          | Shows list of events for admin to browse through | Event                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Facility**          | Stores facility details: name, location, and phone number | Event, Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Lottery**          | Randomly samples x amount of entrants and adds them into a list of selected entrants from the waiting list   | Event, Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **MyFirebaseMessagingService**          | Generates an FCM token for each user who uses the app and sends the token to firebase | Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **notifyCancelledEntrants**          | Sends notifications to all cancelled entrants | EventArrayAdapter, Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **notifyLottery**          | Sends notifications to all entrants on the accepted list | Entrant, EventArrayAdapter                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **notifyLotteryNotificationForResponse**          |  This will send a notification to selected entrants (by lottery system) if they would like to accept or decline their invitation (we are still waiting on their response) | Entrant, EventArrayAdapter                            |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **notifyWaitingListEntrants**          | Sends notifications to all entrants on the wait list | Entrant, EventArrayAdapter                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **User**          | Stores general user details such as: name, email, phone number, id, pfpData | Entrant                             |


| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **LoginScreenActivity**          |   Allows users to log in by providing their basic information   | Entrant                            |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **ProfileActivity**          |   Users can view and edit their personal information | Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **SettingsActivity**          |   Allows users to change geolocation and notification settings | Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **AdminDashboard**          |   Landing page for admin users | User, BrowseEvents, BrowseProfiles, BrowseImages                           |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **BrowseProfiles**          |   Shows Admin users a list of entrants and allows for deletion | AdminDashboard                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **BrowseEvents**          |   Shows Admin users a list of events and allows for deletion | AdminDashboard                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **OrganizerActivity**          |   Landing page for organizer users  | createEvent, manageEvent, manageFacility                            |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **manageFacility**          |   Handles facility creation and editing | organizerActivity                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **manageEvent**          |   view waiting list, accpeted list, declined list, sample entrants, and send notifications | organzierActivity, Lottery                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **createEvent**          |   handles creation of events | organzieractivity                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **EntrantScreen**          |   allows user to scan event QR code, view invitations, and view waiting list  | Entrant                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **editProfile**          |   allows entrants to edit their profile and add a  photo | Entrant, EntrantScreen                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **waitListActivity**          |   Displays wait list and allows entrants to leave event  | EntrantScreen, Entrant                            |


