This document should contain a list of software requirements.
***
### Dictionary _("All possibly misunderstood words and phrases are to be defined in exactly one place. So you will need a DICTIONARY in your software requirements specification." From SRS1 slides)_
>For example: Pitch – The angle of the aircraft along its length in the vertical plane.
* User: anyone using the system, both student and specialist.
* Specialist: an Autism NS employee who helps students with autism.
* Specialist Control Panel: the page where a specialist can add and remove student accounts under their management.

### Acronyms 
> For example: MCAS – Maneuvering Characteristics Augmentation System

### Account Management _(Justin)_
> Note that these are NOT finished.
1. Autism NS specialists should be able to create an unlimited number of specialist accounts.
2. Each specialist account can manage zero or more student accounts.
3. Student accounts must be managed by a specialist, and can be created and deleted from the specialist's control panel.
4. To create an account, users must specify two secure question/answer combinations in case they later need to reset their password.
5. Users can reset their password by correctly answering both security questions.
6. Users can login using an email and password combination (due to the closed-nature of this application, users do not have to own their registering email address on a real-life email server).
7. Pages requiring a user to be logged in will redirect to the login page if the user is not currently logged in.
8. Once users have successfully logged in, secure credentials will be saved locally and sent with subsequent requests.
9. After logging in, all pages will have a logout button to sign out of the current account.
10. Logging out will delete all secure local data saved by the application.

### Composing an Email _(Jay)_
> Will be added today

### Next Section _(Unclaimed)_
11. Etc.