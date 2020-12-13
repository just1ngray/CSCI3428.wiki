This document outlines some of the requirements of our Email Training
Application for Autism NS. Each group member has listed at least ten unique requirements and a use-case diagram to illustrate these requirements.

                    Bivash Pandey, Jay Patel
                    Justin Gray, Nicholas Morash
                    Nikhil Bhardwaj, and Tiffany Conrad

***
### Dictionary _("All possibly misunderstood words and phrases are to be defined in exactly one place. So you will need a DICTIONARY in your software requirements specification." From SRS1 slides)_

***

***
| Word | Definition
| :---:| :---:
|  User: | Anyone using the system, both student and specialist.
|  Specialist: | Autism NS employee who helps one or more students with autism. 
|  Specialist Control Panel: | The page where a specialist can create and delete student accounts under their management. 
|  Student: | A person diagnosed with autism and seeking the assistance of Autism NS. 
|  Page: |  A separate part of the web application that is displayed in the web browse. 
|  Field: | A text box that displays related text, and can be used to obtain keyboard input from the user. 
| EmailID: | The email address of an account in our training application. 
| Checkbox: | A GUI widget that permits the user to make a binary choice, i.e., a choice between one of two possible mutually exclusive options. For example, the user may have to answer ’yes’ or ’no’ on a simple yes/no question. Check-boxes are shown as blank when unchecked, and are filled when checked. 
| Button: | A box shaped object that does something when you click it. 
| CC: | Email terminology used to represent a second email address to send your email to, short for ”Carbon Copy” which is used in the physical world. 

### Document Organization
>This document is organized to follow a typical sequence of actions of a user in the Email Training Application. Each group member has written at least ten requirements for their section and a use-case diagram to illustrate these a subset of these requirements. First, the application requires the user to create and login to their account. From here, any order of operation is acceptable, but it’s most probable that sections will be visited in increasing order.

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

### User's Inbox _(Bivash)_
11. When users enter valid email and password in [6], they are directed to the inbox page.
12. All the emails received by a user will be displayed as a list on the inbox page.
13. Each page will display a list of 20 emails.
14. Each email list displays the user name, user email, and the subject of an email.  
    14.1. When clicked on each email of the list, the body of an email is displayed to the user.  
15. There will be a search bar at the top of the inbox page that allows students and specialists to filter the emails based on the user's email address.
16. There will be a favourite button at the end of each email list which allows users to mark an email as important.  
    16.1. There will be a delete button at the end of each email list which allows users to delete an email from the inbox page.  
17. User shall navigate to the sent items page to view all the previously sent emails by clicking on the Sent Items button located at the bottom of the page or by clicking on the Sent Mail tab at the top bar.  
    17.1 User shall navigate to the compose page to create a new email by clicking on the Compose button at the bottom of the page or by clicking on the New Mail tab at the top bar.  
    17.2 User shall navigate to the Help page to find helpful resources regarding our application by clicking on the Help button at the bottom of the page.  
18. Users shall log out of the email system by clicking on the logout button located at the top of the page.
19. When clicking on the home button, users stay on the same page.
20. There is a dropdown input in [13.1] which contains the preloaded email address of the person who has been emailed before.

