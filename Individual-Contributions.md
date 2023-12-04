This is a (very rough) log of individual contributions for each project part, by deliverable.

## Members
Name | CCID | Github
--- | --- | ---
Aron Gu | agu1 | arongu321
Castor Shem | nshem | castorway
Kevin Huang | xuyang4 | Kevin-was-here
Rose Nguyen | nlnguyen | nlhn
Patrick Harvey | psharvey | PatchyH
Zachary Schmidt | zschmidt | ZacharySchmidt0

## Part 2 - Preparation

1. [Product Backlog](https://github.com/orgs/CMPUT301F23T05/projects/5)
    * Aron set up the Github kanban board for the user stories.
    * All members contributed; we divided up the user stories by person to determine risk levels and story points, reviewed and discussed them all as a group, and then each added our assigned user stories to the backlog. We also collaboratively determined which user stories should be finished by the half-way point.
    * Patrick added the Acceptance Criteria for each user story.
2. [User Interface Mockups and Storyboard Sequences](https://github.com/CMPUT301F23T05/Omninventory/wiki/User-Storyboard-and-Interface-Mockups)
    * All members contributed to the UI mockups and screen descriptions.
    * Castor, Patrick, Kevin, and Rose worked on the storyboard sequences.
3. [Object-Oriented Analysis](https://github.com/CMPUT301F23T05/Omninventory/wiki/CRC-Cards)
    * Zachary, Aron, and Kevin worked on the CRC cards.
4. Tool Use
    * All members contributed to the Product Backlog on Github.
    * Castor generally organized/updated the project wiki.

## Part 3 - Half-way Checkpoint

1. Addressing Feedback
    * Castor updated the storyboard sequences to show more detail and flows for sorting and filtering.
2. [Codebase](https://github.com/CMPUT301F23T05/Omninventory/tree/main/Project)
    * We all contributed to the code of the app. Our individual breakdown of user stories and responsibilities is shown on our [Sprint Planning](https://github.com/CMPUT301F23T05/Omninventory/wiki/Sprint-Planning) page. As a more general description:
        * Aron did the functionality for selecting one or multiple items, deleting items, and calculating estimated value on the home screen.
        * Castor did the functionality for adding an item, editing an item, viewing item details, and displaying items in the home screen list, as well as (most) database functionality related to InventoryItems.
        * Kevin did all of the app test cases, and did a lot of work merging and integrating code from different people's branches together onto our `develop` branch.
        * Patrick did the tagging system; adding new tags, adding tags to an item, and modifying tags of an item.
        * Rose handled the initial Firestore setup and the Login and Signup functionality, as well as database functionality related to Users and other database-related work.
        * Zachary did the sorting and filtering system; sorting by all fields, filtering by all relevant fields, and updating the list on the home screen with the results.
3. [Code Documentation](https://github.com/CMPUT301F23T05/Omninventory/tree/main/doc/javadoc)
    * We all documented our code as we wrote it and added Javadoc function headers. Castor added Javadocs for functions not yet documented before the deadline.
4. [Test Cases](https://github.com/CMPUT301F23T05/Omninventory/tree/main/Project/app/src/androidTest/java/com/example/omninventory)
    * Kevin wrote all of the test cases for the app.
5. [Object-Oriented Design](https://github.com/CMPUT301F23T05/Omninventory/wiki/Part-3-%E2%80%90-UML-Diagram)
    * Aron did most of the UML diagram. Patrick added the parts relevant to the tagging system.
6. [Product Backlog](https://github.com/orgs/CMPUT301F23T05/projects/5)
    * All members kept track of tasks using the Backlog and by assigning ourselves to the Issues we were working on.
7. [UI Mockups & Storyboard Sequences](https://github.com/CMPUT301F23T05/Omninventory/wiki/Part-3-%E2%80%90-User-Storyboard-and-Interface-Mockups)
    * Castor updated the storyboard sequences to show more detail and flows for sorting and filtering.
8. Sprint Planning and Reviews
    * Generally, Castor kept track of sprint planning and meeting notes.
9. Demonstration
    * All members presented some part of the project during demonstration and contributed to planning.
10. Tool Use
    * All members consistently used Github to manage code.
    * All members followed our system for collaborating on Github; we worked on individual branches (denoted by our names) and made pull requests with working code to `develop`. Before the deadline we pushed the final working project from `develop` to `halfway_point`.

## Part 4 - Final Checkpoint

1. Addressing Feedback
    * Kevin added unit tests in response to feedback from Part 3.
2. [Codebase](https://github.com/CMPUT301F23T05/Omninventory/tree/main/Project)
    * We all contributed to the code of the app. Our individual breakdown of user stories and responsibilities is shown on our [Sprint Planning](https://github.com/CMPUT301F23T05/Omninventory/wiki/Sprint-Planning) page. As a more general description:
        * Aron implemented the barcode scanning and barcode database lookup functionality.
        * Castor implemented adding/uploading/displaying images, and did some UI improvements (dark mode).
        * Kevin wrote all of the app test cases.
        * Patrick implemented sorting/filtering by tags.
        * Rose implemented user profiles.
        * Zachary implemented the serial number scanning functionality.
3. [Code Documentation](https://github.com/CMPUT301F23T05/Omninventory/tree/main/doc/javadoc)
    * We all documented our code as we wrote it and added Javadoc function headers.
4. [Test Cases](https://github.com/CMPUT301F23T05/Omninventory/tree/main/Project/app/src/androidTest/java/com/example/omninventory)
    * Kevin updated our UI tests extensively, and added unit tests in response to feedback from Part 3.
5. [Object-Oriented Design](https://github.com/CMPUT301F23T05/Omninventory/wiki/Part-4-%E2%80%90-UML-Diagram)
    * Aron updated our UML diagram with new classes added since Part 3.
6. [Product Backlog](https://github.com/orgs/CMPUT301F23T05/projects/5)
    * All members kept track of tasks using the Backlog and by assigning ourselves to the Issues we were working on.
7. [UI Mockups & Storyboard Sequences](https://github.com/CMPUT301F23T05/Omninventory/wiki/Part-3-%E2%80%90-User-Storyboard-and-Interface-Mockups)
    * Rose updated our UI mockups and storyboard sequences to match our current UI.
8. Sprint Planning and Reviews
    * Generally, Castor kept track of sprint planning and meeting notes.
9. Demonstration
    * At the time of submitting this project, we have not yet done the demonstration; we intend to have all members present some part of the project during demonstration.
10. Tool Use
    * All members consistently used Github to manage code.
    * All members followed our system for collaborating on Github; we worked on individual branches (denoted by our names) and made pull requests with working code to `dev`. Before the deadline we pushed the final working project from `dev` to `main`.