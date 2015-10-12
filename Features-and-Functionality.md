# HTML Pages

* Login – SID and Password fields
* Register – First and Last name, E-mail, SID, Phone no, Undergrad/Postrad/Phd, 
* Home – Need to decide what goes on this page
* About – ^^
* Help - ^^
* Search Groups – Subject code, Year, Semester, Target Grade, join group button (instead of create group page, if search returns no results create a group from here?)
* My Groups – Table display of groups person is in?
* Profile – Change personal information
* Admin – Table display of pending requests

# PHP Pages

* Login – Validate fields and redirect to Home
* Register – Create student entry and redirect to Home 
* Search Groups – Query table as per selection criteria, join group sends request to group admin
* My Groups – Query group table for groups student is a member of
* Profile – Update table based on changes
* Admin – Update group table if accepting students, delete entry of a “pending” table where student is rejected
* Home/About/Help – depending what’s on these pages they may not need any php except to clear session when log out is clicked

# Database

* Student Table – SID, FName, SName, E-mail, PhoneNo, Level
* Group Table – GID, SID, Subject Name, Subject Code, Max Members, Semester, Year, Admin, Target Grade
* Unit Table -  Subject Name, Subject Code (do we need this? Could just have students manually add subject when creating group)

# CSS

* Styling for the whole site 

# Other

* Navigation bar
* Logout functionality – clear session and redirect to login
* Sessions – pages that require updating, inserting or querying tables based on user will need to have SID passed to them via sessions

