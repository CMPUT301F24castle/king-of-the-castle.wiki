### Project Part 2 Planning \- October 8, 2024

Present: Albert, Marko, Tiandra, Diya, Jenna  
Regrets: Angela

#### Status Updates

* Backlog mostly done, just need to assign group members to each user story

#### Assigning Part 2

* Product Backlog  
  * Assigned  
    * Jenna  
  * Notes  
    * Need to figure out what is done by halfway through  
* UI Mockups  
  * Assigned  
    * Marko  
    * Tiandra  
  * Notes  
    * Program to use?  
      * Figma? Canva?  
* Storyboard Sequences  
  * Assigned  
    * Albert  
  * Notes  
    *   
* CRC Cards  
  * Assigned  
    * Angela  
    * Diya  
  * Notes  
    * Program to use?  
      * Drawings, Draw.io?

#### Assigning User Stories (Preliminary)

* Notes  
  * \~ 2 people per story depending on size and risk level

#### General Information/Announcements

* **NEVER work directly on the main branch on your local machine**  
  * Always work on a branch, and then create a pull request when you have completed your code  
* When working on a user story, create a new branch for it using specified format  
  * Discuss formatting of branch names for clarity  
  * initials/US-UserStoryNumber  
  * Eg. jk/US-01.01.01  
* Implementing an efficient system for merging to main  
  * There are bound to be merge conflicts, better to handle these on your local before pushing to main  
  * How many people need to check the code before merging to main?  
  * 1 scrutinizing code, 1 simple look-through  
* QRcode library stuff  
  * ZXing (Zebra Crossing)  
* Classes  
  * Event  
  * Event List  
  * User abstract  
  * Admin extends User  
  * Entrant extends User  
  * Organizer extends User  
  * Lotto interface  
  * Facilities  
  * Entrant list  
  * Lotto/Wait list  
  * Notification  
  * Invitation

#### Clarifications

* How would we go about signing up on behalf of another person?  
  * Discussion forum  
* Do we know the person by device ID, profile info, or both?  
  * Device id  
* How would you sign up 2 different people?  
  * DF  
* How are photos determined when a photo isn’t added (01.03.03)?  
  * Firebase, profile picture field  
  * Letter of name  
* What do we do for the home screen?  
  * Two separate screens if a user has signed up vs. hasn’t?  
* Do we have to have all of the user stories assigned by the end of project part 2?  
  * No  
* What happens if we change initial planning/implementation (i.e CRC codes are not up to date) do we need to keep everything up to date?  
  * Revise CRC cards and mockups  
  * Needs to be consistent by the end  
* Should we add a list of events screen for users to find and apply to events  
  * List of events in specific facility  
  * Need to implement geolocation  
* US 02.06.04 As an organizer I want to cancel entrants that did not sign up for the event \- does this mean once the entrant gets chosen by the lotto and they still haven’t decided to accept/decline the organizer can cancel them?  
  * DF  
* Story points as Fibonacci numbers  
  * 1 \= 30 minutes   
  * 2 \= 1 hour  
  * 3 \= 1.5 hours (\~2 hours)  
  * 5 \= 2.5 hours (\~3 hours)  
  * 8 \= 4 hours  
  * 13 \= 6.5 hours (\~7 hours)  
  * 21 \= 10.5 hours (\~11 hours)

### Project Part 3 Planning \- October 17, 2024

Present: Albert, Marko, Tiandra, Jenna, Angela  
Late: Diya

Pairs: Mako & Bert, TiandraAngela  Diya Jenna

#### Status Updates

* Project part 2 finished

#### Assigning Project Part 3

* 1.1.1: As an entrant, I want to join the waiting list for a specific event

* 1.2.1: As an entrant, I want to provide my personal information such as name, email and optional phone number in the app

* 1.5.2: As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event (Sprint 1\)

* 1.5.3: As an entrant I want to be able to decline an invitation when chosen to participate in an event (Sprint 1\)

* **1.6.1: As an entrant I want to view event details within the app by scanning the promotional QR code**

* *1.6.2*: As an entrant I want to be able to be sign up for an event by scanning the QR code

* 1.7.1: As an entrant, I want to be identified by my device, so that I don't have to use a username and password

* **2.1.1: As an organiser I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app** (second week)

* 2.1.3: As an organiser, I want to create and manage my facility profile. (First Week)

* 2.5.2: As an organiser I want to set the system to sample a specified number of attendees to register for the event (lottery class) (sprint 1\)

\---

* 1.1.2: As an entrant, I want to leave the waiting list for a specific event

* *1.4.1: As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery)*

* 1.4.2: As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery)

* 1.5.1: As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up (Sprint 2\)

  * Related in our implementation to 2.5.2

* 2.2.1: As an organiser I want to view the list of entrants who joined my event waiting list

* 2.3.1: As an organiser I want to OPTIONALLY limit the number of entrants who can join my waiting list (second week)

* 2.5.1: As an organiser I want to send a notification to chosen entrants to sign up for events (sprint 1\)

* 2.5.3: As an organiser I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation (Sprint 2\)

* 2.6.4: As an organiser I want to cancel entrants that did not sign up for the event (Sprint 2\)

* 2.7.1: As an organiser I want to send notifications to all entrants on the waiting list (sprint 2\)

* *2.7.2: As an organiser I want to send notifications to all selected entrants (sprint 2\)*

* 2.7.3: As an organiser I want to send a notification to all cancelled entrants (sprint 2\)

### Project Part 3 Meeting Sprint 1 \- October 24, 2024

Present:   
Regrets: 

#### Status Updates

CRC cards

* Update collaborators  
* Each card has its own table

