
## An engaging description of the project and the value it will add.

Our project, Let’s Walk!, through our variation of the “walking school bus” concept, seeks to provide a simple and straightforward way to get children to school each and every day.  Through our intuitive application design, easy to use user interfaces, and simple concept, we believe our application will be valuable to each stakeholder by enhancing participating children’s ability to learn more effectively by being present in school every day.

## A discussion of the social, economic and real-world issues that must be addressed for the project to deliver value, and how the group will do this.

A clear social issue that needs to be addressed in order for this project to gain any traction is the lack of trust in the Trenton Public Schools community.  To address this, a goal of ours is to implement some chat functionality between parents and volunteers.  We believe having a system that fosters communication will directly help parents build trusting relationships with other parents and volunteers within their community.

We also understand that not everyone has a cell phone, and that could be an economic hurdle that could cause the project to be used less than we hope. In an attempt to address this, we have decided to create a web-based application that should be accessible through a mobile browser as well.  We think this is the best solution because we believe access to a computer is more common than access to a smartphone.  With this solution, people without access to a smartphone will still be able to utilize our system while allowing those with a smartphone to use the system on their choice of platform. It also bypasses the need for multiple versions of the app to be developed; if it were a native mobile app, we would either have to develop both an iPhone and Android compatible version, or risk halving the potential user base. Neither of those options are particularly desirable given our timeframe and resources.

## A description of the feedback you have received from project stakeholders, and an explanation of why you have chosen not to follow some requests or suggestions, if applicable.

Throughout our elaboration on this project there are aspects that have remained constant throughout the entire process and some aspects that have changed or differed from the original request.

Initially, an application that tracked individual students in real time was requested. We decided to diverge slightly from this idea due to complexity and security issues with this.   We believe it is safer and more efficient to go with an idea that meets the same end result and also provides some more security for students. 
It was expressed by Mr. Armstead Johnson that he believed open communication was a good approach to the issue of trust in the community.  He also expressed approval of the profile system proposed, as it provides a transparent representation of each volunteer.  Because of this approval from Mr. Johnson, we have decided to keep these aspects of the project.

## Legal issues - specify which laws will impact the implementation or use of the system.

Ideally, we won’t run into too many legal issues with the current state of our project. We cut the idea of implementing a live tracking system early on for the sake of both practicality and safety and security, also helping us to avoid any of the potential legal hurdles that may have hindered us should we have explored that route further. Given that our application will bear heavily on school-aged children, safety and security are of the utmost concern. 

The biggest legal issue we may encounter relate to privacy; namely that of the volunteers. As they will have a profile, certain details will be publicly available to all users. Ideally, the vetting of volunteers will be handled by Mercer Street Friends before the volunteers are added to our system. As such we will not be dealing with any particularly sensitive data in our app. We will only store what is immediately relevant. Any legal or personal data will be processed by MSF before volunteers are added to our app. Even as such, we will likely have a consent protocol in place to ensure that volunteers allow the info we do display to be shown.

## Detailed (step-by-step) Use Case Descriptions for all the use cases you will implement.
**Login: **
	**Primary Actor:** Volunteers, Teachers, Parents, Admin
	**Goal in context:** allow users to log in to their personal accounts.
	**Preconditions: **Provide correct username and password, and not currently logged in
	**Trigger:** Login button on main page of web app
	**Scenario: **
1. Volunteers, Teachers, Parents, or Admin
2. Users type in username and password
3. Users press the log in button
	**Exceptions:**
1. ID or password is incorrect
**	Open Issues:**
1. What happens if the user forgets their password
	
**Edit Volunteer Profile: **
	**Primary Actor:** Volunteers
	**Goal in context:** Allow volunteers to edit their own profile page containing their picture, name, and additional information.
	**Preconditions:** Loged in to voluneteer account
	**Trigger:** press the edit profile button
	**Scenario: **
