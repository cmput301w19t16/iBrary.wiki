Available: A status of a book, in which the book is currently in the owner’s hands and is not being borrowed. 

Accepted: A status of a book, in which the book was previously in the requested state and now the owner of the book has accepted the request to lend the book.

BookInstance: The instance of a book which belongs to someone. Keeps track of information about a specific instance of a book.

Borrowed: A status of a book, in which the book is in the hands of the borrower, but is still owned by another user.

Borrower: The user who doesn’t own a book but is borrowing it or wants to borrow it.

Borrow Request: A message from a user to a book owner asking for permission to borrow their book.

Checking out: The owner and then the borrower scan the barcode of a book to confirm the book is borrowed. After checking out, the book status is changed to Available.

Checking in: The borrower and then the owner scan the barcode of a book to confirm a book is returned. After checking in, the book status is changed to Borrowed.

Condition: What condition the book is in.

Description: The details of a book including author, ISBN, and title.

Forum: The page which allows users to share their thoughts and ideas about a book through posted messages. 

Friend: Another user of the app of whom the user is able to see information about, such as their recent reading activity, book ratings, or new books they own. 

Friends List: The list of users which a user is friends with.

Friend Request: A message from one user to another asking to add them to their friends list.

InstanceId: the unique identifier for a book instance, which helps keep track of multiple copies of the same book.

ISBN: Stands for International Standard Book Number. This number uniquely identifies a commercial book (https://en.wikipedia.org/wiki/International_Standard_Book_Number). 

MasterBook: A template of information for a book. Keeps track of ISBN, author, and title, so that when a book is being added to a user's library, the app can autofill this information.

Owner: The user who owns a book.

Pick-up Details: The planned location and time of a borrowing meet up between an owner and a borrower for a particular book. 

Possessor: The person who currently has a book. If the book isn't being lent, it should be owner. If it is lent, it should be whoever is borrowing it.

Rating: the rating out of 5 stars averaged over all user ratings of a book.

Ratings: A list containing each user who rated a certain book, paired with what rating they gave.

Return Details: The planned location and time of a return meet up between an owner and a borrower for a particular book.

Requested: A status of a book, in which the book is still in the hands of the owner, but another user has notified the owner they would like to borrow it. 

Scanning: Using the phone’s camera to scan a books barcode.

Search: The page which allows users to look for books and users based on names, ISBN, and authors.

Sender: The user who sent a request.

Status: A book can have one out of four possible statuses at a given time: available, requested, accepted, borrowed. 

User: A person who utilizes a computer or network service, (https://en.wikipedia.org/wiki/User_(computing)) in this context, who utilizes our app. 
