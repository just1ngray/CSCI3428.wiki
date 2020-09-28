# Scope
What is in this document

# Schedule
Tasks, resources, time it should take (todo: Gantt Chart)  
1. Sept 30: Group leader to submit project status report (Brightspace)
2. Oct 5: Software Development Plan
2. Oct 7: Group leader to submit project status report (Brightspace) & Next prototype ready to present
3. Oct 21: Group leader to submit project status report (Brightspace) & Next prototype ready to present
4. Oct 28: Group leader to submit project status report (Brightspace) & Next prototype ready to present & Top Level Design Document
5. Nov 16: Software Requirements Specification (10%) & Software Validation Test Procedure (5%)
6. Dec 9: Automated Test Software and Results (10%) & Finished Project (40%) & Installation and Maintenance Manual (10%) & Reflective Summary (10%)

#### Project Status Report (Justin & Tiffany)
* The operational state of the software
* The URL of the software
* The software username and password
* The new features implemented with very brief descriptions
* The new features not yet implemented with very brief descriptions

# Team Organization
Tree of organization personnel - todo: convert to graph. For now, add or modify your role where appropriate!  

Name | Role
---|---
Justin | Leader
Tiffany | Monitor
Nicholas | Front-end lead
Bivash | Front-end Developer OR (Open to any position that suits our project)
Jay | Developer / QA
Nikhil | Developer

Developer/Quality Assurance positions open :)

# Proposed Standards, Procedures, Techniques, and Tools
What standards and procedures should be followed


* mention Waterfall and prototyping development cycle
* i guess we are using python for testing


#### Code Branching
* `master` branch will contain the most up-to-date and **working** version of the code
* `development` branch will contain the next version of our application
* `master` and `development` branches cannot be pushed directly. Any commits must first: be made to a separate branch, then pull requested. Pull requests to these protected branches must be code reviewed by at least `1` other contributor. Do not approve a pull request without a detailed code-review.

#### HTTP Endpoint Documentation
* All HTTP endpoints will be prefixed with `/api` to avoid confusion with the standard pages.
* All endpoints will be documented thoroughly in a Wiki page called `API Documentation`.
* In-code documentation should link to the proper Wiki section.

#### HTTP Route Organization
* Similar endpoints should be organized in the same file.
* These files should be in a folder under root named `routes`.

#### Back-end Development Stack
* We will use MongoDB to manage our persistent storage.
* NodeJS will run the back-end framework `express`, available through npm.
* To interface with NodeJS, we will use the npm package `mongoose`.

# Documentation Plan
* **Lists all the documentation for the project<br />**

* Software Development Plan
* Software Requirements Specification
* Top Level Design Document
* Software Validation Test Procedure
* Installation and Maintenance Manual
* Documented Source Code
* Automated tests using Python
* Wiki article (on GitHub) to document the HTTP endpoints of our application
* **Apart from this, I remember the professor mentioning we could also include which point we tailored (based on his slides).**
* **Can link to proposed standards, procedures, techniques, and tools**

# Risk Management Plan
The top 10 risks by probability. Each risk should have:<br />
1. Name of the risk<br />
2. Estimated probability (+ rationale)<br />
3. Impact on the project if the risk occurs, plus a scale of significance (i.e. catastrophic)<br />
4. Mitigation strategies. Each strategy should describe if it helps decrease probability or impact<br />

The severity of each risk is measured using these keywords: _Catastrophic_, _Severe_, _Substantial_, _Moderate_, _Minor_

#### Overdeveloped Software _(Justin)_
2. Autism NS wants this software to be like Outlook email, but more simple. We may have to remove (requested and/or non-requested) features from the application to improve simplicity. _Probability: 80%_
3. Wasted development time on the features, significant time to properly remove the feature from the application. _Significance: Minor_
4. * During meetings, clarify exactly how each feature should be simplified and implemented. _(Probability mitigation)_
   * Code reviews should test any new components before merging to ensure they're easy to use. _(Probability mitigation)_
   * The application should be developed in different clear-cut sections such that it's easy to remove one section without affecting another. _(Impact mitigation)_