1. Volunteer successfully logs into their account.
2. The volunteer presses the edit profile button.
**	Exceptions:**
1. Volunteer failed to log in
2. User does not have a volunteer account
**	Open Issues:**
1. What is stopping volunteers from posting potentially harmful content on their profile?
2. Should the admin have to approve volunteer profiles?

**View Volunteer Profile: **
	**Primary Actor:** Teachers, Parents, Volunteers and admin
**	Goal in context: **Teachers, Parents, Volunteers and admin accounts will be able to view Volunteer profile accounts.
	**Preconditions: **User must be logged in
	**Trigger: **Pressing “Volunteers” button
	**Scenario: **
1. User successfully logs in
2. User presses “Volunteers” button
**	Exceptions:**
1. User fails to log in 
**	Open Issues:**
1. Should all users have the ability to see the full list of volunteers for their school or should the list be limited to volunteers relevant to each user?

**Approve Volunteer: **
	**Primary Actor: **Admin
**	Goal in context: **Admin will have the ability to approve a volunteer, which allows the volunteer to be stationed at checkpoints.
**	Preconditions: **Volunteer account has been created
**	Trigger: **Admin presses “Approve” button in the volunteers profile
**	Scenario: **
1. Admin successfully logs in
2. Admin presses “view pending volunteers” button
3. Admin selects and views volunteer profile within the pending list
4. Admin presses “Approve” button in the volunteers profile
**	Exceptions:**
1. Admin fails to log in
2. There are no pending volunteers
**	Open Issues:**
1. Should admin be the only person to determine if a volunteer is responsible and with good intentions?

**Create Checkpoint: **
	**Primary Actor: **Admin 
**	Goal in context: **Admin will have the ability to create checkpoints along safe corridor routes.
**	Preconditions: **Route has been determined
**	Trigger: **Admin chooses “Create Checkpoint” button
**	Scenario: **
1. Admin logs in successfully
2. Navigates to the “Create Checkpoint” button
3. Fills in relevant information for the given checkpoint (location, etc)
**	Exceptions:**
1. Admin fails to log in
2. Given location is out of range of the safe corridor
**	Open Issues:**
1. What is preventing people with bad intentions from finding and targetting the checkpoint locations?

**Disable/Delete Checkpoints: **
	**Primary Actor: **Admin
**	Goal in context: **Admin will have the ability to disable/delete checkpoints.
**	Preconditions: **Checkpoint has been created
**	Trigger: **
**	Scenario: **
1. Admin successfully logs in
2. Admin navigates to the Checkpoint Edit page
3. Selects the appropriate checkpoint
4. Chooses to disable/delete the checkpoint
**	Exceptions:**
1. Admin fails to log in
**	Open Issues:**
1. How will deleting an intermediate checkpoint affect overall routing?

**Register Student: **
**Primary Actor: **Parent, Admin
	**Goal in context: **Parents and Admin will have the ability to register a student, which allows for student attendance to be taken at checkpoints.
	**Preconditions: **Parent/Admin is logged in to a valid account
	**Trigger: **User chooses the “Register Student” page
	**Scenario: **
1. Parent/Admin logs in
2. Choses “Register Student”
3. Fills in pertinent information for the student account
**	Exceptions:**
1. Parent/Admin fails to log in
**	Open Issues:**
1. How to validate student information being entered by user?

**Checkpoint Attendance: **
	**Primary Actor: **Volunteer
**	Goal in context: **Volunteers will have the ability to mark students present at their checkpoints.
**	Preconditions: **Volunteer is at the checkpoint
**	Trigger: **Volunteer selects the student and chooses “Arrived at Checkpoint”
**	Scenario: **
1. Volunteer logs in
2. Navigates to the roster of students for their checkpoint
3. Finds the student
4. Marks “Arrived at Checkpoint”
**	Exceptions:**
1. Volunteer fails to log in
2. Student does not have a profile
3. Student is not included in their route roster
**	Open Issues:**
1. Should each volunteer have the full roster of students, or only those forecasted to pass their checkpoint?

