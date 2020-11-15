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
1. Autism NS specialists should be able to create zero to unlimited student accounts.
2. Each specialist account can manage zero or more student accounts.
3. Student accounts can only be created and deleted from the specialist's control panel.
4. To create an account, users must specify two question/answer combinations.
5. Users can reset their password by correctly answering both security questions.
6. Users can login using an email and password combination (due to the closed-nature of this application, users do not have to own their registering email address on a real-life email server).
7. Pages requiring a user to be logged in will redirect to the login page if the user is not currently logged in.
8. Once users have successfully logged in, secure credentials will be saved locally and sent with subsequent requests.
9. After logging in, all pages will have a logout button to sign out of the current account.
10. Logging out will delete all local account data saved by the application.
![Use Case Diagram: Account Management by Justin](https://user-images.githubusercontent.com/57203324/99155539-0cb06e00-268f-11eb-90cd-39d2a54c3b20.png)

### Composing an Email _(Jay)_
11. A user shall navigate to the Compose page by clicking the "Compose" button present on Sent Items and Inbox page.
12. A user shall be able to compose and send emails using the Compose page.
13. Compose page in Req 2 shall contain the required fields to write an email.  
    13.1. "To" field shall be present for entering one email ID of the person whom the the user wants to send an email to.  
    13.2. "CC" field shall be present where the user enters additional email IDs to whom the email should be sent.  
    13.3. "Subject" field shall be present where the user enters the subject of the email being composed.  
    13.4. The body of the email shall be split and displayed as 3 parts that are Greeting, Message, and Closing.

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

[](url)
![usecase](https://user-images.githubusercontent.com/61528769/99162950-e8c64a00-26d9-11eb-8a90-e3371f37edcc.PNG)


### User's Inbox _(Bivash)_
23. When users enter valid email and password in [6], they are directed to the inbox page.
24. All the emails received by a user will be displayed as a list on the inbox page.
25. Each page will display a list of 20 emails.
26. Each email list displays the user name, user email, and the subject of an email.  
    26.1. When clicked on each email of the list, the body of an email is displayed to the user.  
27. There will be a search bar at the top of the inbox page that allows students and specialists to filter the emails based on the user's email address.
28. There will be a favourite button at the end of each email list which allows users to mark an email as important.  
    28.1. There will be a delete button at the end of each email list which allows users to delete an email from the inbox page.  
29. User shall navigate to the sent items page to view all the previously sent emails by clicking on the Sent Items button located at the bottom of the page or by clicking on the Sent Mail tab at the top bar.  
    29.1 User shall navigate to the compose page to create a new email by clicking on the Compose button at the bottom of the page or by clicking on the New Mail tab at the top bar.  
    29.2 User shall navigate to the Help page to find helpful resources regarding our application by clicking on the Help button at the bottom of the page.  
30. Users shall log out of the email system by clicking on the logout button located at the top of the page.
31. When clicking on the home button, users stay on the same page.
32. There is a dropdown input in [13.1] which contains the preloaded email address of the person who has been emailed before.

![UseCaseDiagram-UsersInbox-Bivash](https://user-images.githubusercontent.com/36802916/99161697-3be4d080-26cb-11eb-9f6d-2bade4bb2417.png)

### Viewing Email _(Tiffany)_
33. A user shall navigate to an email by clicking on one while in their inbox.
34. A user may view details of the email<br>  
    34.1 The user may view who the email is from in the "From" field <br>
    34.2 The user may view who the email was to in the "To" field <br>
    34.3 The user may view who received the carbon copy of the email in the "CC" field <br>
    34.4 The user may view the subject in the "Subject" field <br>
    34.5 The user may read the contents of the email in the "Body" field
35. The user may reply to the chosen email by clicking the "Reply" button
36. The user may return to their inbox by clicking the "Back" button. <br>
    36.1 The user may also return to their inbox by clicking "Home" at the top of the page
37. The user may seek info on writing emails by clicking the "Help" button
38. The user may create an email unrelated to the one they are viewing by clicking the "New Mail" button at the top of the page
39. The user may view the mail they've sent by clicking the "Sent Mail" button at the top of the page
40. The user may log out of their account by clicking the "Log Out" button at the top of the page
41. If the text fields are too small to view all of the information in the email, the user may increase the text field size by clicking the lower right corner of the box and dragging their mouse down
42. The user may delete the message by clicking the "Delete" button <br>
![Tiffany's Use Case- View Email](https://user-images.githubusercontent.com/71397219/99159576-d5a08380-26b3-11eb-9e69-47b2ba91b2a7.png)

### Send Items... _(Nikhil)_
43. A user can direct themselves to send Items by just clicking on the button of sent items in Inbox.
44. A user can see the details about:<br>
     44.1  To whom the user send the email.<br>
     44.2 what the subject of the email.<br>
     44.3 what the body/message of the email.<br>
45. A user have an option to keep it or delete it as per his/her requirements.<br>
   45.1.  Delete button will help them to clean a memory.<br>
46. User can navigate by clicking some bar button<br>
     46.1 Home button direct them to Inbox page.<br>
     46.2 New email will direct them to composing page.<br>
     46.3 Sent mail will direct them to home page(sent items page).<br>
     46.4 User can logout after finish working/searching.<br>
47. On bottom there are 3 buttons which have same role as a bar.<br>
    47.1 Inbox green button will take them to Inbox page where they can check all coming emails.<br>
    47.2 compose will take to other window where they can compose email/message and send to there email list.<br>
    47.3 Help button will tell them how to use the page.<br>
48. If there is no email the send item will display "you have no emails in your mailbox!".
49. Search bar is there where user can find pervious sent email by just searching the other user email.
50. Logging out is the option for all user to close the email system window.
![SENT ITEM](https://user-images.githubusercontent.com/71664122/99187202-99106e80-272b-11eb-96b1-ba8b2bcc8351.png)