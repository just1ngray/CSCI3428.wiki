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

Req 11) A user shall navigate to the Compose page by clicking the "Compose" button present on Sent 
       Items and Inbox page.

Req 12) A user shall be able to compose and send emails using the Compose page.

Req 13) Compose page in Req 2 shall contain the required fields to write an email. 

	Req 13.1) "To" field shall be present for entering one email ID of the person whom the
 	     	 the user wants to send an email to.

	Req 13.2) "CC" field shall be present where the user enters additional email IDs to whom 
		 the email should be sent.

	Req 13.3) "Subject" field shall be present where the user enters the subject of the email 
             	 being composed.

	Req 13.4) The body of the email shall be split and displayed as 3 parts that are 
            	 Greeting, Message, and Closing.

		Req 13.4.1) "Greeting" field shall be present and used to enter a greeting to 
                       	   email receiver/s.

		Req 13.4.2) "Message" field shall be present and used by the user to write the
                       	   the message of the email.

		Req 13.4.3) "Closing" field shall be present and used to write the closing 
                           salutation of the email.

Req 14) After the user has finished composing the email, the user shall be able to check all the 
       fields are filled in correctly, using checkboxes.

	Req 14.1) A checkbox to be checked by the user, shall be present for the To field in 
		 Req 13.1. 

	Req 14.2) A checkbox to be checked by the user, shall be present for the CC field in
		 Req 13.2.

	Req 14.3) A checkbox to be checked by the user, shall be present for the Subject field in 
		 Req 13.3.

	Req 14.4) A checkbox to be checked by the user, shall be present for the Body field in
		 Req 13.4. 

Req 15) The Send button present on the compose page should be unclickable if any checkboxes in 
       Req 14 is unchecked.

Req 16) A message is displayed above the send button in Req 15, prompting the user to check the 
       unchecked checkbox.

Req 17) In case, at least one checkbox is unchecked, the message in Req 16 shall prompt the user to
       check the first unchecked checkbox in Req 14 on the compose page in Req 12.

Req 18) Once a checkbox in Req 14 is checked, it should disappear.   

Req 19) Only if all the checkboxes in Req 14 associated with all the fields are checked, user
       is able to send the email.

Req 20) Once Req 19 is fulfilled, the Send button actually sends the email to the email IDs in
        the To field in Req 13.1 and the CC field in Req 13.2.

Req 21) A "Back" button shall be present on the compose page for the user to navigate to 
	previous page.

Req 22) A "Help" button shall be present on the compose page which shall navigate the user to 
	help page when clicked.  

### Inbox _(Bivash)_
> Note: I will be editing these sentences.

23. Inbox page is the first page after log in where use lands in
24. All the emails sent by other users will be displayed as a list on the Inbox page
25. There will be a search bar on the inbox page that allows Students and Specialists to filter the emails based on the 
    users email address
26. Users shall navigate to the Sent Items, Compose, or Help page by clicking the Sent Items, Compose or Help button 
    respectively present at the bottom of the page
27. User shall delete the email present in the inbox by clicking the delete button
28. User shall log out by clicking on the logout button at the top of the page
29. When clicked on each email, the user will be directed to view the email page
30. User shall create a new email by clicking on the new Mail tab at the top bar or at the compose button at the button
31. When clicking on the home button user stays on the same page 
32. There will be a dropdown input in the compose page for the Student and Admin systems “To” field, containing preloaded 
    sent email addresses


### Viewing Email _(Tiffany)_
33)  A user shall navigate to an email by clicking on one while in their inbox.
34) A user may view details of the email
     34.1) The user may view who the email is from in the "From" field
     34.2) The user may view who the email was to in the "To" field
     34.3) The user may view who received the carbon copy of the email in the "CC" field
     34.4) The user may view the subject in the "Subject" field
     34.5) The user may read the contents of the email in the "Body" field
35) The user may reply to the chosen email by clicking the "Reply" button
36) The user may return to their inbox by clicking the "Back" button.
     36.1) The user may also return to their inbox by clicking "Home" at the top of the page
37) The user may seek info on writing emails by clicking the "Help" button
38) The user may create an email unrelated to the one they are viewing by clicking the "New Mail" button at the top of the page
39) The user may view the mail they've sent by clicking the "Sent Mail" button at the top of the page
40) The user may log out of their account by clicking the "Log Out" button at the top of the page
41) If the text fields are too small to view all of the information in the email, the user may increase the text field size by clicking the lower right corner of the box and dragging their mouse down
42) The user may delete the message by clicking the "Delete" button (**Will this be implemented?**)

### to be continued... _(Unclaimed)_
43. etc