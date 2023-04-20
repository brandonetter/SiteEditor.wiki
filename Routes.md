Path: /api/auth

Method: GET

Description: Authenticates a user.

***

Path: /api/auth/login

Method: POST

Description: Logs a user in

***


Path: /api/auth/logout

Method: GET

Description: Logs a user out


***

Path: /api/auth/signup

Method: POST

Description: Creates a new user and logs them in

***

Path: /api/auth/unauthorized

Method: GET

Description: Returns unauthorized JSON when flask-login authentication fails

***

Path: /api/users/

Method: GET

Description: gets all users

***

Path: /api/users/<int:id>

Method: GET

Description: gets a single user by id