![UseCaseDiagram-UsersInbox-Bivash](https://user-images.githubusercontent.com/36802916/99161697-3be4d080-26cb-11eb-9f6d-2bade4bb2417.png)

### Viewing Email _(Tiffany)_
21. A user shall navigate to an email by clicking on one while in their inbox.
22. A user may view details of the email<br>  
    22.1 The user may view who the email is from in the "From" field <br>
    22.2 The user may view who the email was to in the "To" field <br>
    23.3 The user may view who received the carbon copy of the email in the "CC" field <br>
    22.4 The user may view the subject in the "Subject" field <br>
    22.5 The user may read the contents of the email in the "Body" field
23. The user may reply to the chosen email by clicking the "Reply" button
24. The user may return to their inbox by clicking the "Back" button. <br>
    24.1 The user may also return to their inbox by clicking "Home" at the top of the page
25. The user may seek info on writing emails by clicking the "Help" button
26. The user may create an email unrelated to the one they are viewing by clicking the "New Mail" button at the top of the page
27. The user may view the mail they've sent by clicking the "Sent Mail" button at the top of the page
28. The user may log out of their account by clicking the "Log Out" button at the top of the page
29. If the text fields are too small to view all of the information in the email, the user may increase the text field size by clicking the lower right corner of the box and dragging their mouse down
30. The user may delete the message by clicking the "Delete" button <br>
![Tiffany's Use Case- View Email](https://user-images.githubusercontent.com/71397219/99159576-d5a08380-26b3-11eb-9e69-47b2ba91b2a7.png)


### Replying to an Email _(Nicholas Morash)_
31.	A user will be directed to the Reply page after clicking [23] on the View Email page.
32.	The Reply page should contain all respective elements of an email.<br>
32.1	A ”To” field shall be present.<br>
32.2	A ”CC” field shall be present.<br>
32.3	A ”Subject” field shall be present.<br>
32.4	A ”Body” field shall be present.
33.	Details of the original message that the user is replying to will fill the specific fields.<br>
33.1	The ”To” field of the email will contain the email address of the original email’s sender.<br>
33.2	The ”CC” field is blank.<br>
33.3	The ”Subject” field of the reply email will contain the Subject of the original email, prefixed with ”RE: ”.<br>
33.4	The ”Body” will contain a copy of the original message body, prefixed with ”Quoted Message” and postfixed with ”End of Quote”.
34.	The ”To” field is not editable and cannot be changed by the user.
35.	The ”CC” field is editable and can be altered at the users discretion.<br>
35.1	The ”CC” field can contain only one email.
36.	The ”Subject” field is editable and can be altered at the users discretion.
37.	The ”Body” field is editable and can be altered at the users discretion.<br>
37.1	The quoted message in the ”Body” field can be deleted or edited.
38.	A ”Send” button shal be present.<br>
38.1	The ”Send” button will send the email to the email address in [33.1]
39.	A ”Back” button shall be present.<br>
39.1	The ”Back” button will redirect the user to the email they were previously viewing, and attempted reply.
40.	A ”Help” button shall be present and will act exactly as [51]
![NicholasDiagram](https://user-images.githubusercontent.com/71397219/102003136-d7249200-3cd9-11eb-8649-e5cccbbe8070.JPG)

### Composing an Email _(Jay Patel)_
41. A user shall navigate to the Compose page by clicking the "Compose" button present on the Sent Items and Inbox page.
42. A user shall be able to compose and send emails using the Compose page.  
43. Compose page in 12 shall contain the required fields to write an email.    
    43.1. The "To" field shall be present for entering one email ID of the person to whom the user wants to send an email to.  
    43.2. The "CC" field shall be present where the user enters additional email IDs to whom the email should be sent.   
    43.3. The "Subject" field shall be present where the user enters the subject of the email being composed.   
    43.4. The body of the email shall be split and displayed as 3 parts that are Greeting, Message, and Closing.  
        43.4.1 "Greeting" field shall be present and used to enter a greeting to email receiver/s.  
	43.4.2 "Message" field shall be present and used by the user to write the message of the email.  
	43.4.3 "Closing" field shall be present and used to write the closing salutation of the email.  
44. A Send button shall be present on the Compose page in [42].<br>
44.1 The Send button in * shall be unclickable if any checkboxes in 17 are unchecked.  
45. Only if all the checkboxes in [47] associated with all the fields are checked, the user is able to send the email.  
46. Once [45] is fulfilled, the Send button actually sends the email to the email IDs in the To field in [43.1] and the CC field in [43.2], when clicked.  
47. After the user has finished composing the email, the user shall be able to check all the fields are filled in correctly, using checkboxes.  
    47.1. A checkbox to be checked by the user, shall be present for the To field in [43.1].  
    47.2. A checkbox to be checked by the user, shall be present for the CC field in [43.2].  
    47.3. A checkbox to be checked by the user, shall be present for the Subject field in [43.3].  
    47.4. A checkbox to be checked by the user, shall be present for the Body field in [43.4].  
48. A "Back" button shall be present on the Compose page on [42].  
   48.1 The Back button in [48] shall navigate the user to the previous page when clicked.  
49. A "Help" button shall be present on the Compose page on [42].  
   49.1 The Help button in [49] shall navigate the user to the help page when clicked.  
50. A message is displayed above the send button in [44], prompting the user to check the unchecked checkbox.  
51. In case, at least one checkbox is unchecked, the message in [50] shall prompt the user to check the first unchecked checkbox in [47] on the compose page in [42].  
52. Once a checkbox in [47] is checked, the checkbox should disappear. 
![usecasefinal](https://user-images.githubusercontent.com/61528769/99481668-0b9e6b80-2931-11eb-8f17-dad74a0bb141.PNG)

### Send Items... _(Nikhil Bhardwaj)_
53. A user can direct themselves to send Items by just clicking on the button of sent items in Inbox.
54. A user can see the details about:<br>
     54.1  To whom the user send the email.<br>
     54.2 what the subject of the email.<br>
     54.3 what the body/message of the email.<br>
55. A user have an option to keep it or delete it as per his/her requirements.<br>
   55.1.  Delete button will help them to clean a memory.<br>
56. User can navigate by clicking some bar button<br>
     56.1 Home button direct them to Inbox page.<br>
     56.2 New email will direct them to composing page.<br>
     56.3 Sent mail will direct them to home page(sent items page).<br>
     56.4 User can logout after finish working/searching.<br>
57. On bottom there are 3 buttons which have same role as a bar.<br>
    57.1 Inbox green button will take them to Inbox page where they can check all coming emails.<br>
    57.2 compose will take to other window where they can compose email/message and send to there email list.<br>
    57.3 Help button will tell them how to use the page.<br>
58. If there is no email the send item will display "you have no emails in your mailbox!".
59. Search bar is there where user can find pervious sent email by just searching the other user email.
60. Logging out is the option for all user to close the email system window.
![SENT ITEM](https://user-images.githubusercontent.com/71664122/99187202-99106e80-272b-11eb-96b1-ba8b2bcc8351.png)