This document should contain a list of software requirements.
***
### Dictionary _("All possibly misunderstood words and phrases are to be defined in exactly one place. So you will need a DICTIONARY in your software requirements specification." From SRS1 slides)_
>For example: Pitch – The angle of the aircraft along its length in the vertical plane.

* User: anyone using the system, both student and specialist.
* Specialist: an Autism NS employee who helps students with autism.
* Specialist Control Panel: the page where a specialist can add and remove student accounts under their management.
* Compose: write
* Navigate: travel over
* Checkbox: checkbox is a GUI widget that permits the user to make a binary choice, 
            i.e. a choice between one of two possible mutually exclusive options. For example, 
            the user may have to answer 'yes' or 'no' on a simple yes/no question. Checkboxes 
            are shown as ☐ when unchecked, ☑ or ☒ when checked.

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
> Will be added today.

Req 1) A user shall navigate to the Compose page by clicking the "Compose" button present on Sent 
       Items and Inbox page.

Req 2) A user shall be able to compose and send emails using the Compose page.

Req 3) Compose page in Req 2 shall contain the required fields to write an email. 

	Req 3.1) "To" field shall be present for entering one email ID of the person whom the
 	     	 the user wants to send an email to.

	Req 3.2) "CC" field shall be present where the user enters additional email IDs to whom 
		 the email should be sent.

	Req 3.3) "Subject" field shall be present where the user enters the subject of the email 
             	 being composed.

	Req 3.4) The body of the email shall be split and displayed as 3 parts that are 
            	 Greeting, Message, and Closing.

		Req 3.4.1) "Greeting" field shall be present and used to enter a greeting to 
                       	   email receiver/s.

		Req 3.4.2) "Message" field shall be present and used by the user to write the
                       	   the message of the email.

		Req 3.4.3) "Closing" field shall be present and used to write the closing 
                           salutation of the email.

Req 4) After the user has finished composing the email, the user shall be able to check all the 
       fields are filled in correctly, using checkboxes.

	Req 4.1) A checkbox to be checked by the user, shall be present for the To field in 
		 Req 3.1. 

	Req 4.2) A checkbox to be checked by the user, shall be present for the CC field in
		 Req 3.2.

	Req 4.3) A checkbox to be checked by the user, shall be present for the Subject field in 
		 Req 3.3.

	Req 4.4) A checkbox to be checked by the user, shall be present for the Body field in
		 Req 3.4. 

Req 5) The Send button present on the compose page should be unclickable if any checkboxes in 
       Req 4 is unchecked.

Req 6) A message is displayed above the send button in Req 5, prompting the user to check the 
       unchecked checkbox.

Req 7) In case, at least one checkbox is unchecked, the message in Req 6 shall prompt the user to
       check the first unchecked checkbox in Req 4 on the compose page in Req 2.

Req 8) Once a checkbox in Req 4 is checked, it should disappear.   

Req 9) Only if all the checkboxes in Req 4 associated with all the fields are checked, user
       is able to send the email.

Req 10) Once Req 9 is fulfilled, the Send button actually sends the email to the email IDs in
        the To field in Req 3.1 and the CC field in Req 3.2.

Req 11) A "Back" button shall be present on the compose page for the user to navigate to 
	previous page.

Req 12) A "Help" button shall be present on the compose page which shall navigate the user to 
	help page when clicked.  

### Next Section _(Unclaimed)_
1.  Etc.