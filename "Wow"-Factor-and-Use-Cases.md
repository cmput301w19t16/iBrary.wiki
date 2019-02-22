# "Wow Factor"


| Aspect               | Value |
|----------------------|-------|
| Use Case Description |       |
| Name                 |       |
| Participating Actors |       |
| Goal                 |       |
| Triggers             |       |
| Pre-condition        |       |
| Post-condition       |       |
| Basic Flow           |       |
| Alternative Flows    |       |
| Exceptions           |       |
| Qualities            |       |
| Story Point Value    |       |

### US 10.01.01
| Aspect               | Value |
|----------------------|-------|
| Use Case Description |    As a user, I want to make forum posts about a book I’ve read, so that I can discuss the book with others who’ve read the book.   |
| Name                 |   Make forum post    |
| Participating Actors |    User   |
| Goal                 |      Create discussion about book |
| Triggers             |       User clicks “new post” button|
| Pre-condition        |   User is on a book’s forum    |
| Post-condition       |   User makes a post    |
| Basic Flow           |    1. User clicks the “make post” button<br>2. User enters a post title, text, and multimedia<br>3. User clicks send post<br>4. Post is shared to the forum |
| Alternative Flows    |    1. User clicks button but has nothing to post<br>2. User goes back to forum   |
| Exceptions           |    Display error message if user is banned from the forum discussion   |
| Qualities            |    Post should be uploaded within 5 seconds of sending post.   |
| Story Point Value    |   13    |

### US 10.02.01

| Aspect               | Value |
|----------------------|-------|
| Use Case Description |    As a user, I want to view posts on a particular book by others that have read it, so that I can see what others thought about the book.   |
| Name                 |  View Forum     |
| Participating Actors | User|
| Goal                 |    Read discussion on a forum about a book   |
| Triggers             |    User clicks “view this book’s forum” button|
| Pre-condition        |User is on a book page|
| Post-condition       |User is on the forum page|
| Basic Flow           | 1. User clicks view forum button<br>2. Book forum opens<br>3. User views and can scroll through the forum|
| Alternative Flows    | 1.User clicks on a notification about a discussion they participated in on the forum<br>2. Book forum opens to the specific post<br>3. User views the post|
| Exceptions           | Doesn't Load, not on Wifi/ Cellualar|
| Qualities            |   The forum should load in under 5 seconds.    |
| Story Point Value    |   13    |


### US 10.03.01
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


### US 10.04.01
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




### US 10.05.01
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


### US 10.06.01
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
