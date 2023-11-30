# Meeting Log

A log of group meetings, any meeting minutes, and progress updates.

## 2023-10-07 (Team Work Session)

* Collaboratively determined risk levels and story points for each user story given in project specifications.
  * Split up user stories to assign risk levels and story points individually, then went over them as a group to discuss.
* Added user stories as Github Issues with descriptions and risk level/story point labels to project board.
* Created template for the Storyboard and UI Mockups on Figma.
* Created template for the CRC Cards in the Github Wiki.

## 2023-10-11 (Lab Stand-Up Meeting)

* Went over progess, project backlog, and wiki pages
* We need to indicate which user stories we want to complete for Part 3 (halfway point) and which for Part 4 (completion point) in the backlog; can be done with another tag
* For each deliverable, note who did what (could be on Home page with milestones)
* No rigid guideline for mockups, we can update them based on feedback and practicality later
* TAs may look at Github insights for contributions, also group member feedback later on

## 2023-10-14 (Team Work Session)
* Continued work on UI diagrams. Generally, worked on diagrams for adding an item, editing and viewing an item, photo-related functionality, filters, tags, user profile, authentication, etc.

## 2023-10-15 (Team Work Session)
* Continued work on UI diagrams, finished screen descriptions, and started on CRC cards.

## 2023-10-18 (Lab Stand-Up Meeting)
* We need to add more info to each user story; similar to Acceptance Criteria in example but doesn't need to be as detailed
* The halfway checkpoints we added are good
* For the UI diagram, our 'Edit Item' flow is okay. Saying 'this is similar to Edit Item, see that flow' for Add Item is okay. Not showing every different thing you can filter by in the 'Filter' flow is okay.

## 2023-10-25 (Lab Stand-Up Meeting)
* TA will give us feedback, need to update our deliverables from Part 2
* For Part 3 should have half-complete code, docs, UML from CRC cards
* 2 types of tests; intents & unit tests
* Project demo will happen after reading week

## 2023-11-01 (Lab Stand-Up Meeting)
* Progress:
  * UI for homepage
  * Skeletal list/item functionality, can view details of an item
  * Started setting up Firebase connectivity
  * Started writing test cases
* Next steps: 
  * functional app that implements half the user stories, and tests
  * UML class diagram (associations, multiplicities); include in wiki
  * For users: have distinct users with their own inventories, need login/signup
* Weekly sprint planning:
  * Castor: 01.02.01, 02.01.01 (next week: 01.01.01 01.03.01)
  * Patrick: 03.01.01, 03.02.01 (next week: 03.03.01)
  * Aron: 02.02.01 (next week: 01.04.01, 02.03.01, UML Class Diagrams)
  * Kevin & Zachary: 02.04.01, 02.05.01, Test Cases (next week: 02.06.01, 02.07.01, Test Cases)
  * Rose: Connect Project to Firebase Database (next week: 06.01.01)

## 2023-11-08 (Lab Stand-Up Meeting)
* Need to update UI storyboards in response to TA feedback
* In demo:
  * show realistic data inputs
  * every member should show something in demo
* Need test cases (both types) with realistic data
* UML: just comment on major classes. need to add multiplicities
* Clarifying questions:
  * Name and description sort are lexicographical
  * Would be better to be able to filter by multiple fields, but not strictly necessary
  * For Javadocs, just @author tag is fine
  * For sort by tags, also lexicographical
  * Our tag ordering system is fine

## 2023-11-22 (Demo Planning Meeting)
* Went over the app and our different sections
* Created a demo plan and did a test run

## 2023-11-22 (Lab Demo)
* Sprint planning:
  * Patrick - continuing tags, delete tags functionality (not a user story but seems necessary), fixing bugs
  * Castor - helping with profile, making sure dark mode works, photos stuff
  * Zachary - barcode scanning
  * Rose - profile
  * Kevin - continuing test cases
* Feedback within this week/next weekend
* Deadline for next part is Dec 4

## 2023-11-29 (Lab Stand-Up Meeting)
* Not much progress
* Questions:
  * For barcode and serial number scanning, can the user scan the barcode/serial code by opening the android phone camera and detecting the barcode/serial number?
  * Do we demo on an emulator or actual phone?
  * When can we see feedback for Part 3? (Specifically UML diagram, code quality)
* Feedback
  * Issue with UI diagrams; sorted out
  * Unit tests; need to add some tests in the 'unit test' folder, need to implement tests of internal app functionality without UI
  * Will send us feedback once all is in
* Scanning barcode: should be able to directly scan using phone camera
* Get barcode, don't need to do lookup (but it would be cool). Should autofill serial number; don't need to worry about description lookup across different sites.
  * TA will discuss this with other TAs and confirm.
* Next week, presentation/demo; make sure you have a script, data prepared in Firestore, etc.
  * Don't need to run tests during presentation.
  * Don't need to show registration/signup, just login.
* For demo, using a phone is better, but can also use emulator
  * Mirror phone to laptop screen in Android Studio
* Ensure code consistent with UML and storyboard
* Can go test screenshare before demo, room typically open