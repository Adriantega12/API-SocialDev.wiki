**Index User**
----
  Regresa JSON de todos los usuarios.

* **URL**

  `/users/`

* **Method:**

  `GET`
  
*  **URL Params**

   _WIP_

   **Required:**
 
   None

   **Optional:**
 
   `Work in Progress`

* **Data Params**

  ```
  {
  }
  ```

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
    {
       "data": [
         {
            "id": 1,
            "roleId": 1,
            "email": "example1@gmail.com",
            "password": "hashedpass1",
            "passwordSalt": "randomstring",
            "passwordHash": "hash_method",
            "githubToken": "actual_git_token",
            "firstName": "Example",
            "lastName": "Example",
            "age": 0,
            "level": 1,
            "profilePic": null
          },
          {
          ...
          }
       ],
       "total_count": 2
    }
    ```
  * **Code:** 204 <br />
    **Content:**
    ```
    {
       "data": [],
       "total_count": 0
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 