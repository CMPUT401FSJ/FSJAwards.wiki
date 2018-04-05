[Home](https://github.com/CMPUT401FSJ/FSJAwards/wiki)  


NOTE:  
* All headers contain a logout option (not including sub-windows)
* All headers contain a link to allow for the user to edit their information

## Login Section:
### Login Page:
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/LoginScreen.png)
  * The Login Page is where a user will land after following a link to this website or after they log out of their account.
  * The Page contains two text fields for logging in:
    * CCID
    * Password
  * The Page three buttons:
    * Login: Logs a user in and moves them to the appropriate home page.
    * Register: Brings the user to the Registration screen
    * Forgot Password: Brings the user to the Password Reset screen
button changes to "Login"
  * Login: Pressed to log in a user based on their ccid and password.
    *error displayed if mismatched credentials.
  * password: appears after the user presses the continue button. 

### Register Page:
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/RegisterScreen.png)
  * contains one text field, "Email" which takes sends a registration link to the email if it is associated with an FSJ user that has not yet accessed their account.
  * Error message displayed if the email is not associated with an account
  * Error message displayed if the email's account has already been accessed(registerd)


### Account Activation Page (choose program/password)
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/EmailLandingScreen.png)
  * Contains Two Password Fields to register a user with.
  * on activation the user is returned to the login page


## Adjudicator Section:

### Adjudicator Home Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/adjudicatorAwards.png)
  * Contains a list of all awards.
  * This list can be filtered.
  * Application list can be viewed by clicking an awards View link

### Adjudicator Applications Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/AdjudicatorApplicationslist.png)
  * Contains a list of applications to the associated award
  * an application's student's profile can be viewed by clicking their name
  * an application can be viewed by clicking the status link which displays if the coordinator has reviewed this application yet.

### Adjudicator Application View
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/AdjudicatorApplicationView.png)
  * Displays all information about the award and the student
  * allows the adjudicator to comment on the application and give it a rank from 1 - 5.
  * Only 1 application per award can have any of the ranks. 
  * buttons allow to return without saving changes, or save and rank the application.

## Coordinator Section:
On login the coordinator is brought to the Awards page. Links to the other pages for the coordinator are displayed above the banner along with a logout link.

### Awards
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/AwardsList.png)
  * This page displays a list of awards containing information about them as well as links to Activate, deactivate or delete awards, or add a new award.
  * A filter above the table allows the coordinator to filter the table. 
  * Clicking Edit will bring the coordinator to the associated awards page. 
  * Clicking the status link will bring the coordinator to a list of applications for the associated Award.
  * Clicking Add will bring the user to a new Award Page.

### Coordinator Award Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/CoordinatorAwardPage.png)
  * displays all information about a specific award.
  * Fields are editable for the coordinator to change.
  * a button allows an award to be saved for use, placing it in the Awards list, from the Manage Awards Tab.
  * Cancel button discards changes and returns to Manage Awards

### Applications List Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/Applicationslist.png)
  * displays a list of applications for the associated award.
  * A link in the table brings the coordinator to a students profile
  * A link in the table brings the coordinator to an application for review
  * Return to Awards brings the Coordinator back to the Awards list
  * View Archive shows a list of all archived awards
  * Archive applications removes all selected from the list and places them in the archive. 

### Application Review Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/coordinatorapplicationview.png)
  * Displays information about the award and student. 
  * buttons allow for marking the application reviewed and unreviewed and another for returning to the list of applications

### Manage Students Tab
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/studentlist.png)
  * Contains a filter for the list of students
  * Contains a list of all students in the system.
  * A new student can be created from hear or imported from file.
  * Profiles can also be deleted or edited from here.
  

### Manage Adjudicators Tab
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/adjudicatorslist.png)
  * Contains a filter for the list of adjudicators
  * Contains a list of all adjudicators in the system.
  * A new adjudicator can be created from hear.
  * Profiles can also be deleted or edited from here.

### Manage Committees Tab
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/committeeslist.png)
  * Contains a list of all Committees in the system.
  * A new committee can be created from hear.
  * committees can also be deleted or edited from here.

### Committee Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/AddCommitteeScreen.png)
  * Allows for the coordinator to name the committee
  * Allows for adjudicators to be assigned to multiple committees
  * Allows for awards to be added to only 1 committee. If an award is already associated with a committee it cannot be selected for another committee.

## Student Section:
### Student Home
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/StudentAwardListScreen.png)
  * Has a list of all awards that the student is eligible to apply for based on their profile
  * seperated into three sections:
    * New Awards, awards that are available to be applied for
    * In-progress awards, awards that have their progress saved and not completed.
    * Submitted Awards, awards that have been applied
  * the action button brings the student to the application page.

### Student Award Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/screens/StudentApplyScreen.png)
  * shows all information about the award and provides fields for the Student to enter their application information
  * The attachment section is only shown if the coordinator has allowed attachments
  * Only 1 attachment is allowed via an import button
  * If the Award is already submitted by the student, they may view this information but not edit it. They may instead unsubmit and then edit it in the in progress section
  * Click "save" sends this award to the in progress list and saves the information in the fields. 
  * Submit button, sends this award to the submitted list.



