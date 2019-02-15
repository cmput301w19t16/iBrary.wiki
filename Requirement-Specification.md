# This is the project specification page

## Story Point Value

The story points follow the fibonacci sequence to illustrate that the change in difficulty for stories does not increase linearly. A story point value can be one of the following: 1, 2, 3, 5, 8, 13.


## Partial User Stores
Testimonials

 Books

US 01.01.01 
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).
Story Point Value: 5

US 01.02.01
As an owner, I want the book description by scanning it off the book (at least the ISBN).
Story Point Value: 13

US 01.03.01
As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.
Story Point Value: 1

US 01.04.01
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.
Story Point Value: 1

US 01.05.01
As an owner, I want to view a list of all my books, filtered by status.
Story Point Value: 2

US 01.06.01
As an owner, I want to view and edit a book description in my books.
Story Point Value: 3



US 01.07.01
As an owner, I want to delete a book in my books.
Story Point Value: 1

User profile

US 02.01.01
As an owner or borrower, I want a profile with a unique username and my contact information.
Story Point Value: 5

US 02.02.01
As an owner or borrower, I want to edit the contact information in my profile.
Story Point Value: 3

US 02.03.01
As an owner or borrower, I want to retrieve and show the profile of a presented username.
Story Point Value: 3

Searching

US 03.01.01
As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords.
Story Point Value: 8

US 03.02.01
As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status.
Story Point Value: 5

Requesting

US 04.01.01
As a borrower, I want to request a book that is not currently accepted or borrowed.
Story Point Value: 3

US 04.02.01
As a borrower, I want to view a list of books I have requested, each book with its description, and owner username.
Story Point Value: 2

US 04.03.01
As an owner, I want to be notified of a request.
Story Point Value: 5

US 04.04.01
As an owner, I want to view all the requests on one of my books.
Story Point Value: 2

US 04.05.01
As a borrower, I would like to be able to cancel a pending request for a book so that I can change my mind about the requests I have made.
Story Point Value: 3

Accepting

US 05.01.01
As an owner, I want to accept a request on one of my books. (Any other requests are declined.)
Story Point Value: 2

US 05.02.01
As an owner, I want to decline a request on one of my books.
Story Point Value: 1

US 05.03.01
As a borrower, I want to be notified of an accepted request.
Story Point Value: 5

US 05.04.01
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.
Story Point Value: 5

Borrowing

US 06.01.01
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.
Story Point Value: 8

US 06.02.01
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
Story Point Value:  8

US 06.03.01
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 
Story Point Value: 3

Returning

US 07.01.01
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.
Story Point Value: 8

US 07.02.01
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.
Story Point Value: 8

Photographs

US 08.01.01
As an owner, I want to optionally attach a photograph to a book of mine.
Story Point Value: 8

US 08.02.01
As an owner, I want to delete any attached photograph for a book of mine.
Story Point Value: 8

US 08.03.01
As an owner or borrower, I want to view any attached photograph for a book.
Story Point Value: 3

Location

US 09.01.01
As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.
Story Point Value: 13

US 09.02.01
As a borrower, I want to view the geo location of where to receive a book I will be borrowing.
Story Point Value: 13

"Wow Factor"

US 10.01.01
As a user, I want to make forum posts about a book I’ve read, so that I can discuss the book with others who’ve read the book.

Name:
Make forum post

Participating Actors:
User

Goal:
Create discussion about book

Triggers:
User clicks “new post” button

Pre-condition:
User is on a book’s forum

Post-condition:
User makes a post

Basic flow
1. User clicks the “make post” button
2. User enters a post title, text, and multimedia
3. User clicks send post
4. Post is shared to the forum

Alternate flows
1. User clicks button but has nothing to post
2. User goes back to forum

Exceptions:
Display error message if user is banned from the forum discussion

Qualities:
Post should be uploaded within 5 seconds of sending post.

Story Point Value: 13


US 10.02.01
As a user, I want to view posts on a particular book by others that have read it, so that I can see what others thought about the book.

