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

#### Status reports (Justin & Tiffany only)
* The operational state of the software
* The URL of the software
* The software username and password
* The new features implemented with very brief descriptions
* The new features not yet implemented with very brief descriptions
* On the deadlines mentioned in the chart, the group leader will be submitting a status report of the project.

#### Software Development Plan
* The team will have the Software Development Plan ready by 3rd Oct with 2 days of slack time.
* Nicholas to convert SDP Wiki Article to LaTeX format.
* Tiffany to create Team Organization Diagram.
* Jay, Bivash, Nikhil to create Gantt Chart.
* Justin to delegate tasks, clean-up the file, and proof-reading.
* All group members will collaborate on Risk Management Plan.

#### Top-Level Design Document  
* Group to get a Top-Level Design Document, ready on 26th Oct with 2 days of slack time.

#### Prototypes 1 to 4
* Prototype 1 of the project will be ready to present on 30th Sep. Exactly the same code from Mobile App Development.
* Prototype 2 of the project to be submitted on 5th Oct with 2 days of slack time. Add a checklist (to Mobile App Development System) before sending an email instead of a single clickable message.
* Prototype 3 to be completed on 18th Oct with 2 days of slack time.
* Prototype 4 to be completed on 28th Oct with 2 days of slack time.
* Nicholas will lead front-end development.
* Justin will lead back-end development.
* Tiffany to monitor group members and ensure everyone is on-time and understanding the code.
* Bivash, Jay, and Nikhil to assist in general development tasks, quality assurance, and periodic testing.

#### Software Requirements Specifications
* Software Requirements Specifications should be ready on 14th Nov with 2 days of slack time.
* Requirements should be uniquely identifiable as a three-digit number. Once the unique ID is set, this will not be changed.
* Similar requirements should be grouped together (but not necessarily having neighbouring IDS).
* Requirements should be unambiguous. Convert pronouns to names, and adverbs into quantifiers.
* Requirements should be referred to by ID, not by name.
* Technical implementation shouldn't be a part of a requirement.

#### Software Validation Test Procedure 
* Software Validation Test Procedure to be done on 14th Nov with 2 days of slack time.

#### Software test results 
* Software test results on 6th Dec with 3 days of slack time.

#### Installation and Maintenance Manual  
* Installation and Maintenance Manual 5th Dec with 3 days of slack time.
* Written as Wiki Article on GitHub repo.
* Convert to LaTeX.

#### Documented, tested, and installed software 
* Documented, tested, and installed software to be completed by the 6th of Dec with 3 days of slack time.

#### Public and private reflective summary 
* Due on 9th Dec.
* All group members to keep a private journal of non-technical progress. (Not submitted)
* All group members to individually submit a public reflective summary by 9th Dec.



