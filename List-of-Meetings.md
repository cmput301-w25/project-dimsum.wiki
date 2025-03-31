Welcome to the meetings page! Here you will find a list of all our recorded team meetings:

### Jan 29th 2025: 
This was our first ever team meeting! We were introduced to our guiding TA and we established means of communication with him. From there, we went over the timeline of the project, the workload and expectations we set for oureslves and wanted to meet. Additionally, we were given helpful advice on how to pace ourselves through the project, and what to expect as we progressed further in the semester. As this was our first meeting, we didn't have any work to report, and we concluded the meeting.

### Feb 5th 2025: 
We were introduced to the project and given a list of requirements. Our TA went over each requirement with us, and set the standards we were to meet at this point for each of them. He gave us assistance in the order we should do each step, and gave us a bit more information on how to complete them well. He also told us to manage our time well given that we also have other classes that are important, and to be mindful of how much time we can commmit. Finally, we went briefly over the wow-factor in our app. We had a brief discusssion, describing a luck-based roll system with an implemented currency.

### Feb 12th 2025: 
Went over project requirements and how much we had progressed since last week's meeting. We had completed CRC cards, converted the project backlog and a rough UI Diagram. We then went and clarified further requirements and improvements we could make to our current implementations of the Project Part 2 Requirements.

### Feb 13th 2025:
Went over UI in Figma, made extensive progress in design. Priority is to create UI and XML files first before pursuing backend user story related tasks
format is: _work completed/work to be done:_

#johanns: completed product backlog with help from savio and worked on Figma, on personal profile view / xml files related to figma

#savio: UI mockup w/ Harshit's help. Within the storyboard I did Map, Logout, Mood history, and edited some of the pages where I added buttons so I can connect them to eachother/ create some of the xml files

#harshit: did crc cards and ui specifically the login and register pages and mapping the storyboard / create some xml files

#kaelli: created the whole home page, profile discovery, search bar flows in figma / I will make some xml files 

#bhavya: Login/register flow, mailbox, some user profile icons, colour scheme, logo,  splash screen, login screen, profile login / will do xml files 

#chloe: Add/Edit mood flow, add profile pic, filters/sorting in feed, search/view/request to follow user flows in UI mockup. / will start some xml files this week

### Feb 26th 2025:

Reviewed project part 2 requirements, noted some members couldn't do as much work this week because of other class commitments 

#johanns: worked with savio to turn the add-activity fragment into activity so it can work on every activity/ will do 2.02 and 2.03

#savio: finished 1.01,03,04,05,06 

#bhavya: started working on creating list in mood history, automatically sorting moods in reverse chronological order and creating a method to filter list with specific moods

#chloe helped implement 3.01 and created UserProfileActivity. Started some Follow/Following functionality including XML files and FirestoreHelper methods to store MoodEvents and following/followers

### March 5th 2025:

#bhavya: Completed creating list in mood history, automatically sorting moods in reverse chronological order and creating a method to filter list with specific moods

#Chloe: input validation through fire store for login, personal mood history.

### March 10th 2025:

#bhavya: Updated UI mockup to add screenshots from the app for all the features implemented so far. Added testing for creating list in mood history, automatically sorting moods in reverse chronological order and creating a method to filter list with specific moods. Made an app guideline. Updated setup instructions and key features.

#kallie: Implemented controller classes with integration tests. Cleaned up code by refactoring SocialSetting and Mood into enums, adding custom exceptions and constants. Add UserSession to handle storing the state of the User session in SharedPreferences. Change MoodEvents to use one timestamp value to make it easier to parse Firebase documents into MoodEvent objects, as well as store MoodEvents in UTC. Use controller classes in activities.

#Harshit: Implemented filtering in mood history by week and word with integration tests. Added the moodevent view the entire moodevent. Added partial string matching with Levenshtein distance to account for user typing mistakes. Added Xmls for filtering the mood. Fixed bugs with new database implementations. 

#Chloe: Implemented UI tests and did UML diagram. Changed some toasts to snack bars to make testing easier. Added comments to explain classes.

#Johanns: implemented photo storage integration in firebase, added UI test with photos with Savio in addmoodtest. Fixed related bugs.

#Savio: Implemented tests for MoodHistory and fixed up AddMood bugs. Helped with photo tests. Fixed a couple bugs in moodhistory.

### March 12th 2025: 

#bhavya: Started working on the task to view as a list the 3 most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first).

#Johanns: Started work on offline syncing.

#kallie: Started working on adding the map functionality.

#Savio: Started working on level system for wow factor. And started work on offline syncing

#Chloe: Implemented ability to search users and view other users pages. Created following, followers, and follow requests functionality, and added more tests for firebase operations in regards to searching/following users. 

### March 19th 2025: 
#Savio: Added offline syncing functionality with Edit and Delete functions

#Johanns:Added offline syncing functionality with Add function. Strated working on level system with Savio.

#bhavya: Fixed a major bug that doesn't let users edit and delete mood events, this was important to finish the development of offline functionality. Started working on the task to filter my mood following list to show only mood events with a particular emotional state.

#kallie: added the ability to view user’s own events, click on them to show mood event details.

#Chloe: Created Logo and started working on UI. Added commenting functionality to all mood events.

### March 26th 2025:

#Johanns: Spruced up offline syncing with toast messages. Still have to work around bug with offline changes displaying properly on UI after reconncting

#bhavya: Finished working on the task to view as a list the 3 most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first). Finished working on the task to filter my mood following list to show only mood events with a particular emotional state.

#kallie: added the ability to view other users mood events, and filter mood events in the map.

# Chloe: implemented Public/Private mood events and fixed get3mostrecentMoodEvents to only show public events from following. 

### March 30th 2025:

#Johanns: Added XP attainement through mood posting. Redesigned entire UI of app with new font and Icons for nav bar. Added sync button to load changes from offline to online seamlessely 

#Savio: Added a level system and pfp change based on level but haven't added a way to get exp yet.

### March 31st 2025:

#bhavya: Updated UI mockup to add screenshots from the app for all the features implemented so far. Added mock users. Updated app guide, key features and setup instructions.

#kallie: finalized the map by adding the ability to filter mood events within 5 km. Fixed a bug where the map would not center when location permissions are not already allowed. Added a new mood event details fragment to view other users mood event details without the edit and delete options.

#Savio: Added wow factor tests and also fixed MoodHistory tests to match the current UI as it wasn't working anymore

#Chloe: Small UI details. Fixed commenting UI bug. Organized source code in to more packages. Added tests for commenting functionality. updated UML diagram.
