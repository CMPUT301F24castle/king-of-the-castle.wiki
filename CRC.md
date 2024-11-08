| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Event**          | Stores event details: title, description, facility location/name, dates, capacity (max number of participants), Barcode, Waitlist of entrants | Facilities, Barcode, Organizer, entrantList                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Barcode**        | Generates and stores QR code for events                                                                   | Event (links QR code to event information), eventList                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **eventList**      | Collection/list of Events                                                                                | Event                                                   

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **eventListView (adapter)**  | Updates event list view                                                                                  | eventList                                                      |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **User** (abstract)| Stores user information: name, email, phone, device ID                                                    | Entrant                                                                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Admin**(extends user)   | Be able to remove the following: events, entrants, images, and facilities that violate app policy, Admin key | Event, eventList, Entrant, entrantList, Facilities, User              |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Entrant** (extends User)  |  Be able to add a profile picture                                                           | User, Notification, Event                                                        |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Organizer** (extends User) |  Be able to create a new event + generate QR code, View entrant list                        | Event, Barcode, waitList, Notification                                           |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Lotto** (interface)| Method for selecting entrants from waiting list; Add selected entrants to the final list               | waitList, entrantList                                                |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Facilities**          | Facility details: name, location      | Event   |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **entrantList**    | List of entrants chosen for the event                                                                     | Entrant                                               |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **entrantListView** (adapter) | Updates entrant list view                                                                                 | entrantList                                                                      |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **waitList**       | List of all entrants on the waitlist; Methods to add or remove entrants                                    | Entrant                                                 |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **waitListView**  (adapter)  | Updates waitlist view                                                                                     | waitList                                                                             |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Notification**   | Generates confirmation notification with the event name and status of entrant                             | Invitation                                                                       |

| **Class Name**     | **Responsibilities**                                                                                     | **Collaborators**                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Invitation**     | Content of notification                                                                                   | None                                                                             |
