# Index:
<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#division-of-labor-project-part-4"> Division of Labor: Project Part 4</a>

<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-01-make-users-and-books">     Version 0.1: Make Users and books</a>

<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-02-add-scanner-functionality">Version 0.2: Add scanner functionality</a>

<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-03-add-books-to-a-users-library">Version 0.3: add books to a user's library</a>


<a href=""></a>
     <a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-10-borrow-books">Version 1.0: borrow books</a>

<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#division-of-labor-project-part-5"> Division of Labor: Project Part 5</a>

<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-04-use-geolocation-and-implement-search">Version 0.4: user geolocation and implement search</a>

<a href=""></a>
     <a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning/_edit#version-11-share-photos">Version 1.1: share photos</a>

<a href=""></a>
<a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-12-forums">Version 1.2: forums</a>

<a href=""></a>
     <a href="https://github.com/cmput301w19t16/iBrary/wiki/Release-Planning#version-20-friends">Version 2.0: Friends</a>

<a href=""></a>
     <a href=""></a>
     
# Division of Labor: Project Part 4
*Note: as tasks and milestones are accomplished, these subdivisions may evolve. See Also: [Milestones](https://github.com/cmput301w19t16/iBrary/milestones) and [Projects](https://github.com/cmput301w19t16/iBrary/projects)
## Subdivision DATABASE: Delaney/Skye
### Responsibilities:
- Create a Searchable database of books by ISBN, including a minimum of Author and Title. (See [Searching for Books](https://github.com/cmput301w19t16/iBrary/milestone/1))
- Create a Searchable Database of Users containing usernames and list of book instances owned by those users. (See [Sign Up/ Login](https://github.com/cmput301w19t16/iBrary/milestone/4))
- Create a Search Interface to be implemented by multiple classes within the app.  (See [Searching for Books](https://github.com/cmput301w19t16/iBrary/milestone/1))
- Integrate geo location software (See [Request/Accept Activity](https://github.com/cmput301w19t16/iBrary/milestone/6))
### Deadlines:
- Book Database: Friday March 1st
- User Database: Sunday March 3rd
- Search Interface: Wednesday March 6th
- Geo location: Sunday March 10th

### Interactions:
- Collaborate with LIBRARY on adding, reviewing and retrieving book data 
- Collaborate with USER class during Login/Sign-up operations.
- Collaborate with BOOK and USER implementing geo location data.

## Subdivision USER: Revan/Alex
### Responsibilities: 
- Create an activity to allow new users to sign up (See [Sign Up/Login](https://github.com/cmput301w19t16/iBrary/milestone/4))
- Create an activity to allow users to login (See [Sign Up/Login](https://github.com/cmput301w19t16/iBrary/milestone/4))
- Create a user profile page (See [View/Edit User Profile](https://github.com/cmput301w19t16/iBrary/milestone/8))
- Create an activity to view notifications (See [Notification Activity](https://github.com/cmput301w19t16/iBrary/milestone/7))

### Deadlines:
- Sign up/ Login Sunday, March 3rd
- Profile Page Sunday March 3rd
- View Notifications Sunday March 10th

### Interactions:
- Work with LIBRARY on requesting/accepting owned books
- Work with DATABASE on signing up users and saving user information. 

## Subdivision LIBRARY: Daniela/Nick
### Responsibilities: 
- create book list view (See [Add and Remove Books](https://github.com/cmput301w19t16/iBrary/milestone/5))
- create book profile page (See [Add and Remove Books](https://github.com/cmput301w19t16/iBrary/milestone/5))
- Create activity to add, remove, and edit books (See [Add and Remove Books](https://github.com/cmput301w19t16/iBrary/milestone/5))
- implement scanner function to get book data. (See [Add and Remove Books](https://github.com/cmput301w19t16/iBrary/milestone/5))
- implement scanning function to check in / check out books (See [Check in/Check out](https://github.com/cmput301w19t16/iBrary/milestone/3))

### Deadlines:
- Book profile page Friday March 1
- Edit book Profile Sunday March 3rd
- Scanner Functionality Sunday March 10th
### Interactions:
- Work with USER on request/ accepting personal books
- Collaborate with DATABASE and USER adding personal books to the database
- Work with DATABASE on viewing a list of books that matches search terms 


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
When this is implemented we will be able to create user objects. The user will allow access to books, personal libraries, borrow requests, etc for testing.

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

### Scanning functionalities:          
priority = 2          
Story Points: 45

**Description**
Once this is implemented, users will be able to scan books to get their ISBN. We can use this in later stages to scan books for borrowing or adding its ISBN to the library.
*note that this section will probably be a lot easier once we implement the scanning functionality once. After we know how to scan something, the rest of the story point values become closer to a 3 or 5. UPDATE: Scanning activity implemented, but does not retreive info using this. 

**US 01.02.01**     
Story point value: 13

     Test Cases: getInfoFromScan(), getBookByISBN(), getBookInstanceByUser()
     Back-end: Need to implement a scanning library to interpret camera input, need to be able to find a book based on ISBN, need to be able to get a specific instance of a book belonging to a user based on who borrowed it.
     Front-end: Need a button to get to the scan activity on the add book activity.

**US 06.01.01**     
Story point value: 8

     Test cases: setStatus(), getBookByISBN(), getBookInstanceByUser(), getInfoFromScan()
     Back-end: Need to be able to get a specific book instance based on user and isbn. Need to be able to change the status of a book to borrowed.
     Front-end: Book lend activity needs to have a button which takes the lender to the scan book activity.

**US 06.02.01**     
Story point value: 8

     Test-cases: getBookByISBN(), setPossessor(), setBookExchangeStatus()
     Back-end: Need to be able to get a specific book instance based on user and isbn.
     Front-end: Book lend activity needs to have a button which takes the borrower to the scan book activity.

**US 07.01.01**     
Story point value: 8

     Test-cases: getBookByISBN(), setStatus()
     Back-end: need to update the book's status automatically when it is returned.
     Front-end: need a button on the book lend activity which takes the borrower to the scan book activity.

**US 07.02.01**     
Story point value: 8

     Test-cases: getBookByISBN(), setPossessor(), setBookExchangeStatus()
     Back-end: book status and bookexchange status should automatically update when a book is returned.
     Front-end: need a button on bookexchange activity which takes lender to scan book activity.


## Version 0.3: Add books to a user’s library

### Maintaining personal library:	          
priority = 3          
Story Points: 6

**Description** 
When this is done we should be able to associate a list of books to a user, and actually add those books to the list.

**US 01.01.01**
Story point value: 5

     Test-Cases: addBook(), setTitle(), setISBN(), setAuthor()
     Back-end: each book instance should keep track of its description, and we should keep track of books associated to a user in a list.
     Front-end: add a button to a user's own page which takes them to the addBook activity.

**US 01.07.01**     
Story point value: 1

     Test-cases: removeBook()
     Back-end: a user should be able to remove a book from their books.
     Front-end: a button on a book's instance information activity which removes the book from the user's library.


**US 03.01.01** 
Story point value: 8

     Test-cases: getBooksByStatus(), getMasterBookByDescription(), getBookByISBN()
     Back-end: search should find masterbooks by

**US 03.02.01** 
Story point value: 5

     Test-cases: getOwner(), getStatus(), getISBN(), getTitle(), getAuthor()
     Back-end: Each book instance needs to keep track of description, status, and owner.
     Front-end: when displaying the books in the search activity, we need to show the book's description, as well as its owner and status.

## Version 1.0: Borrow books

### Borrow requests: 
Priority = 4 
Story Points: 25

**Description**
When this is implemented, a user will be able to request books, accept/decline borrow requests, view necessary notification to facilitate this process.

**US 04.01.01** 
Story point value: 3

     Test-cases: BorrowRequest()
     Back-end: User should be able to make a borrowrequest for an available book.
     Front-end: The book instance activity needs a button which will create a borrowrequest.

**04.02.01** 
Story point value: 2

     Test-cases: getRequestedBooks(), getTitle(), getAuthor(), getISBN(), getOwner().
     Back-end: BorrowRequests should keep track of the book and the book owner, so that it can retreive information from it.
     Front-end: View my library activity will display all books that don't belong to a user but the user has either borrowed or requested. The user can choose to only see their requests or borrowed books on this menu.

**US 04.03.01** 
Story point value: 5

     Test-cases: getNotifications()
     Back-end: A user's profile should keep track of all of their notifications, and when a request is made, a notification associated with that request should be sent to that user.
     Front-end: The user profile should have a button taking them to the view notifications activity, where a recyclerview displays all of the notifications of that user.

**US 04.04.01** 
Story point value: 2

     Test-cases: getRequests()
     Back-end: Each book instance should keep track of all requests to borrow it.
     Front-end: On the view book page, the owner of the book should see a recyclerview displaying a list of requests for the book.

**US 05.01.01** 
Story point value: 2

     Test-cases: Accept(), Deny(), getRequests(), BookExchange()
     Back-end: When a borrow request is accepted, all of the other requests should be denied, and the requesters notified.
     Front-end: The view borrow request activity should have an accept request button.

**US 05.02.01** 
Story point value: 1

     Test-cases: Deny(), getRequests()
     Back-end: When a book request is denied, the requester should be notified.
     Front-end: The view borrow request activity should have a deny request button.

**US 05.03.01** 
Story point value: 5

     Test-cases: Notification(), getNotifications()
     Back-end: When a borrow request is accepted, an associated notification should be sent to the borrower.
     Front-end: Notifications for accepted book requests should appear in the borrower's view notifications activity.

**US 05.04.01** 
Story point value: 5

     Test-cases: getTitle(), getISBN(), getAuthor(), getOwner(), getBorrowedBooks(), getBooksByStatus()
     Back-end: A user object should keep track of all books they are borrowing or which have been accepted. They can toggle which ones they see in this list by pushing a button.
     Front-end: On a user's profile, the owner of the profile can press a button which takes them to the view borrowed books activity. This activity has a list of books which are accepted and borrowed by the user. They can filter out accepted or borrowed with a button.

# Division of Labor: UPDATED Project Part 5
*Note: as tasks and milestones are accomplished, these subdivisions may evolve.
## Subdivision DATABASE: Delaney/Skye
### Responsibilities:
- Photos added to storage
- User Search

### Deadlines:
- March 11th Photos stored in database, new Forums created for masterbook in database 
- March 21st Implement user search
- March 28th Final Code Review

### Interactions:
- Collaborate with LIBRARY on adding individual photos to books
- Collaborate with USER on searching for and adding friends
- Collaborate with USER and LIBRARY Creating class Forum


## Subdivision USER: Revan/Alex
### Responsibilities: 
- User profile photo
- Home Feed/ notifications
- Friend Requests/ Friend Lists 
- Posting on forums

### Deadlines:
- March 11th Photo added to profile, view friend list and add friend activities
- March 21st Create forum and post to forum Activities
- March 28th Final Code Review

### Interactions:
- Collaborate with 

## Subdivision LIBRARY: Daniela/Nick
### Responsibilities: 
- Forums for a book

### Deadlines:
- March 11st Create individual forum for each master book
- March 21st Create posts and enable users to create multiple different threads of posts
- March 28th Final code Review

### Interactions:
- Collaborate with DATABASE to store user photos
- Collaborate with USER and DATABASE to create new Forum for a particular ISBN 

# User Stories Completed for Project Part 5:

## Use geolocation and implement search

### Geolocation:
priority = 3
Story Points: 26

**Description**
This lets us make borrowing and searching proximity based so that you don’t end up getting borrow requests from halfway across the world.

**US 09.01.01 ** 
Story point value: 13

     Test-cases: setLocation(), getLocation()
     Back-end: need to implement google maps libraries, and keep track of locations in the book exchange object.
     Front-end: need a button on the book exchange activity which takes the book owner to a google maps activity so that they can choose a location to meet.

**US 09.02.01** 
Story point value: 13

     Test-cases: findLocation()
     Back-end: need to implement google maps libraries so that we can punch in a location and have google maps drop a pin on that location.
     Front-end: the borrower should see a google maps widget with the exchange location pinned in the book exchange activity.

### Search functionality: 
Priority = 4 
Story Points: 16

**Description** 
When this is implemented, users will be able to search for books and other users so that they can begin sharing books. We will have to integrate this functionality by adjusting user and book objects. 

**US 02.03.01** 
Story point value: 3

     Test-cases: findUserById(), getUserName(), getUserContactInformation()
     Back-end: need to be able to search for a username and find that user, and then go to their profile page.
     Front-end: search bar should take user input and return a matched user in a recyclerview. The searcher should be able to tap on the user to go to the displayUser activity.

## Version 1.1: Share photos

### Photo sharing: 
Priority = 1 
Story Points: 19

**Description** 
When this is implemented, the user will be able to upload and download photos using our application. This will build upon the book objects as they will be now be associated with an image. UPDATE: Photos can be taken in app. What remains is uploading photos to Database. 

**US 08.01.01** 
Story point value: 8

     Test cases: addImage()
     Back-end: only the owner of the book is allowed to add an image 
     Front-end: need a button on the book’s cover photo (if there is no image) that should take the user to their camera and the picture they take becomes the new image


**US 08.02.01** 
Story point value: 8

     Test cases: deleteImage()
     Back-end: only the owner of the book is allowed to delete the image    
     Front-end: need a button on the book’s cover photo (if it has an image) that should remove the existing image and replace it with a default image


**US 08.03.01** 
Story point value: 3

     Test cases: viewImage()
     Back-end: if there exists an image, any user will be able to click and view, but if there is no image, this will be disabled
     Front-end: if there exists an image and a user clicks on the image, a full screen popup will appear and if the user clicks again, it will disappear. If there is no image, this will not be possible


## Version 1.2: Forums

Discussion forum:          priority = 2          Story Points: 42
When this is implemented, the user will be able to use a forum for each book. The forum lets users view and make posts including text and photos. 

**US 10.01.01** 
Story point value: 21

     Test cases: addPost()
     Back-end: the post should be linked to the forum 
     Front-end: need a button which takes user to an add post activity where they can type out their post


**US 10.02.01** 
Story point value: 21

     Test cases: viewForum()
     Back-end: the posts should be listed in chronological order, and should not create a large amount of lag when scrolling through multiple posts
     Front-end: the user should be able to scroll through the forum posts and view what others have said


## Version 2.0: Followers

### Follower functionality: 
Priority = 2 
Story Points: 34

**Description** 
When this is implemented, users will be able to follow and unfollow users, view a list of people the user follows and people who follow the user, and see the activity of the people the user follows. This builds upon the functionality of users, as now we will have users will be interlinked.

**US 10.03.01** 
Story point value: 8

     Test cases: followUser(), unfollowUser(), setFollowerType()
     Back-end: People the user followed will appear in the list of "User's I'm following" and people that follow the user will appear in the list "My Followers"
     Front-end: the "follow" button will become an "unfollow" button


**US 10.04.01** 
Story point value: 13

     Test cases: getRating()
     Back-end: the user’s profile should keep track of all ratings their friends add
     Front-end: on the user’s main feed, it is possible to view the ratings their friends give


**US 10.05.01** 
Story point value: 8

     Test cases: getFollower(), getUserName(), getEmail(), getPhoneNumber(), getLocation(), getFavBook()
     Back-end: searches through the followers arraylist and displays information
     Front-end: clicking on a follower's profile takes the user to an activity that displays the follower's information 


**US 10.06.01 - No Longer required** 
Story point value: 5

     Test cases: getSenderUserName(), getRequestType()
     Back-end: accepting a friend request will add the sender to the user’s friends arraylist
     Front-end: a notification will appear and allows the user to click accept or deny
