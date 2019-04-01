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

| Aspect               | Value |
|----------------------|-------|
| Use Case Description |As a user, I want to add other users as followers, so that I can follow what they read and discuss.|
| Name                 |Add followers|
| Participating Actors |Sender, recipient|
| Goal                 |Add other users as followers on the app.|
| Triggers             |Sender clicks “follow” button|
| Pre-condition        |Sender is on recipient’s user page and doesn't follow them|
| Post-condition       |Sender will be notified of all posts made to forums by the recipient|
| Basic Flow           |1. Sender clicks the “follow” button<br>2. The sender follows the recipeint<br>3. The recipient (user that was followed) will appear in the list of users the sender follows|
| Alternative Flows    |1. Sender follows someone they do not wish to follow anymore<br>2. “Follow” button becomes “Unfollow”<br>3. Sender clicks “Unfollow” and the sender will no longer get notifications about the recepient.|
| Exceptions           |Doesn't Load, not on Wifi/ Cellualar|
| Qualities            |The sender should appear on the recipients page of "My followers"|
| Story Point Value    |8|

### US 10.04.01
| Aspect               | Value |
|----------------------|-------|
| Use Case Description |As a user, I want to see the reviews that user I follow have recently wrote on books they’ve read, so that I can see what people I follow think of books. |
| Name                 |View Feed|
| Participating Actors |User, people the user follows|
| Goal                 | See what the follower thought of their books |
| Triggers             |User clicks “main feed” button |
| Pre-condition        |User isn’t already on main feed |
| Post-condition       |User is on main feed|
| Basic Flow           |1. People the user follows post book ratings<br>2. User clicks on main feed button<br>3. User reads the ratings of the followers|
| Alternative Flows    | 1. No new ratings are available<br>2. Feed loads old ratings |
| Exceptions           |User is not following anyone. Show them how to begin following members|
| Qualities            |Feed should load old posts in under a second, and new posts in under 5 seconds.|
| Story Point Value    |   13 |

### US 10.05.01
| Aspect               | Value |
|----------------------|-------|
| Use Case Description |As a user, I want to easily go to any of followers’ profiles.|
| Name                 |View Friends|
| Participating Actors |User|
| Goal                 |View a friend |
| Triggers             |User clicks “my friends” button on their profile|
| Pre-condition        |User has friends|
| Post-condition       |User is on their friend’s profile page|
| Basic Flow           |1. User clicks “my followers” or "Users I'm Following" button<br>2. List of user's followers or people the user follows appears<br>3. User selects a follower<br>4. That user's profile shows up|
| Alternative Flows    |1. User has no followers or people following them<br>2. User can navigate to view all users page to view some users and their profiles|
| Exceptions           |There are no registered users aside from yourself|
| Qualities            |List of users loads at a speed independent of size. |
| Story Point Value    |    8   |

### US 10.06.01
| Aspect               | Value |
|----------------------|-------|
| Use Case Description |As a user, I would like to be able to choose to accept or deny a friend request, so that I can control who is my friend.|
| Name                 | Respond to request |
| Participating Actors | Recipient |
| Goal                 |Accept or deny a friend request |
| Triggers             |Recipient clicks on a friend request in their notifications|
| Pre-condition        |Recipient has a pending friend request|
| Post-condition       |The friend request is accepted or denied|
| Basic Flow           |1. Recipient clicks on a friend request<br>2. The screen pops up with the sender’s information, as well as an “accept” and “deny” button.<br>3. Recipient clicks “accept”<br>4. The recipient and sender are added to each other’s friends list.|
| Alternative Flows    |1. Recipient clicks on a friend request<br>2. The screen pops up with the sender’s information, as well as an “accept” and “deny” button<br>3. Recipient clicks “deny”<br>4. The request is cancelled and the recipient and sender are not friends.|
| Exceptions           |Request is cancelled between recipient viewing the request and responding to it. Displays an error message and doesn’t make the two friends.|
| Qualities            |Adding friends from their profile should only take button presses and no typing.|
| Story Point Value    |   5    |