Storyboards

* Missing  
  * Profile pictures generated by username (01.03.03)   
    * done  
  * Need to be labelled  
    * 01.06.01 (done)  
    * 01.07.01 (done)  
* 02.01.02  
  * Storing hash data  
  * Where is it saved  
  * Which action does the saving  
  * Should be stored when creating the event  
  * **Fixed on storyboard**  
* 02.02.02  
  * Need to do mockup to map screen  
  * Need to connect to an API  
    * Maybe google  
    * Disconnect after 301  
  * **Added to storyboard**  
* 03.01.01  
  * Is remote events  
  * **Added to storyboard**  
* Warning of geolocation on invitation screen → Need screen  
* Replace event details screen so that you can see geolocation warning (Need edit to screen)  
  * Also for lottery result (Jenna is completing)  
* Fixed all storyboard changes (I think)

#### Clarifications

* We’re not making branches for different user stories?

#### Important Notes

* NEVER push to the main branch, always work on your own  
* Please do not merge unfinished code to main  
  * The code on the main branch should always be functional, so if your functionality depends on someone else’s code, communicate with them and merge from their branch (idea)  
* ADD JAVADOCS  
* ADD UML  
* ADD TESTS

### Project Part 3 Meeting Sprint 4 \- October 31, 2024

Present: All  
Regrets: 

#### Status Updates

* Everyone working on User Stories, trying to clean up code

#### Issues with Git

* To merge, may have to do git config pull.rebase \= false if having trouble with the fetch head of main branch

#### Adding Javadocs

* Make sure to add for each function that is necessary  
* More thorough, better understanding of what we did in the future

Adding tests

* Can test getters and setters, better to use espresso tests to test that we are going to the correct screens

#### To do

* UML, tests, and Javadocs  
  * Have some tests already, and so far they are passing

### Project Part 3 Meeting Sprint 4 \- October 31, 2024

Present: All  
Regrets: 

#### Status Updates

* Everyone working on User Stories, trying to clean up code

#### Issues with Git

* To merge, may have to do git config pull.rebase \= false if having trouble with the fetch head of main branch

#### Adding Javadocs

* Make sure to add for each function that is necessary  
* More thorough, better understanding of what we did in the future

Adding tests

* Can test getters and setters, better to use espresso tests to test that we are going to the correct screens

#### To do

* UML, tests, and Javadocs  
  * Have some tests already, and so far they are passing

### Project Part 3 Meeting Sprint 5 \- November 7, 2024

Present: All  
Regrets: 

#### Status Updates

* Merging and pulling from lots of different branches  
* Had to use basic data types to work with firebase  
  * Lots of refactoring  
* Backlog in progress updated, and user stories for part 3 assigned  
* UML started

#### ​​To Do

* Rest of UML  
* Adding to storyboard view notifications screen  
* Adding more tests  
* Fine tuning user stories, firebase, etc.

Notes

* [https://developer.android.com/develop/ui/views/notifications/build-notification\#java](https://developer.android.com/develop/ui/views/notifications/build-notification#java)  
* Delete waitlist class  
* Add folder for javadocs 

### Project Part 3 Meeting Sprint 5 \- November 19, 2024

Present: Marko, Albert, Tiandra, Jenna  
Regrets: Diya, Angela

### **Pending User Stories:**

- Fix facility to work the way they want it

#### **Entrant:**

* **1.2.2**: Update information such as name, email, and contact information on my profile.  
* **1.3.1**: Upload a profile picture for a more personalised experience.  
* **1.3.2**: Remove a profile picture if needed.  
* **1.3.3**: Deterministically generate a profile picture from the profile name if no image is uploaded.  
* **1.4.3**: Opt out of receiving notifications from organisers and admin.  
* **1.8.1**: Be warned before joining a waiting list that requires geolocation.

#### **Organiser:**

* **2.1.2**: Store the generated QR code in the database. (done)  
* **2.2.2**: See on a map where entrants joined the event waiting list from.  
* **2.2.3: Enable or disable the geolocation requirement for an event. (done)**  
* **2.4.1**: Upload an event poster to provide visual information to entrants. (done)  
* **2.4.2**: Update an event poster to provide visual information to entrants. (done)  
* **2.6.1**: View a list of all chosen entrants who are invited to apply.  
* **2.6.2**: See a list of all cancelled entrants.  
* **2.6.3**: See a final list of entrants who enrolled for the event.

#### **Admin:**

* **3.1.1**: Remove events. (done)  
* **3.2.1**: Remove profiles.  
* **3.3.1**: Remove images.  
* **3.3.2**: Remove hashed QR code data. (done?)  
* **3.5.1**: Browse profiles.  
* **3.6.1**: Browse images.(done)  
* **3.7.1**: Remove facilities that violate app policy. (done)

- [ ] All users in one list, have isEntrant, isOrganizer and isAdmin field that is true or false  
- [ ] Change user story so all entrants of an event are shown on a map

Project Meeting 7: November 21, 2024

Present: Angela, Marko, Albert, Tiandra, Jenna Diya

Angela:

- Rename user story classes from the user story number to a descriptive name   
- UML diagram:  
  - missing classes and attributes (include all classes and attributes)   
  - Fix formatting of classes (for a return type, it should include the type of the thing it returns, not the variable name)

Tiandra to work on Google Maps

* Get user location and add it to event in database 

Marko finished 3 user stories 

* To change to completed

Diya implemented some notification things

* Also fixing the waitlist on entrant side  
* Fixing phone number entry  
* Angela can help

Jenna to work on image uploads  
Albert fixing facility (fixed) and some constructors (dont know what is meant by this)
