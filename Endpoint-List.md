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

|Name                 |Path                      |Verb  |Description                      |HTTP Response|
| ------------------- | ------------------------ | ---- | ------------------------------- | - |
|Index users          |`/users`                  |GET   |List all users.                  ||
|New  user            |`/users`                  |POST  |Create a new user.               ||
|Show user            |`/users/{id}`             |GET   |Get user with a specific ID.     ||
|Update user          |`/users/{id}`             |PUT   |Update user with a specific ID.  ||
|Destroy user         |`/users/{id}`             |DELETE|Delete a user with a specific ID.||
|Index user's posts   |`/users/{userId}/posts`   |GET   |List all posts from a user.      ||
|Index user's comments|`/users/{userId}/comments`|GET   |List all comments made by a user.||

* **Emails**

|Name   |Path                              |Verb  |Description                                    |HTTP Response|
| ----- | -------------------------------- | ---- | ----------------------------------------------| - |
|Index  |`/users/{userId}/emails`          |GET   |List all emails from a user.                   ||
|New    |`/users/{userId}/emails`          |POST  |Post a new email to a user's profile.          ||
|Show   |`/users/{userId}/emails/{emailId}`|GET   |Get an email from a user with a specific ID.   ||
|Update |`/users/{userId}/emails/{emailId}`|PUT   |Update a user email with an specific ID.       ||
|Destroy|`/users/{userId}/emails/{emailId}`|DELETE|Delete an email from a user with a specific ID.||

* **Posts**

|Name   |Path             |Verb  |Description                      |HTTP Response|
| ----- | --------------- | ---- | ------------------------------- | - |
|Index  |`/posts`         |GET   |List all posts from a user.      ||
|New    |`/posts`         |POST  |Create a new post.               ||
|Show   |`/posts/{postId}`|GET   |Get post with a specific ID.     ||
|Update |`/posts/{postId}`|PUT   |Update post with a specific ID.  ||
|Destroy|`/posts/{postId}`|DELETE|Delete a post with a specific ID.||

* **Comments**

|Name   |Path                                  |Verb  |Description                         |HTTP Response|
| ----- | ------------------------------------ | ---- | -----------------------------------| - |
|Index  |`/posts/{postId}/comments`            |GET   |List all comments from a post.      ||
|New    |`/posts/{postId}/comments`            |POST  |Create a new comment.               ||
|Show   |`/posts/{postId}/comments/{commentId}`|GET   |Get comment with a specific ID.     ||
|Update |`/posts/{postId}/comments/{commentId}`|PUT   |Update comment with a specific ID.  ||
|Destroy|`/posts/{postId}/comments/{commentId}`|DELETE|Delete a comment with a specific ID.||

* **Messages**

|Name   |Path                                  |Verb  |Description                                    |HTTP Response|
| ----- | ------------------------------------ | ---- | ----------------------------------------------| - |
|Index  |`/users/{userId}/messages`            |GET   |List all messages sent by a user.              ||
|New    |`/users/{userId}/messages`            |POST  |Create a new message.                          ||
|Show   |`/users/{userId}/messages/{messageId}`|GET   |Get a message from a user with an specific ID. ||
|Update |`/users/{userId}/messages/{messageId}`|PUT   |Update message from a user with an specific ID.||
|Destroy|`/users/{userId}/messages/{messageId}`|DELETE|Delete a message with an specific ID.          ||

* **Friendship**

|Name   |Path                                    |Verb  |Description                              |HTTP Response|
| ----- | -------------------------------------- | ---- | ----------------------------------------| - |
|Index  |`/users/{userId}/friendships`           |GET   |List all existing friendships for a user.||
|New    |`/users/{userId}/friendships`           |POST  |Create a new friendship for a user.      ||
|Show   |`/users/{userId}/friendships/{friendId}`|GET   |Get a specific friendship of the user.   ||
|Update |`/users/{userId}/friendships/{friendId}`|PUT   |Update a friendship of a user.           ||
|Destroy|`/users/{userId}/friendships/{friendId}`|DELETE|Delete a friendship of a user.           ||

* **Scores (SUPER WORK IN PROGRESS NO LO PELEN)**

|Name   |Path                              |Verb  |Description                                    |HTTP Response|
| ----- | -------------------------------- | ---- | ----------------------------------------------| - |
|Index  |`/users/{userId}/scores`          |GET   |List all scores given by a user.               ||
|Index  |`/posts/{postId}/scores`          |GET   |List all scores given to a post.               ||
|New    |`/posts/{postId}/scores`          |POST  |Create a new message.                          ||
|Show   |`/posts/{postId}/scores/{scoreId}`|GET   |Get a score given by a user to a post.         ||
|Update |`/posts/{postId}/scores/{scoreId}`|PUT   |Update a score given by a user to a post.      ||
|Destroy|`/posts/{postId}/scores/{scoreId}`|DELETE|Delete a message with an specific ID.          ||

