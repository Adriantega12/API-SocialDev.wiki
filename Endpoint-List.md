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

|Name   |Path         |Verb  |Description                      |HTTP Response|
| ----- | ----------- | ---- | ------------------------------- | - |
|Index  |`/users`     |GET   |List all users.                  ||
|New    |`/users`     |POST  |Create a new user.               ||
|Show   |`/users/{id}`|GET   |Get user with a specific ID.     ||
|Update |`/users/{id}`|PUT   |Update user with a specific ID.  ||
|Destroy|`/users/{id}`|DELETE|Delete a user with a specific ID.||

* **Posts**

|Name   |Path                            |Verb  |Description                      |HTTP Response|
| ----- | ------------------------------ | ---- | ------------------------------- | - |
|Index  |`/users/{userId}/posts`         |GET   |List all posts from a user.      ||
|New    |`/users/{userId}/posts`         |POST  |Create a new post.               ||
|Show   |`/users/{userId}/posts/{postId}`|GET   |Get post with a specific ID.     ||
|Update |`/users/{userId}/posts/{postId}`|PUT   |Update post with a specific ID.  ||
|Destroy|`/users/{userId}/posts/{postId}`|DELETE|Delete a post with a specific ID.||

* **Comments**

|Name   |Path                                                 |Verb  |Description                         |HTTP Response|
| ----- | --------------------------------------------------- | ---- | -----------------------------------| - |
|Index  |`/users/{userId}/posts/{postId}/comments`            |GET   |List all comments from a post.      ||
|New    |`/users/{userId}/posts/{postId}/comments`            |POST  |Create a new comment.               ||
|Show   |`/users/{userId}/posts/{postId}/comments/{commentId}`|GET   |Get comment with a specific ID.     ||
|Update |`/users/{userId}/posts/{postId}/comments/{commentId}`|PUT   |Update comment with a specific ID.  ||
|Destroy|`/users/{userId}/posts/{postId}/comments/{commentId}`|DELETE|Delete a comment with a specific ID.||

* **Users and Comments**

|Name   |Path                      |Verb  |Description                      |HTTP Response|
| ----- | ------------------------ | ---- | --------------------------------| - |
|Index  |`/users/{userId}/comments`|GET   |List all comments made by a user.||

* **Messages**

|Name   |Path                                  |Verb  |Description                                    |HTTP Response|
| ----- | ------------------------------------ | ---- | ----------------------------------------------| - |
|Index  |`/users/{userId}/messages`            |GET   |List all messages sent by a user.              ||
|New    |`/users/{userId}/messages`            |POST  |Create a new message.                          ||
|Show   |`/users/{userId}/messages/{messageId}`|GET   |Show a message from a user with an specific ID.||
|Update |`/users/{userId}/messages/{messageId}`|PUT   |Update message from a user with an specific ID.||
|Destroy|`/users/{userId}/messages/{messageId}`|DELETE|Delete a message with an specific ID.          ||