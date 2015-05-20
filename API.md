### User Role API Endpoints

**URL**

    /user_roles

**METHOD**

    GET

**DESCRIPTION**

Retrieves all user roles. In this case:

    {[
        "roleId": 1
        "roleName": "ADMIN"
        "roleDesc": "An admin can do anything."
    ],[
        "roleId": 2
        "roleName": "SELLER"
        "roleDesc": "A seller can sell but not bid."
    ],[
        "roleId": 3
        "roleName": "BIDDER"
        "roleDesc": "A bidder bid but not sell."
    ]}
		
-----------------------------------------

**URL**

    /user_roles/{id}

**METHOD** 

    GET

**DESCRIPTION**

Retrieves the role data according to it's id.
		
-----------------------------------------

**URL**
		
    /user_roles/role/{name}
		
**METHOD**
		
    GET

**DESCRIPTION**

Retrieves the role data according to it's name.

-----------------------------------------