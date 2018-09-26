*Endpoint List (WIP)* 
-
Endpoint list for all endpoints in this app. The following are the entities to be covered by the project endpoints. Based on this (probably not final) database design: https://imgur.com/Dg4KrRq
* Users
* Posts
* Comments
* Messages
* Scores

Anything here is subject to change as most designs are not finalized but we require to work on them anyway.
There may be new ideas that end up modifying (Most probably just adding to every entity endpoints' list) this tables.

* **Users**

|Name                 |Path                      |Verb  |Description                      |
| ------------------- | ------------------------ | ---- | ------------------------------- |
|Index users          |`/users`                  |GET   |List all users.                  |
|New  user            |`/users`                  |POST  |Create a new user.               |
|Show user            |`/users/{id}`             |GET   |Get user with a specific ID.     |
|Update user          |`/users/{id}`             |PUT   |Update user with a specific ID.  |
|Destroy user         |`/users/{id}`             |DELETE|Delete a user with a specific ID.|

* **Emails**

|Name   |Path                              |Verb  |Description                                    |
| ----- | -------------------------------- | ---- | ----------------------------------------------|
|Index  |`/users/{userId}/emails`          |GET   |List all emails from a user.                   |
|New    |`/users/{userId}/emails`          |POST  |Post a new email to a user's profile.          |
|Show   |`/users/{userId}/emails/{emailId}`|GET   |Get an email from a user with a specific ID.   |
|Update |`/users/{userId}/emails/{emailId}`|PUT   |Update a user email with an specific ID.       |
|Destroy|`/users/{userId}/emails/{emailId}`|DELETE|Delete an email from a user with a specific ID.|

* **Posts**

|Name   |Path             |Verb  |Description                      |
| ----- | --------------- | ---- | ------------------------------- |
|Index  |`/posts`         |GET   |List all posts from a user.      |
|New    |`/posts`         |POST  |Create a new post.               |
|Show   |`/posts/{postId}`|GET   |Get post with a specific ID.     |
|Update |`/posts/{postId}`|PUT   |Update post with a specific ID.  |
|Destroy|`/posts/{postId}`|DELETE|Delete a post with a specific ID.|

* **Comments**

|Name   |Path                   |Verb  |Description                         |
| ----- | --------------------- | ---- | -----------------------------------|
|Index  |`/comments`            |GET   |List all comments from a post.      |
|New    |`/comments`            |POST  |Create a new comment.               |
|Show   |`/comments/{commentId}`|GET   |Get comment with a specific ID.     |
|Update |`/comments/{commentId}`|PUT   |Update comment with a specific ID.  |
|Destroy|`/comments/{commentId}`|DELETE|Delete a comment with a specific ID.|

* **Messages**

|Name   |Path                   |Verb  |Description                                    |
| ----- | --------------------- | ---- | ----------------------------------------------|
|Index  |`/messages`            |GET   |List all messages sent by a user.              |
|New    |`/messages`            |POST  |Create a new message.                          |
|Show   |`/messages/{messageId}`|GET   |Get a message from a user with an specific ID. |
|Update |`/messages/{messageId}`|PUT   |Update message from a user with an specific ID.|
|Destroy|`/messages/{messageId}`|DELETE|Delete a message with an specific ID.          |

* **Friendship**

|Name   |Path                                    |Verb  |Description                              |
| ----- | -------------------------------------- | ---- | ----------------------------------------|
|Index  |`/users/{userId}/friendships`           |GET   |List all existing friendships for a user.|
|New    |`/users/{userId}/friendships`           |POST  |Create a new friendship for a user.      |
|Show   |`/users/{userId}/friendships/{friendId}`|GET   |Get a specific friendship of the user.   |
|Update |`/users/{userId}/friendships/{friendId}`|PUT   |Update a friendship of a user.           |
|Destroy|`/users/{userId}/friendships/{friendId}`|DELETE|Delete a friendship of a user.           |

* **Scores**

|Name   |Path               |Verb  |Description                              |
| ----- | ----------------- | ---- | --------------------------------------- |
|Index  |`/scores`          |GET   |List all scores.                         |
|New    |`/scores`          |POST  |Create a new score on a post.            |
|Show   |`/scores/{scoreId}`|GET   |Get a score given by a user to a post.   |
|Update |`/scores/{scoreId}`|PUT   |Update a score given by a user to a post.|
|Destroy|`/scores/{scoreId}`|DELETE|Delete a score with an specific ID.      |

* **Roles**

|Name   |Path             |Verb  |Description       |
| ----- | --------------- | ---- | ---------------- |
|Index  |`/roles`         |GET   |List all roles.   |
|New    |`/roles`         |POST  |Create a new role.|
|Show   |`/roles/{roleId}`|GET   |Get a role.       |
|Update |`/roles/{roleId}`|PUT   |Update a role.    |
|Destroy|`/roles/{roleId}`|DELETE|Delete a role.    |

* **Attachments**

|Name   |Path                         |Verb  |Description             |
| ----- | --------------------------- | ---- | ---------------------- |
|Index  |`/attachments`               |GET   |List all attachments.   |
|New    |`/attachments`               |POST  |Create a new attachment.|
|Show   |`/attachments/{attachmentId}`|GET   |Get an attachment.      |
|Update |`/attachments/{attachmentId}`|PUT   |Update an attachment.   |
|Destroy|`/attachments/{attachmentId}`|DELETE|Delete an attachment.   |