#### Linear Development Delays _(Justin)_
2. Meeting deadlines can be difficult. Especially when they're artificially created by yourself or other group-members. Sometimes, one piece of the application will need to be finished before another can get started; causing a group-member to wait for another. _Probability: 95%_
3. Group-members may become frustrated at each other, and contributors closer to the deadline will have less time to complete their tasks. _Significance: Severe_
4. * Group-members working on a linear task can coordinate their development using the same mock-data such that each contributor will either use or generate this data given a specific input. _(Probability and Impact mitigation)_
   * Early deadlines should be set starting for linear tasks. _(Probability mitigation)_
   * Contributors will ask for help and/or notify others when they're running behind schedule. The designated monitor may also check-in on their development progress. _(Impact mitigation)_

#### Poor Management of Tasks(To similar to above? Will work on one more...) _(Nicholas)_
2. Group members may have completed their tasks and be idle. At the same time others have not completed their tasks or are falling behind. _Probability: 90%_
3. Wasted time waiting for other members to catch up. Lost development time from idle group members. _Significance: Minor_
4. * Components of code should be weighed in cost (time), as well as difficulty to ensure tasks are fairly distributed. _(Probability mitigation)_
   * Tasks should be distributed while keeping the strengths of each group member in mind. _(Probability mitigation)_
   * Idle group members should take it upon themselves to reach out to help mitigate time loss. _(Impact mitigation)_

#### Over-distribution of Code Base _(Nicholas)_
2. The combination of multiple users code/components can cause issues and delays in development due to program related errors that arise. _Probability: 95%_
3. Time delays caused by fixing the issues and testing the fix that was applied. _Significance: Moderate_
4. * Components of project should be split so that there are not too many group members working on one thing. _(Probability mitigation)_
   * Good communication between group members can greatly reduce issues like this from occurring. _(Probability mitigation)_
   * Using platforms like (GitHub) and (VS Code Live Share) makes changes easier to track and allows for smoother identification of issues. _(Impact mitigation)_

#### Loss of Group Members _(Nicholas)_
2. A member of the group may become ill, or unable to work on the project due to external factors for an indeterminate amount of time. _Probability: 30%_
3. Delays in entire timeline of project, due to redistribution of tasks and more work per group member. _Significance: Severe_
4. * Ensure all components of code, in progress or otherwise are saved in a place accessible by all group members _(Impact mitigation)_
   * Professional communication practices like comments in code as well as frequent reporting of progress will make the transfer of work easier. _(Impact mitigation)_
   * Any critical components of the software should be understood by all group members, and completed as early as possible. _(Impact mitigation)_

#### Introduction of new software/hardware/resources _(Bivash)_
2. Members might have to learn to use new technology. For example: (Google Cloud, Amazon Aws, maybe new framework etc) time_Probability: 25%_
3. Might delay the project. _Significance: Minor_
4. * If we tell all the members of a team about the technologies they need to know for the project as early as possible, they can prepare themselves accordingly _(Impact mitigation)_
   * Tutoring/Mentoring sessions for the new developers by the experienced ones _(Impact mitigation)_

#### Ethical Risk _(Bivash)_
2. We might collect some information which we are not supposed to (Maybe tracking user device activity without permission). time_Probability: 20 %_
3. Might cause trouble with the law. Or Maybe business shutdown _Significance: Major_
4. * Study the law properly of the country/place where software is being used _(Probability mitigation)_
   * If possible, consult with the tech lawyer. _(Impact mitigation)_
   * Let users know what data are being collected _(Probability mitigation)_

#### Inefficiencies related to Online Collaboration _(Bivash)_ (This one is from the Professor Slide, but I felt it's an important one)
2. Some members might have difficulty while working entirely online. time_Probability: 70%_
3. Missed deadline for the documentation and code as well as the confusion over the responsibility. _Significance: Severe_
4. * Assign someone in the group to be a monitor to make sure that every group members are on track _(Probability mitigation)_

#### Communication problems with client _(Bivash)_
2. Sometimes it is hard to reach out to the client or clients might unable to explain what they want exactly. time_Probability: 20 %_
3. Project might delay or go in off direction _Significance: Severe_
4. * Schedule meeting in advance with clients _(Probability mitigation)_
   * Keep in touch with the clients about the progress of the project. _(Impact mitigation)_
   