Story Point Value: 13

Name:
View Forum

Participating Actors:
User

Goal:
Read discussion on a forum about a book

Triggers:
User clicks “view this book’s forum” button

Pre-condition:
User is on a book page

Post-condition:
User is on the forum page

Basic flow
1. User clicks view forum button
2. Book forum opens
3. User views and can scroll through the forum

Alternate flows
User clicks on a notification about a       discussion they participated in on the forum
1) Book forum opens to the specific post
2) User views the post

Exceptions:
Display error message if user is banned from the forum

Qualities:
The forum should load in under 5 seconds.


US 10.03.01
As a user, I want to add other users as friends, so that I can follow what they read and discuss.

Story Point Value: 8


Name:
Add friends

Participating Actors:
Sender, recipient

Goal:
Add other users as friends on the app.

Triggers:
Sender clicks “add friend” button

Pre-condition:
Sender is on recipient’s user page and isn’t friends with them

Post-condition:
Recipient is notified of sender’s desire to be friends.

Basic flow
1. Sender clicks the “add friend” button
2. A friend request is sent to the recipient
3. The add friend button becomes “cancel request” button while the request is pending

Alternate flows
1. Sender requests friendship from someone they don’t want to befriend
2. “Add friend” button becomes “cancel request”
3. Sender clicks “cancel request” and the request is cancelled.

Exceptions
Sender tries to send a request to someone who already sent them a request
The request is automatically accepted.

Qualities
A notification of a friend request is sent to the recipient in under 5 seconds.


US 10.04.01
As a user, I want to see the reviews my friends have recently wrote on books they’ve read, so that I can see what my friends think of books. 

Story Point Value: 13


Name:
View Feed

Participating Actors:
User, user’s friends

Goal:
See what their friends thought of their books

Triggers:
User clicks “main feed” button

Pre-condition:
User isn’t already on main feed

Post-condition:
User is on main feed

Basic flow
1. User’s friends post book ratings
2. User clicks on main feed button
3. User reads the ratings of their friends

Alternate flows
1. No new ratings are available
2. Feed loads old ratings

Exceptions:
User has no friends. Show them how to use forum to find friends

Qualities:
Feed should load old posts in under a second, and new posts in under 5 seconds.




US 10.05.01
As a user, I want to easily go to any of my friends’ profiles.

Story Point Value: 8


Name:
View Friends

Participating Actors:
User

Goal:
View a friend

Triggers:
User clicks “my friends” button on their profile

Pre-condition:
User has friends

Post-condition:
User is on their friend’s profile page

Basic flow
1. User clicks “my friends” button
2. Friends list appears
3. User selects a friend
4. That friend’s profile shows up

Alternate flows
1. User has no friends
2. User is told how to use forums to make new friends
3. User stays on their profile page

Exceptions
User selects someone who has blocked them, which displays an error message.

Qualities
Friends list loads at a speed independent of size.


US 10.06.01
As a user, I would like to be able to choose to accept or deny a friend request, so that I can control who is my friend.

Story Point Value: 5


Name:
Respond to request

Participating Actors:
Recipient

Goal:
Accept or deny a friend request

Triggers:
Recipient clicks on a friend request in their notifications

Pre-condition:
Recipient has a pending friend request

Post-condition:
The friend request is accepted or denied

Basic flow
1. Recipient clicks on a friend request
2. The screen pops up with the sender’s information, as well as an “accept” and “deny” button.
3. Recipient clicks “accept”
4. The recipient and sender are added to each other’s friends list.

Alternate flows
1. Recipient clicks on a friend request
2. The screen pops up with the sender’s information, as well as an “accept” and “deny” button
3. Recipient clicks “deny”
4. The request is cancelled and the recipient and sender are not friends.

Exceptions:
Request is cancelled between recipient viewing the request and responding to it. Displays an error message and doesn’t make the two friends.

Qualities:
Adding friends from their profile should only take button presses and no typing.