**Mark School Arrival: **
	**Primary Actor: **Teachers and Admin
**	Goal in context: **Teachers and Admin will be able to mark students present at school.
**	Preconditions: **Successfully logged onto a teacher or admin account, must have students registered in the system, and the student must not previously be marked present.
**	Trigger: **Teacher or Admin press the “present” button on a student.
**	Scenario: **
1. Teacher or Admin successfully login
2. View the list of students registered
3. Press the “Present” button on students that are present.
**	Exceptions:**
1. Teacher or Admin Failed to successfully login
2. No students are registered
3. All students are already marked present
**	Open Issues:**
1. Should a student be able to be marked present if the student did not check in at a check point?

**Redeem Points: **
	**Primary Actor: **Admin and Teachers
**	Goal in context: **Admin and Teachers will be allowed to redeem points from a student for prizes.
**	Preconditions: **Successfully logged onto a teacher or admin account, student has accumulated points.
**	Trigger:  **Enter how many points to redeem then press the “redeem” button
**	Scenario: **
1. Successfully logged onto a teacher or admin account
2. Navigate to the roster of students
3. Select student name
4. Enter number of points to be redeemed
5. Press the “redeem” button
**	Exceptions:**
1. Teacher or Admin Failed to successfully login
2. No registered students
3. Student have no points accumulated
**	Open Issues:**
1. Should there be a way to keep track of the students points history.

**View Checkpoints: **
	**Primary Actor: **Teachers, Parents, Volunteers, and Admin
**	Goal in context: **Teachers, Parents, Volunteers, and Admin will have the ability to view the location of all checkpoints and what volunteer is stationed at each.
**	Preconditions: **Must be logged into account, checkpoints must be present in the system, volunteers must be assigned to checkpoints.
**	Trigger: **User chooses the “Route Map” button
**	Scenario: **
1. User logs in
2. Chooses “Route Map”
3. Can select checkpoints as nodes on map
4. Picking a checkpoint will display the profile of the assigned volunteer
**	Exceptions:**
1. Login failure
2. Checkpoints have not yet been determined
3. Checkpoints have not yet been assigned to volunteers
**	Open Issues:**
1. Should users see the whole profile, or just the name of the volunteer?
2. Would parents see all checkpoints on all branches of the route, or just the part their child will traverse?

**Add Points:**
	**Primary Actor: **Admin
**	Goal in context: **Admin will have the ability to add points to a student
**	Preconditions: **Admin successfully logged in, and student is registered.
**	Trigger: **Admin enters amounts of points then presses “add points” button
**	Scenario: **
1. Admin Successfully logs in
2. Navigates to the student roster
3. Selects a student
4. Enters the amount of points to add
5. Presses “add points” button
**	Expectations: **
1. Admin fails to login
2. Student is not registered
**	Open Issues:**
1. Should there be a text field to log a reason for why admin is adding points

## Use Case Diagram for the system in correct UML notation, using Lucidchart.
![](https://i.imgur.com/T5RsXDu.jpg)
## Analysis Class Diagram for the system in correct UML notation, using Lucidchart.

## Security - specify the requirements, and security features you will provide.

Obviously, a major priority for us is keeping the locations of students secure. Location information on students, if not properly secured, can be leaked and unnecessarily put students in a dangerous situation.  This is our top priority and we will make sure that there is no way that this sensitive information could be leaked.

Also, we will need to ensure contact information is only accessible to the appropriate people.  We do not want to hand out our user’s contact information to anyone with potentially malicious intent.  This can be addressed by only allowing registered users to view volunteer accounts, or something along these lines.

## Backup and recovery - specify the requirements, and what you will implement.

We will be using Github for version management, backup, and recovery. All group members will be responsible for making sure to properly commit their changes to the proper branch.