#### Malfunctioning or Damaged Hardware _(Tiffany)_
2. Group members may be using older technology to complete their tasks. Older hardware is more likely to fail. _Probability: 60%_
3. A failing hard drive could mean lost information. Failing hardware could also lead to an inability to complete tasks. _Significance: Severe_
4. * Ensure all code is backed up at all times on GitHub (_Impact mitigation_)
   * Ensure each group member has backup technology (_Probability mitigation_)

#### Unknown Objectives _(Tiffany)_
2. Group members may not understand certain parts of the software, or may not be sure of what is expected of them _Probability: 75%_
3. Loss of development due to uncertainty. Members may lose morale. _Significance: Minor_
4. * Encourage members to ask as many questions as needed (_Probability mitigation_)
   * Produce adequate explanations during the entirety of the project (_Probability mitigation_)
   * Ensure the monitor understands each part of the project thoroughly so if an issue occurs, they can provide adequate explanations for struggling group members (_Impact mitigation_)

#### Unexpected Risks _(Jay)_ (Just a thought)
2. There may arise certain risks that are not expected. _Probability: 30%_
3. May result in loss of development and time, delay in the project, ... (anything) 
   _Significance: Minor - Catastrophic_
4. * Should work on the project keeping all risks and their probability mitigation in mind in order to avoid as many risks as we can. _(Probability mitigation)_

#### Testing Interval Gets Shrinked _(Jay)_
2. With the issues discussed above occurring, it is likely that we would experience a decreased time to test the features of the software. _Probability: 70%_
3. It may end up in a delay in project submission and other risks like Unknown Objectives and Over-distribution of the codebase. (mentioned above) _Significance: Substantial_  
4. * Early completion of coding tasks. _(Probability mitigation)
   * Helping teammates when stuck in order to keep things moving. _(Probability mitigation)_
   * Take measures above(probability mitigations) so that it's not the same case for the next phase of the project. (Impact mitigation)

#### Inadequate Risk Management _(Jay)_ _(It's almost the same as Unexpected Risks, anyways...)_
2. As we have a limited number of risks in our RMP, there may be risks that are not thought of. _Probabilty:50%_
3. Will have to invest time to think about impact mitigations on the spot. _Significance: Minor-Catastrophic_
4. * Be ahead in time so that we do not have to hesitate to give it the time it needs when something like this comes up. _(Impact mitigation)_

#### Server Sustainability/Cookies Alert Or Specification (Nikhil)
2. Data Stored or surf should be secure for ex: HTTP cookies. (Probability 70%)
3. Conflicting Priorities or lack of clarity in responsibilities. (Significance: Severe) 
4. * On initial phase of project, requirements might conflict. for ex: roles or specification might be unclear or incomplete. (Probability mitigation)
   * Ensure you have resources where team members can collaborate and share knowledge. (Significance: Catastrophic)
 
#### Unavoidable Risk/Issues (Nikhil)
2. Changes in **Government Policy**:It is vital that Autism NS focus on strategic planning to mitigate such risks.(Probability 50%)
3. Reduce the functionality of the software to compensate for the business budget. (Significance: Minor)
4. * **Task Managing** that group member have significant time to deliver the expectation of the client on actual time. (Impact Moderate)
   *  Issues that are not identified earlier can create a last-minute hurdle to meeting deadlines. (Probability mitigation)

#### Unclear Requirements (Justin)
2. Since the requirements of this project are not posted ahead of time, they must be communicated verbally during our meetings with Autism NS. Sometimes clients don't know what they want, or have difficulties describing the system programmatically. _(Probability 50%)_
3. Autism NS representatives may become frustrated that their requirements are not being implemented properly. _Significance: Catastrophic_. And we may have to re-do pieces of the application. _Significance: Moderate_.
4. * Schedule frequent meetings so there is enough time to convey all the software requirements. _(Probability mitigation)_
   * During meetings, ask enough relevant questions to fully describe a requirement in detail. _(Probability mitigation)_
   * At the end of each meeting, summarize the requirements so it's clear what will be done. _(Impact mitigation)_