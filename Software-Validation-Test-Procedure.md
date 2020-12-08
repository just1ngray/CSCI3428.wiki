# Temporary Section
You should copy/paste this table for your tests
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Method | Expected Result |  |  |  |
***

# Offline Setup
Any test setup marked with (Offline) requires the user to first setup their development environment using the following sequence of terminal commands:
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

***

### Test #1 _(Justin)_
**Purpose:** To test [REQ 7]  
**Tools:** Node & npm, internet connection for downloading files and libraries, modern web browser like Chrome.  
**Setup (Offline):** Clear LocalStorage of the website by typing `localStorage.clear();` into the console.  
`P = { AddressBook, Compose, Dashboard, Inbox, Reply, SentItems, ViewEmail }`
| Step # | Method | Expected Result | Actual Result | PASS/FAIL | Comments |
|--------|--------|-----------------|---------------|-----------|----------|
| 1 | Go to the next page in `P` | The page should redirect to the login page |  |  |  |
| 2... | Repeat step 1 for every page in `P` | The page should redirect to the login page |  |  |  |