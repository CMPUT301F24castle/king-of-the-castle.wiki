[Project Meeting Minutes Document](https://docs.google.com/document/d/1qFGLSSMAFtxMA78vkhSbUVb5F_3G7eRxttm1RLpuS5Q/edit?usp=sharing)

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