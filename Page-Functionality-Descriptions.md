[Home](https://github.com/CMPUT401FSJ/FSJAwards/wiki)  


NOTE:  
* All headers contain a logout option (not including sub-windows)
* All headers contain a link to allow for the user to edit their information

## Login Section:
### Login Page:
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/LoginMockup.png)
  * The Login Page is where a user will land after following a link to this website or after they log out of their account.
  * The Page initially contains a text field for logging in:
    * CCID
  * The Page contains a single button:
    * Continue: Checks the CCID against the database
      * If the CCID is not recognised a error is displayed.
      * If the CCID is recognised but the person has not logged in before. they are taken to a new page.
      * If the CCID is recognized and the person has logged in before display a new text field "password, and the button changes to "Login"
  * Login: Pressed to log in a user based on their ccid and password.
    *error displayed if mismatched credentials.
  * password: appears after the user presses the continue button. 
  

### Register Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/RegisterMockup.png)
  * Contains text fields for registration of a new account:
    * First Name
    * Last Name
    * Student ID
    * E-mail
    * year of study
    * (more could be added)
  * A drop down menu will display all available programs
    * Field 1: used by everyone
    * Field 2: to be used by prospective students
  * 2 buttons
    * Register (checks credentials and acts appropriatly)
    * Cancel (returns to login screen with nothing changed)


## Adjudicator Section:

### Adjudicator Home Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/AdjudicatorHome.png)
  * Contains a list of all the Awards that have been assigned to this adjudicator.
  * Every element of this list, contains the:
    * Name of the Award
    * Date of committee meeting (?)
    * Button to View the Awards Details (Brings user to the Adjudicator Award Page)

### Adjudicator Award Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/AdjudicatorAwardsPage.png)
  * Contains a "return" button, linking to Adjudicator Home Page.
  * Contains All the information about the award associated with the page.
  * Contains a list of applications for the given reward.
  * Every element of the list contains:
    * The name of the applicant
    * A button to view the Applications details (opens a sub-window that displays all information of the application)
      * In turn this window will include:
        * A link to any of the applicants submitted document.
        * all the information included in the application.
        * A list of the current adjudicators existing comments
        * The elements of this list should include a editable text field of the comment itself, an ability to delete the comment, or to save any changes to it. 
        * An empty text field prompts the adjudicator for a new comment, a button beside this allows this comment to be saved to the list of comments. 
        * a button to return to the Adjudicator Award Page.

## Coordinator Section:
The Coordinator is immediately presented with two tabs, the Manage Awards Tab, and the Manage Users Tab. By clicking on one or the other the Coordinator can easily switch between major responsibilities.

### Manage Awards Tab
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/ManageAwardsTab.png)
  * The coordinator is presented with a list of all awards which are assigned types: Active, Inactive, or Awaiting Judgement.  
  * This list has a drop down menu that allows for various filters (TBD)
  * This lists elements contain the award's:
    * name
    * open/close dates
    * status (Active, Inactive, Awaiting Judgement)
    * A check box to select the award
  * The page includes a button to create a new award (this will go to the Coordinator Award Page, with no fields filled in).
  * A button to edit all selected awards.
    * if more than one is selected the Multiple Awards Sub-Window is opened.
      * This window allows for the mass activation, and deactivation of awards. 
      * This also allows for the mass changing of Start/End dates of awards.
      * Start Dates should be allowed to be set to none, so as to allow for only manual activation.
    * If only one award is selected the Coordinator Award Page is opened to allow for detailed editing of the award.

### Coordinator Award Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/Coordinator%20Awards%20Page.png)
  * displays all information about a specific award:
    * description of award
    * amount earned if award is won
    * requirements
    * the sponsor
    * if the award requires an attachment and what that is
    * open/close dates
  * buttons allow the coordinator to activate, deactivate the award right now or delete the award.
  * a button allows an award to be saved for later, placing it in the Awards list, from the Manage Awards Tab
  * Their is a list that shows all current applications to the award
    * Shows name of the Student
    * has a button to view the application in a sub window
      * shows all information about the application and the attached documents can be viewed, but not downloaded.
      * has a button to return to the award page
    * every application has a check box on it
    * A button "select Winners" awards the award to all selected applicants
      * Notifies winners
      * Sets the Award to innactive
      * Removes adjudicators from the award
      * Archives the applications 
  * Their is a list that shows current adjudicators for the award
  * a return button to move to the previous screen

### Manage Users Tab
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/ManageUsersTab.png)
  * Contains a list of all Users in the system
  * This list can be filtered by Adjudicator or Student
  * Every element of the list contains the name of the User and their user type as well as a button to view profile.
  * View Profile buttons bring to the Coordinators view of the user (Student Profile Page or Adjudicator Profile Page)
  * A button exists to create a new Adjudicator

### Coordinator Adjudicator Profile Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/CoordinatorAdjudicatorPage.png)
  * Contains all information about an adjudicator (this information is blank on a new adjudicator and can be edited by the coordinator or adjudicator after they have access to their page):
    * name
    * e-mail
    * (more ?)
  * Shows two parallel lists, one of this adjudicators assigned awards and one of awards that can be assigned.
  * Buttons exist to move awards between the two lists
  * Adjudicators profiles can be deleted from a button here.
  * "Return" button moves back to the Manage Users Tab.

### Coordinator Student Profile Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/CoordinatorStudentPage.png)
  * This contains all information about a students profile (name, email, student id, year, program, more?)
  * Exact Functionality of this page is to be determined.
  * contains a button to return to Manage Users Tab

## Student Section:
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/StudentHome.png)
  * The student is given three tabs: in-progress awards, available awards, submitted awards.

### Available Awards Tab
  * Has a list of all awards that the student is eligible to apply for based on their profile
  * List contains:
    * name of the award
    * The Open/Close date of the awards
    * amount possible winning
    * A button to see further details on an award (moves Student Award Page)

### In Progress Awards Tab
  * Has a list of all awards that the student has saved an application for but not submitted
  * List contains:
    * name of the award
    * The Open/Close date of the awards
    * amount possible winning
    * A button to see further details on an award (moves Student Award Page)

### Submitted Awards Tab
  * Has a list of all awards that the student has submited
  * List contains:
    * name of the award
    * The Open/Close date of the awards
    * amount possible winning
    * A button to see further details on an award (moves Student Award Page) 
  * Has an option to "un-submit" an award and move it back to the in-prgress tab

### Student Award Page
![](https://raw.githubusercontent.com/CMPUT401FSJ/FSJAwards/master/doc/UserInterface/Mockups/StudentAwardPage.png)
  * shows all information about the award and provides fields for the Student to enter their application information
  * The attachment section is only shown if the coordinator has allowed attachments
  * Only 1 attachment is allowed via an import button
  * If the Award is already submitted by the student, they may view this information but not edit it.
  
  * Click "return" sends the user back to the student home page and does not save information, if no information is added to the fields the award is not sent to the in-progress list.
  * Click "save" sends this award to the in progress list and saves the information in the fields.
  * Any closing of the browser without using the return button will do the same as the save button. 
  * Submit button, sends this award to the submitted list.
  * "Delete Application" button allows the application to be removed from the in-progress list. 



