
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
* **Login:** allow users to log in to their personal accounts.
* **Create Volunteer Profile:** Allow volunteers to create their own profile page containing their picture, name, and additional information.
* **Edit Volunteer Profile:** Volunteers and Admin will have the ability to edit the volunteer profile page.
* **View Volunteer Profile:** Teachers, Parents, Volunteers and admin accounts will be able to view Volunteer profile accounts.
* **Approve Volunteer:** Admin will have the ability to approve a volunteer, which allows the volunteer to be stationed at checkpoints.
* **Create Checkpoint:** Admin will have the ability to create checkpoints along safe corridors routes.
* **Disable/Delete Checkpoints:** Admin will have the ability to disable/delete checkpoints.
* **Register Student:** Parents and Admin will have the ability to register a student, which allows for student attendance to be taken at checkpoints.
* **Checkpoint Attendance:** Volunteers will have the ability to mark students present at their checkpoints.
* **Mark School Arrival:** Teachers and Admin will be able to mark students present at school.
* **Redeem Prize:** Admin and Teachers will be allowed to redeem points from a student for prizes.
* **View Checkpoints:** Teachers, Parents, Volunteers, and Admin will have the ability to view the location of all checkpoints and what volunteer is stationed at each.
## Use Case Diagram for the system in correct UML notation, using Lucidchart.
![](https://i.imgur.com/T5RsXDu.jpg)
## Analysis Class Diagram for the system in correct UML notation, using Lucidchart.

## Security - specify the requirements, and security features you will provide.

Obviously, a major priority for us is keeping the locations of students secure. Location information on students, if not properly secured, can be leaked and unnecessarily put students in a dangerous situation.  This is our top priority and we will make sure that there is no way that this sensitive information could be leaked.

Also, we will need to ensure contact information is only accessible to the appropriate people.  We do not want to hand out our user’s contact information to anyone with potentially malicious intent.  This can be addressed by only allowing registered users to view volunteer accounts, or something along these lines.

## Backup and recovery - specify the requirements, and what you will implement.

We will be using Github for version management, backup, and recovery. All group members will be responsible for making sure to properly commit their changes to the proper branch.
