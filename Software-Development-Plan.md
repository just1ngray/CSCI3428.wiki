# Scope
This document is intended to provide a specific and actionable plan to develop a simplified and simulated email system for Autism NS. This application is developed in association with CSCI3428 (Software Engineering) at Saint Mary's University.  
<br />
**By:** Bivash Pandey, Jay Patel, Justin Gray, Nicholas Morash, Nikhil Bhardwaj, and Tiffany Conrad.

#### In this Document:
1. [Scope](#scope)
2. [Project Schedule](#project-schedule)
3. [Team Organization](#team-organization)
4. [Proposed Standards, Procedures, Techniques, and Tools](#proposed-standards-procedures-techniques-and-tools)
5. [Documentation Plan](#documentation-plan)
6. [Risk Management Plan](#risk-management-plan)

# Project Schedule
![Gantt Chart](https://user-images.githubusercontent.com/61528769/95014313-6481a100-061c-11eb-92f8-c3669cec380a.PNG)

All group members will collaborate in creating each of these tasks unless otherwise specified.

#### 1. Status reports (Justin & Tiffany only)
* The operational state of the software
* The URL of the software
* The software username and password
* The new features implemented with very brief descriptions
* The new features not yet implemented with very brief descriptions
* On the deadlines mentioned in the chart, the group leader will be submitting a status report of the project.

#### 2. Software Development Plan
* The team will have the Software Development Plan ready by 3rd Oct with 2 days of slack time.
* Nicholas to convert SDP Wiki Article to LaTeX format.
* Tiffany to create Team Organization Diagram.
* Jay, Bivash, Nikhil to create Gantt Chart.
* Justin to delegate tasks, clean-up the file, and proof-reading.
* All group members will collaborate on Risk Management Plan.

#### 3. Top-Level Design Document  
* Group to get a Top-Level Design Document, ready on 26th Oct with 2 days of slack time.

#### 4. Prototypes 1 to 4
* Prototype 1 of the project will be ready to present on 30th Sep. Exactly the same code from Mobile App Development.
* Prototype 2 of the project to be submitted on 5th Oct with 2 days of slack time. Add a checklist (to Mobile App Development System) before sending an email instead of a single clickable message.
* Prototype 3 to be completed on 18th Oct with 2 days of slack time.
* Prototype 4 to be completed on 28th Oct with 2 days of slack time.
* Nicholas will lead front-end development.
* Justin will lead back-end development.
* Tiffany to monitor group members and ensure everyone is on-time and understanding the code.
* Bivash, Jay, and Nikhil to assist in general development tasks, quality assurance, and periodic testing.

#### 5. Software Requirements Specifications
* Software Requirements Specifications should be ready on 14th Nov with 2 days of slack time.
* Requirements should be uniquely identifiable as a three-digit number. Once the unique ID is set, this will not be changed.
* Similar requirements should be grouped together (but not necessarily having neighbouring IDS).
* Requirements should be unambiguous. Convert pronouns to names, and adverbs into quantifiers.
* Requirements should be referred to by ID, not by name.
* Technical implementation shouldn't be a part of a requirement.

#### 6. Software Validation Test Procedure 
* Software Validation Test Procedure to be done on 14th Nov with 2 days of slack time.

#### 7. Software test results 
* Software test results on 6th Dec with 3 days of slack time.

#### 8. Installation and Maintenance Manual  
* Installation and Maintenance Manual 5th Dec with 3 days of slack time.
* Written as Wiki Article on GitHub repo.
* Convert to LaTeX.

#### 9. Documented, tested, and installed software 
* Documented, tested, and installed software to be completed by the 6th of Dec with 3 days of slack time.

#### 10. Public and private reflective summary 
* Due on 9th Dec.
* All group members to keep a private journal of non-technical progress. (Not submitted)
* All group members to individually submit a public reflective summary by 9th Dec.



# Team Organization
![Team Organization Diagram](https://user-images.githubusercontent.com/71397219/94944365-8ad5fe00-04af-11eb-9b01-0d8d9395d99e.png)


# Proposed Standards, Procedures, Techniques, and Tools
#### Waterfall/Prototyping Development Cycle
* Development of the application will be planned ahead of time.
* The development plan should include specific and actionable steps.
* All of the following processes should be followed: requirements analysis, system design, software design, software implementation, unit testing, integration testing, system testing, acceptance testing, and finally operation and maintenance.
* Periodically meet with Autism NS to show a partially developed prototype of the application.

#### Testing
* Automated testing will be written and performed in Python.
* Manual testing should be used before every pull request.

#### Code Branching
* `master` branch will contain the most up-to-date and _working_ version of the application
* `development` branch will contain the next version of our application
* `master` and `development` branches cannot be pushed directly. Any commits must first: be made to a separate branch, then pull requested. Pull requests to these protected branches must be code reviewed by at least `1` other contributor. Do not approve a pull request without a detailed code-review.
* Branches shouldn't be multi-purpose. A branch dedicated to fixing issues should not implement a new feature. A branch dedicated to a new feature shouldn't change the behaviour of other features. Instead, create multiple branches and pull-request them individually.

#### HTTP Endpoint Documentation
* All HTTP endpoints will be prefixed with `/api` to avoid confusion with serving standard pages.
* All endpoints will be documented thoroughly in a Wiki page called `API Documentation`.
* In-code documentation should link to the proper Wiki section.

#### HTTP Route Organization
* Similar endpoints should be organized in the same file.
* These files should be in a folder under root named `routes`.

#### Back-end Development Stack
Entirely lowercased names are available as npm packages ([npmjs.com](https://npmjs.com)).
* `NodeJS` will manage all server operations.
* `MongoDB` will be our database management system.
* `express` will help `NodeJS` serve HTTP requests.
* `mongoose` will be used to interface NodeJS with `MongoDB`.
* `bcrypt` will be used to securely hash passwords before they're stored in `MongoDB`.
* `jsonwebtoken` will be used for authorizing clients who have already logged in, without requiring a password each time.

#### Front-end Development Stack
* `ReactJS` will be our JavaScript framework to develop a dynamic application.
* `Redux` will help `ReactJS` manage application-wide session-level.
* `React-Router-Dom` will allow our single page application to route over multiple URL paths.

# Documentation Plan
* Software Development Plan
* Software Requirements Specification
* Top Level Design Document
* Software Validation Test Procedure
* Installation and Maintenance Manual
* Documented Source Code
* Automated tests using Python
* Wiki article on GitHub to document the HTTP endpoints of our application

# Risk Management Plan
The top 10 risks by probability. Each risk has:
1. Name of the risk
2. Estimated probability (and rationale)
3. Impact on the project if the risk occurs, plus a scale of significance (i.e. catastrophic)
4. Mitigation strategies: each strategy should describe if it helps decrease probability or impact

The severity of each risk is measured using these keywords: _Catastrophic_, _Severe_, _Substantial_, _Moderate_, _Minor_

#### Overdeveloped Software
2. Autism NS wants this software to be like Outlook email, but more simple. We may have to remove (requested and/or non-requested) features from the application to improve simplicity. _(Probability: 80%)_
3. Wasted development time on the features, significant time to properly remove the feature from the application. _(Significance: Minor)_
4. * During meetings, clarify exactly how each feature should be simplified and implemented. _(Probability mitigation)_
   * Code reviews should test any new components before merging to ensure they're easy to use. _(Probability mitigation)_
   * The application should be developed in different clear-cut sections such that it's easy to remove one section without affecting another. _(Impact mitigation)_

#### Linear Development Delays
2. Meeting deadlines can be difficult. Especially when they're artificially created by yourself or other group-members. Sometimes, one piece of the application will need to be finished before another can get started; causing a group-member to wait for another. _(Probability: 95%)_
3. Group-members may become frustrated at each other, and contributors closer to the deadline will have less time to complete their tasks. _(Significance: Severe)_
4. * Group-members working on a linear task can coordinate their development using the same mock-data such that each contributor will either use or generate this data given a specific input. _(Probability and Impact mitigation)_
   * Early deadlines (slack time) should be set starting for linear tasks. _(Probability mitigation)_
   * Contributors will ask for help and/or notify others when they're running behind schedule. The designated monitor may also check-in on their development progress. _(Impact mitigation)_

#### Poor Management of Human Resources
2. Group members may have completed their tasks and be idle. At the same time others have not completed their tasks or are falling behind. _(Probability: 90%)_
3. Wasted time waiting for other members to catch up. Lost development time from idle group members. _(Significance: Minor)_
4. * Components of code should be weighed in cost (time), as well as difficulty to ensure tasks are fairly distributed. _(Probability mitigation)_
   * Tasks should be distributed while keeping the strengths of each group member in mind. _(Probability mitigation)_
   * Idle group members should take it upon themselves to reach out to help mitigate time loss. _(Impact mitigation)_

#### Loss of Group Members
2. A member of the group may become ill, or unable to work on the project due to external factors for an indeterminate amount of time. _(Probability: 30%)_
3. Delays in entire timeline of project, due to redistribution of tasks and more work per group member. _(Significance: Severe)_
4. * Ensure all components of code, in progress or otherwise are saved in a place accessible by all group members _(Impact mitigation)_
   * Professional communication practices like comments in code as well as frequent reporting of progress will make the transfer of work easier. _(Impact mitigation)_
   * Any critical components of the software should be understood by all group members, and completed as early as possible. _(Impact mitigation)_

#### Inefficiencies related to Online Collaboration
2. Some members might have difficulty while working entirely online. _(Probability: 70%)_
3. Missed deadlines and confusion over the responsibility of tasks. _(Significance: Severe)_
4. * Assign someone in the group to be a monitor to make sure that every group members are on track _(Probability mitigation)_

#### Over-distribution of Code Base
2. Merging code from different branches may cause obvious conflicts as well as introducing serious bugs. Some developers are new to GitHub, and therefore may mistakingly modify irrelevant files in a merge. _(Probablity: 70%)_
3. Time delays caused by fixing the conflicts and testing for additional bugs. _(Significance: Moderate)_
4. * Components of project should be split so that each group member can work on their own issue/task. _(Probability mitigation)_
   * Good communication between group members can greatly reduce issues like this from occurring. _(Probability mitigation)_
   * Code reviews will be required by any contributor before the merge can be approved. This helps prevent introducing conflicts and unchecked bugs. _(Impact mitigation)_
   
#### Malfunctioning or Damaged Hardware
2. Group members may be using older technology to complete their tasks. Older hardware is more likely to fail. _(Probability: 20%)_
3. A failing hard drive could mean lost information. Failing hardware could also lead to an inability to complete tasks. _(Significance: Severe)_
4. * Ensure all code is backed up at all times on GitHub. _(Impact mitigation)_
   * Ensure each group member has backup technology. _(Probability mitigation)_

#### Unknown Objectives
2. Group members may not understand certain parts of the software, or may not be sure of what is expected of them _(Probability: 50%)_
3. Due to breakdowns in communication, group members may lose sight of their tasks. This could cause a loss in morale, development time, and less effort for the tasks. _(Significance: Minor)_
4. * Encourage members to ask as many questions as needed. _(Probability mitigation)_
   * Produce adequate explanations during the entirety of the project. _(Probability mitigation)_
   * Ensure the monitor understands each part of the project thoroughly so if an issue occurs, they can provide adequate explanations for struggling group members. _(Impact mitigation)_

#### Inadequate Risk Management
2. As we have a limited number of risks in our Risk Management Plan, there will always be risks that are not clearly explored. _(Probability: 20%)_
3. Depending on the exact risk, the impact can vary substantially. A bad weather system could knock-out power for a week and prevent any development _(Significance: Significant)_, or Autism NS may temporarily close for indeterminate reasons _(Significance: Moderate)_. We must invest time to think about impact mitigations and plans to solve the situation on the spot. _(Significance: Minor-Catastrophic)_
4. * Be ahead in development time so that we can focus on unplanned risks. _(Impact mitigation)_

#### Unclear Requirements
2. Since the requirements of this project are not posted ahead of time, they must be communicated verbally during our meetings with Autism NS. Sometimes clients don't know what they want, or have difficulties describing the system programmatically. _(Probability 50%)_
3. Autism NS representatives may become frustrated that their requirements are not being implemented properly. _(Significance: Catastrophic)_. And we may have to re-do pieces of the application. _(Significance: Moderate)_.
4. * Schedule frequent meetings so there is enough time to convey all the software requirements. _(Probability mitigation)_
   * During meetings, ask enough relevant questions to fully describe a requirement in detail. _(Probability mitigation)_
   * At the end of each meeting, summarize the requirements so it's clear what will be done. _(Impact mitigation)_