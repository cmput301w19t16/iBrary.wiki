# Major User Stories Done for Project Part 4:

*Must have some server connectivity 

Each “job” is associated with a priority number such that all jobs with a lower priority number need to be done before the jobs with higher numbers can be done.
 
## Version 0.1: Make users and books

### Book class:
Priority = 1
Story points: 4

**Description**
When this is implemented we will be able to create book objects which fit the requirements. Helpful for testing our software at different stages, otherwise tests won’t really work. 

**US 01.03.01**
Story point value: 1

     Test cases: getStatus(), setStatus()
     Back-end: Book class needs status.
     Front-end: Book page needs to display status. 


**US 01.06.01**
Story point value: 3

     Test-cases: getTitle(), setTitle(), getISBN(), setISBN(), getAuthor(), setAuthor()
     Back-end: Book class needs title, isbn, and author, and they need to be changeable by the book owner.
     Front-end: view book activity needs an edit button, which takes the user to an edit page.

### User class:
Priority = 2
Story points: 10

**Description** 
When this is implemented we will be able to create user objects. The user will allow us to a medium to access books, personal libraries, borrow requests, etc for testing.

**US 01.04.01**     
Story point value: 1     

     Test cases: getOwnedBooks(), getPossessor(), getDescription(), getStatus()
     Back-end: User has a list of owned books, each book keeps track of who has it.
     Front-end: Recyclerview of all of a user's books and their information.

**US 01.05.01**     
Story point value: 2

     Test cases: getOwnedBooks(), filterByStatus()
     Back-end: A method which takes a list of books and returns a list of the books which have a certain status.
     Front-end: Button which lets user filter by status on view books list activity.

**US 02.01.01**
Story point value: 1

     Test cases: setUserName(), getUserName(), checkValidUserName(), setEmail(), getEmail(), setPhoneNumber(), getPhoneNumber().
     Back-end: User class that keeps track of user information, including name and contact information.
     Front-end: Activity for making a user profile.

**US 02.02.01**     
Story point value: 3

     Test cases: setEmail(), setPhoneNumber()
     Back-end: functions which update a user's contact information.
     Front-end: An edit button on a user's profile which takes the user to their account so they can update information.

**US 06.03.01**     
Story point value: 3

     Test Cases: getBorrowedList()
     Back-end: user class needs to keep track of what books it has borrowed.
     Front-end: user activity needs a button to take the user to an activity lister a user's borrowed books.

## Version 0.2: Add scanner functionality

**Scanning functionalities:**          
priority = 2          
Story Points: 45

**Description**
Once this is implemented, users will be able to scan books to get their ISBN. We can use this in later stages to scan books for borrowing or adding its ISBN to the library.
*note that this section will probably be a lot easier once we implement the scanning functionality once. After we know how to scan something, the rest of the story point values become closer to a 3 or 5*

**US 01.02.01**     
Story point value: 13

     Test Cases: openCamera(), getInfoFromScan(), getBookByISBN(), getBookInstanceByUsers()
     Back-end: Need scanning library to interpret camera input, need to be able to find a book based on ISBN, need to be able to get a specific instance of a book belonging to a user based on who borrowed it.
     Front-end

     US 06.01.01     Story point value: 8
     US 06.02.01     Story point value: 8
     US 07.01.01     Story point value: 8
     US 07.02.01     Story point value: 8

Prototype 3: Add books to a user’s library

Maintaining personal library:	          priority = 3          Story Points: 6
When this is done we should be able to associate a list of books to a user, and actually add those books to the list. We will have create a library class and modify the user and book objects to link with this new class. 

     US 01.01.01     Story point value: 5
     US 01.07.01     Story point value: 1

Prototype 4: Use geolocation and implement search

Geolocation:          priority = 3          Story Points: 26
This lets us make borrowing and searching proximity based so that you don’t end up getting borrow requests from halfway across the world.

     US 09.01.01     Story point value: 13
     US 09.02.01     Story point value: 13

Search functionality:          priority = 4          Story Points: 16
When this is implemented, users will be able to search for books and other users so that they can begin sharing books. We will have to integrate this functionality by adjusting user and book objects.

     US 02.03.01     Story point value: 3
     US 03.01.01     Story point value: 8
     US 03.02.01     Story point value: 5

Prototype 5: Borrow books

Borrow requests:          priority = 4          Story Points: 25
When this is implemented, a user will be able to request books, accept/decline borrow requests, view necessary notification to facilitate this process.

     US 04.01.01     Story point value: 3
     US 04.02.01     Story point value: 2
     US 04.03.01     Story point value: 5
     US 04.04.01     Story point value: 2
     US 05.01.01     Story point value: 2
     US 05.02.01     Story point value: 1
     US 05.03.01     Story point value: 5
     US 05.04.01     Story point value: 5


User Stories Completed for Project Part 5:
Prototype 6: Share photos

Photo sharing:          priority = 1          Story Points: 19
When this is implemented, the user will be able to upload and download photos using our application. This will build upon the book objects as they will be now be associated with an image.

     US 08.01.01     Story point value: 8
     US 08.02.01     Story point value: 8
     US 08.03.01     Story point value: 3

Prototype 7A: Forums

Discussion forum:          priority = 2          Story Points: 42
When this is implemented, the user will be able to use a forum for each book. The forum lets users view and make posts including text and photos. 

     US 10.01.01     Story point value: 21
     US 10.02.01     Story point value: 21

Prototype 7B: Friends

Friend functionality:          priority = 2          Story Points: 34
When this is implemented, users will be able to add and remove friends, view a list of friends, and see the activity of their friends. This builds upon the functionality of users, as now we will have users will be interlinked.

     US 10.03.01     Story point value: 8
     US 10.04.01     Story point value: 13
     US 10.05.01     Story point value: 8
     US 10.06.01     Story point value: 5