# Scope
What is in this document

# Schedule
Tasks, resources, time it should take

# Team Organization
Tree of organization personnel

# Proposed Standards, Procedures, Techniques, and Tools
What standards and procedures should be followed

### Code Branching
* `master` branch will contain the most up-to-date and **working** version of the code
* `development` branch will contain the next version of our application
* `master` and `development` branches cannot be pushed directly. Any commits must first: be made to a separate branch, then pull requested. Pull requests to these protected branches must be code reviewed by at least `1` other contributor. Do not approve a pull request without a detailed code-review.

# Documentation Plan
* Lists all the documentation for the project<br />
* Can link to proposed standards, procedures, techniques, and tools

# Risk Management Plan
The top 10 risks by probability. Each risk should have:<br />
1. Name of the risk<br />
2. Estimated probability (+ rationale)<br />
3. Impact on the project if the risk occurs, plus a scale of significance (i.e. catastrophic)<br />
4. Mitigation strategies. Each strategy should describe if it helps decrease probability or impact<br />

### Running out of time between prototypes
2. Autism NS (client) may request too many changes and/or new features to be completed by our next meeting. Probability: 90%
3. Autism NS (client) may become frustrated that changes and/or new features are incomplete. Impact rating: Catastrophic
4. * Impact Mitigation: Warn client before they request more features that the workload is already too high.
   * Impact Mitigation: Create a non-functional version of the software to demo, then implement real functionality later.