# Team Organization
![Team Organization Diagram](https://user-images.githubusercontent.com/71397219/94944365-8ad5fe00-04af-11eb-9b01-0d8d9395d99e.png)


# Proposed Standards, Procedures, Techniques, and Tools
#### Waterfall/Prototyping Development Cycle
The following standards relate to the Waterfall type of development process that is being used for this software. Any wide-reaching procedures are listed here.
* Development of the application will be planned ahead of time.
* The development plan should include specific and actionable steps.
* All of the following processes should be followed: requirements analysis, system design, software design, software implementation, unit testing, integration testing, system testing, acceptance testing, and finally operation and maintenance.
* Periodically meet with Autism NS to show a partially developed prototype of the application.

#### Testing
Relates to testing of software throughout development cycle.
* Automated testing will be written and performed in Python.
* Manual testing should be used before every pull request.

#### Code Branching
The standards and procedures in this section relate to the software source code, uploaded and maintained on **GitHub** (https://github.com.just1ngray/CSCI3428) and the itemization of the application files.
* `master` branch will contain the most up-to-date and _working_ version of the application
* `development` branch will contain the next version of our application
* `master` and `development` branches cannot be pushed directly. Any commits must first: be made to a separate branch, then pull requested. Pull requests to these protected branches must be code reviewed by at least **one** other contributor. Do not approve a pull request without a detailed code-review.
* Branches shouldn't be multi-purpose. A branch dedicated to fixing issues should not implement a new feature. A branch dedicated to a new feature shouldn't change the behaviour of other features. Instead, create multiple branches and pull-request them individually.

#### HTTP Endpoint Documentation
Relates to referencing of API endpoints.
* All HTTP endpoints will be prefixed with **/api** to avoid confusion with serving standard pages.
* All endpoints will be documented thoroughly in a Wiki page called **API Documentation**. Located on project **GitHub** page.
* In-code documentation should link to the proper Wiki section.

#### HTTP Route Organization
Relates to referencing of HTTP routes.
* Similar endpoints should be organized in the same file.
* These files should be in a folder under root named **routes**.

#### Back-end Development Stack
Entirely lowercased names are available as npm packages ([npmjs.com](https://npmjs.com)).
* **NodeJS** will manage all server operations.
* **MongoDB** will be our database management system.
* **express** will help **NodeJS** serve HTTP requests.
* **mongoose** will be used to interface NodeJS with **MongoDB**.
* **bcrypt** will be used to securely hash passwords before they're stored in **MongoDB**.
* **jsonwebtoken** will be used for authorizing clients who have already logged in, without requiring a password each time.

#### Front-end Development Stack
Relates to Front-end javascript features.
* **ReactJS** will be our JavaScript framework to develop a dynamic application.
* **NextJS** will initialize and simplify the **ReactJS** structure, and manage server-side rendering of HTTP requests.
* **Redux** will help ReactJS manage application-wide session-level.
* **React-Router-Dom** will allow our single page application to route over multiple URL paths.

# Documentation Plan
This list contains the totality of documentation to be associated with this software during its development phase.
* Software Development Plan _(this)_
* Software Requirements Specification
* Top Level Design Document
* Software Validation Test Procedure
* Installation and Maintenance Manual
* Documented Source Code
* Automated tests using Python
* Wiki article on GitHub to document the HTTP endpoints of our application

# Risk Management Plan
This section contains the top ten risks to our development cycle based on probability and significance. Each risk has an estimated probability and the reasoning behind it. It also states the impact to the project if the risk occurs, and its significance. The severity of each risk ranked in ascending order is as follows; Minor, Moderate, Substantial, Severe and Catastrophic. Included as well are mitigation strategies to mitigate the probability or impact of each risk.

#### Overdeveloped Software

Autism NS wants this software to be like Outlook email, but more simple. We may have to remove (requested and/or non-requested) features from the application to improve simplicity. **80%**

Wasted development time on the features, significant time to properly remove the feature from the application. **Minor**
   * During meetings, clarify exactly how each feature should be simplified and implemented. **Probability mitigation**
   * Code reviews should test any new components before merging to ensure they're easy to use. **Probability mitigation**
   * The application should be developed in different clear-cut sections such that it's easy to remove one section without affecting another. **Impact mitigation**

#### Linear Development Delays

Meeting deadlines can be difficult. Especially when they're artificially created by yourself or other group-members. Sometimes, one piece of the application will need to be finished before another can get started; causing a group-member to wait for another. **95%**

Group-members may become frustrated at each other, and contributors closer to the deadline will have less time to complete their tasks. **Severe**

   * Group-members working on a linear task can coordinate their development using the same mock-data such that each contributor will either use or generate this data given a specific input. **Probability and Impact mitigation**
   * Early deadlines (slack time) should be set starting for linear tasks. **Probability mitigation**
   * Contributors will ask for help and/or notify others when they're running behind schedule. The designated monitor may also check-in on their development progress. **Impact mitigation**

#### Poor Management of Human Resources
Group members may have completed their tasks and be idle. At the same time others have not completed their tasks or are falling behind. **90%**

Wasted time waiting for other members to catch up. Lost development time from idle group members. **Minor**
   * Components of code should be weighed in cost (time), as well as difficulty to ensure tasks are fairly distributed. _(Probability mitigation)_
   * Tasks should be distributed while keeping the strengths of each group member in mind. **Probability mitigation**
   * Idle group members should take it upon themselves to reach out to help mitigate time loss. **Impact mitigation**

#### Loss of Group Members
A member of the group may become ill, or unable to work on the project due to external factors for an indeterminate amount of time. **30%**

Delays in entire timeline of project, due to redistribution of tasks and more work per group member. **Severe**   
   * Ensure all components of code, in progress or otherwise are saved in a place accessible by all group members **Impact mitigation**
   * Professional communication practices like comments in code as well as frequent reporting of progress will make the transfer of work easier. **Impact mitigation**
   * Any critical components of the software should be understood by all group members, and completed as early as possible. **Impact mitigation**

#### Inefficiencies related to Online Collaboration
Some members might have difficulty while working entirely online. **70%**

Missed deadlines and confusion over the responsibility of tasks. **Severe**
   * Assign someone in the group to be a monitor to make sure that every group members are on track **Probability mitigation**

#### Over-distribution of Code Base

Merging code from different branches may cause obvious conflicts as well as introducing serious bugs. Some developers are new to GitHub, and therefore may mistakenly modify irrelevant files in a merge. **70%**
Time delays caused by fixing the conflicts and testing for additional bugs. **Moderate**
   * Components of project should be split so that each group member can work on their own issue/task. **Probability mitigation**
   * Good communication between group members can greatly reduce issues like this from occurring. **Probability mitigation**
   * Code reviews will be required by any contributor before the merge can be approved. This helps prevent introducing conflicts and unchecked bugs. **Impact mitigation**
   
#### Malfunctioning or Damaged Hardware
 Group members may be using older technology to complete their tasks. Older hardware is more likely to fail. **20%**

 A failing hard drive could mean lost information. Failing hardware could also lead to an inability to complete tasks. **Significance: Severe**
   * Ensure all code is backed up at all times on GitHub. **Impact mitigation**
   * Ensure each group member has backup technology. **Probability and impact mitigation**

#### Unknown Objectives
 Group members may not understand certain parts of the software, or may not be sure of what is expected of them **50%**

 Due to breakdowns in communication, group members may lose sight of their tasks. This could cause a loss in morale, development time, and less effort for the tasks. **Minor**
   * Encourage members to ask as many questions as needed. **Probability mitigation**
   * Produce adequate explanations during the entirety of the project. **Probability mitigation**
   * Ensure the monitor understands each part of the project thoroughly so if an issue occurs, they can provide adequate explanations for struggling group members. **Impact mitigation**

#### Inadequate Risk Management
 As we have a limited number of risks in our Risk Management Plan, there will always be risks that are not clearly explored. **20%**
 Depending on the exact risk, the impact can vary substantially. A bad weather system could knock-out power for a week and prevent any development **Significant**, or Autism NS may temporarily close for indeterminate reasons **Moderate**. We must invest time to think about impact mitigations and plans to solve the situation on the spot. **Minor-Catastrophic**
   * Attempt to be ahead in development time so that we can focus on unplanned risks. **Impact Mitigation**

#### Unclear Requirements
 Since the requirements of this project are not posted ahead of time, they must be communicated verbally during our meetings with Autism NS. Sometimes clients don't know what they want, or have difficulties describing the system programmatically. **50%**

 Autism NS representatives may become frustrated that their requirements are not being implemented properly. **Catastrophic** and we may have to re-do pieces of the application. **Moderate**.
   * Schedule frequent meetings so there is enough time to convey all the software requirements. **Probability mitigation**
   * During meetings, ask enough relevant questions to fully describe a requirement in detail. **Probability mitigation**
   * At the end of each meeting, summarize the requirements so it's clear what will be done. **Impact mitigation**