# RentHub Connect Development Plan
**Revised: 29 Sep 2024**

## Statement of Work
The project will produce a web application for apartment management that allows users to book rooms, submit rent payments, and communicate with administrators. The application will be written in Python and runnable on Windows, Linux, or MacOS hosts containing the required software.

## Development Process
Development will use an iterative process. Each iteration has a length of one week starting on Monday and ending on Sunday.

## Project Documents
Project documents and technical documents are stored in the project [wiki](https://github.com/Pong50887/RentHub-Connect/wiki) on GitHub.
Project documents include:
* [Project Plan](https://github.com/Pong50887/RentHub-Connect/wiki/Project-Development-Plan)
* [Requirements](https://github.com/Pong50887/RentHub-Connect/wiki/Requirements)
* [Vision and Scope Statement](https://docs.google.com/document/d/1Wsx3GNd7tnee5MSvxD7LutaDATKzdYSilZCzCAl7u4g)
* Iteration Plan for each iteration
* Additional documentation will be added later.

Tasks and other work for each iteration are recorded in a GitHub Project attached to the repository. The GitHub Project contains a Task Board for each iteration.
The GitHub issue tracker is used to record defects and other issues.
## Workflow
Each iteration starts on Monday and ends on Sunday.
* At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and updated.
* A goal for the iteration and at least one milestone are defined and written in the Iteration Plan.
* Major work for the iteration is defined and recorded in the Iteration Plan.
* The application design is reviewed and revised (if needed) for new features to be added.
* The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
* Tasks are defined and written in the Project Backlog on GitHub.
* A GitHub Task Board for this iteration is created to track work in this iteration.
* GitHub Flow is used to manage code.
  - For each iteration, a new branch is created from main, and work is committed to that branch.
  - At the end of the iteration, after the work is tested, a Pull Request is opened to initiate a final review.
  - When the work is satisfactory, the branch is merged into main, and the Pull Request is closed. 
* Defects and other issues are recorded in a GitHub Issue Tracker.

## Technology and Tools
* The application is written in Python using the Django web framework.
* GitHub Wiki for project documents.
* GitHub Project for backlog, task planning, and iteration task boards.
* PyCharm and VSCode are used as IDEs for coding and running tests.
* Discord application for communication with the teammates.

## Timeline
|Week|Major Work and Features|
|:---------:|-------------------------|
|1|Implement basic navigation buttons.|
||Implement room booking functionality.|
||Implement the admin management feature for room oversight.|
|2|Create a method for generating QR codes for payment.|
||Allow users to submit receipts for rent payments.|
||Create a Notification Center system.|
||Implement Announcement feature.|
||Improve user interface for better navigation.|
|3|Integrate feedback and complaint management into the system.|
||Allow renters to see their maintenance fees.|
||Update the Rental and Transaction models to support the new features.||
|4|Allow renters to select rent date.|
||Create data fixtures for initial user credentials and room data.|
||Review, document, and clean up all code.|
|5|Create a dashboard summarizing rental payments and income for property owners.|
||Add a room list showing current rental status for property owners.|
||Enable users to make monthly rental payments.|
|6|Display room details, including size, amenities, and additional images.|
||Implement renter authentication requiring citizen ID and phone number.|
||Show the QR code account owner’s name for transparency.|
||Add filters and extra details to the dashboard.|
||Include a property location feature in the footer.|
|7|Fix all reported bugs from prior iterations.|
||Final testing and deployment of the application.|

## Milestones
|Iteration|Milestone|
|:---------:|-------------------------|
|1|The application allows users to book rooms and also allows admin to manage the room.
|2|The QR code payment system is implemented, and admin management features are functional.  
||Allow users to submit rent receipts.|
||Users can receive notifications.|
||Announcement can be created and displayed on home page.|
|3|The feedback and complaint management system is integrated and operational.|
||Payment history now displays detailed transaction information.|
|4|The application runs on platforms meeting the software requirements, with initial data available for user setup.|
|5|The property owners' dashboard is developed.|
||Show room overview for property owners.|
|6|Room listings include size, amenities, location, and images.|
||Renter registration requires citizen ID and phone number with validation.|
||QR codes show the account owner’s name.|
||Dashboard filters display detailed rental status and payments.|
||Footer includes a location map for easier navigation.|
|7|The application is fully functional and deployed to the hosting platform.|
||Major bugs from previous iterations are resolved.|





