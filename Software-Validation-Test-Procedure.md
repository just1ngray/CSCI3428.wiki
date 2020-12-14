# Temporary Section
You should copy/paste this table for your tests
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Method | Expected Result |  |  |  |
***

# Offline Setup
Any test setup marked with (Offline) requires the user to first setup their development environment.
1. Download, install, and run MongoDB (if you don't already have it) using any method available through the internet
2. Enter the following sequence of terminal commands:
```
> git clone https://github.com/just1ngray/CSCI3428.git
> cd CSCI3428
> npm install
> node index
# And in another (concurrent) terminal window:
> cd client
> npm install
> npm run dev
```
Now the website is available through the `http://localhost:3000` path in your browser.

***

### Test #1 _(Justin)_
**Purpose:** To test [REQ 7]  
**Tools:** Node & npm, internet connection for downloading files and libraries, modern web browser like Chrome.  
**Setup (Offline):** Clear LocalStorage of the website by typing `localStorage.clear();` into the console.  
`P = { AddressBook, Compose, Dashboard, Inbox, Reply, SentItems, ViewEmail }`
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Go to the next page `p` in `P` by setting your path to `/p` | The page should redirect to the login page |  |  |  |
| 2... | Repeat step 1 for every page in `P` | The page should redirect to the login page |  |  |  |

### Test #2 _(Justin)_
**Purpose:** To test [REQ 5]  
**Tools:** Node & npm, internet connection for downloading files and libraries, modern web browser like Chrome.  
**Setup (Offline):** Clear LocalStorage of the website by typing `localStorage.clear(); window.location.href = "/ForgotPassword";` into the console.   
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Enter `student@autismns.ca` into the account email input | The page should update with the appropriate security question(s). Note that the default student account is pre-made to only require one security question, whereas other accounts may require at least 2. |  |  |  |
| 2 | Enter `abc` as Question 1's answer | Answer box should match your input |  |  |  |
| 3 | Enter `newpassword` as your new password and press `Reset Password` | The page should send an alert saying your password has been changed, and you will be redirected to the `/Inbox` page. |  |  |  |
| 4 | Click the `Logout` button | The tab should redirect to the `/` page |  |  |  |
| 5 | Enter your new email/password combination and click `Sign In`. Email: `student@autismns.ca`, password: `newpassword` | You will be signed in and redirected to the `/Inbox` page |  |  |  |

### Test #3 _(Bivash)_
**Purpose:** To test [REQ 13]  
**Tools:** Node & npm, internet connection for downloading files and libraries, Mac terminal, Chrome browser.  
**Setup (Offline):**  25 emails has been sent from tester@autismns.ca to inboxtest@account.ca and tests are performed in the inboxtest@account.ca account.    
`p = { AddressBook, Compose, Dashboard, Inbox, Sent Mail, Settings }`
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Login successfully | List of 20 emails should be displayed on page 1 of Inbox | identical | PASS |   |
| 2 | Click Inbox on the navigation bar from any page {p} | 20 emails should be displayed on the page (See Figure 1) | identical | PASS |   |
| 3 | Click on pagination 2 at the bottom of Inbox Page | 5 emails should be displayed on the page (See Figure 2) | identical | PASS  |   |

### Test #4 _(Bivash)_
**Purpose:** To test [REQ 16]  
**Tools:** Node & npm, internet connection for downloading files and libraries, Mac terminal, Chrome browser.  
**Setup (Offline):**  25 emails has been sent from tester@autismns.ca to inboxtest@account.ca and tests are performed in the inboxtest@account.ca account.
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Click delete button on the email with Subject "SVTP1" | Alert box should confirm if a user really want to delete the email |  identical| PASS |   |
| 2 | Click OK button on the alert box | An email with the subject "SVTP1" should be deleted from the inbox (See Figure 3) | identical | PASS |   |
| 3 | Favourite the email that has Subject "SVTP2" by clicking on the flag button | Flag button should change its colour to yellow (See Figure 3) | identical | PASS |   |


### Test #5 _(Tiffany)_
**Purpose:** To test [REQ 23]<br>
**Tools:** Node & npm, internet connection for downloading files and libraries, terminal, Chrome browser.<br>
**Setup:** (Offline): Navigate to any email by clicking on it from the Inbox<br>
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Click on the Reply button | A form will appear with "To", "CC", "Greeting", "Body" and "Closing" text fields |  |  |  |


### Test #6 _(Tiffany)_
**Purpose:** To test [REQ 29]<br>
**Tools:** Node & npm, internet connection for downloading files and libraries, terminal, Chrome browser.<br>
**Setup:** (Offline): Navigate to any email by clicking on it from the Inbox<br>
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Click on the bottom-right corner of the body's textbox |  |  |  |  
| 2 | Drag your mouse up or down to adjust the size of the textbox to as big or as little as you'd wish | | | |

### Test #7 _(Nikhil)_
**Purpose:** To test [REQ 25]  
**Tools:** Node & npm, internet connection for downloading files and libraries, terminal, Chrome browser.  
**Setup (Offline):** Just by clicking help button on compose window, navigate to **help** window.
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | User click `help` button for writing email help | New window will open for the help. | | |  |
| 2 | General, Formal, Informal Emailing Question | Hover on following questions for the help message prompt. | | |  |
| 3 | Click on `Back` button| The tab should redirect user to the `compose` page. |  |  |  |

### Test #8 _(Nikhil)_
**Purpose:** To test [REQ 44]  
**Tools:** Node & npm, internet connection for downloading files and libraries, terminal, Chrome browser.  
**Setup (Offline):** Requirement loaded on compose page.
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | `Send` Button on Compose page | faded `send` button on compose page, Indicates user missing composing pattern. |  |  |  |
| 2 | `Check-Boxes` must be clicked for sending an email | All `/checkboxes` should be clicked/disappeared(`To`, `CC`, `Subject`, `Greetings`, `Message/body`, `Closing`) to activate `send` button.  |  |  |  |
| 3 | `Send` button activated | User can allow to send an email. |  |  |  | 

### Test #9 _(Jay)_
**Purpose:** To test [REQ 50] <br>
**Tools:**  Node & npm, internet connection for downloading files and libraries, Chrome. <br>
**Setup:** The Compose page is loaded and nothing else. <br>

| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Check some checkboxes but not all of them. | Checked checkboxes should disappear. | Identical | PASS |  |
| 2 | Scroll down to the send button. | A message should appear above the send button, suggesting the user to verify if all the checkboxes are checked. | Identical | PASS  |  |

### Test #10 _(Jay)_
**Purpose:** To test [REQ 51] <br>
**Tools:**  Node & npm, internet connection for downloading files and libraries, Chrome. <br>
**Setup:** The Compose page is loaded and nothing else. <br>

| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Check some checkboxes but not all of them. | Once checked, a checkbox disappears. | Identical | PASS  |  |
| 2 | Scroll down to the send button. | A message is displayed above the Send button, prompting the user to check the first unchecked checkbox, starting from the top of the Compose page. | Identical  | PASS |  |

### Test #11 _(Jay)_
**Purpose:** To test [REQ 52] <br>
**Tools:**  Node & npm, internet connection for downloading files and libraries, Chrome. <br>
**Setup:** The Compose page is loaded and nothing else. <br>

| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Click on any of the checkboxes.| Once checked, a checkbox disappears. |  Identical | PASS |  |