**URL**

    /api/users

**METHOD**

    GET

**DESCRIPTION**

Retrieves all users.
		
-----------------------------------------

**URL**

    /api/users/{id}

**METHOD** 

    GET

**DESCRIPTION**

Retrieves user data according to the user id.
		
-----------------------------------------

**URL**
		
    /api/users/role/{id}
		
**METHOD**
		
    GET

**DESCRIPTION**

Retrieves the user's role data according to the role id.

-----------------------------------------

**URL**
		
    /api/users
		
**METHOD**
		
    POST

**DESCRIPTION**

Creates a user.

**JSON PARAMS**

    {		
        "username": "user11", 
        "password": "user11", 
        "name": "User 11", 
        "email": "user11@gmail.com", 
        "role": 2
    }

-----------------------------------------

**URL**
		
    /api/users/{id}
		
**METHOD**
		
    PUT

**DESCRIPTION**

Updates a user according to user id.

**JSON PARAMS**

    {		
        "username": "user12", 
        "password": "user12", 
        "name": "User 12", 
        "email": "user12@gmail.com", 
        "role": 2
    }

-----------------------------------------

**URL**

    /api/users/{id}

**METHOD** 

    DELETE

**DESCRIPTION**

Deletes a user according to the user id.

-----------------------------------------