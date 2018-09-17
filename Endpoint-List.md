*Endpoint List (WIP)* 
----
Endpoint list for all endpoints in this app. The following are the entities to be covered by the project endpoints. Based on this (probably not final) database design: https://imgur.com/Dg4KrRq
* Users
* Posts
* Comments
* Messages
* Scores

**Users**
|Name   |Path       |Verb  |Description                     |HTTP Response|
|-------|-----------|------|--------------------------------|-------------|
|Index  |/users     |GET   |List all users.                 ||
|New    |/users     |POST  |Create a new user.              ||
|Show   |/users/{id}|GET   |Get user with a specific ID.    ||
|Update |/users/{id}|PUT   |Update user with specific ID.   ||
|Destroy|/users/{id}|DELETE|Delete a user withd specific ID.||


