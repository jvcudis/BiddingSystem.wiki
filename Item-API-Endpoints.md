**URL**

    /items

**METHOD**

    GET

**DESCRIPTION**

Retrieves all items.
		
-----------------------------------------

**URL**

    /items/{id}

**METHOD** 

    GET

**DESCRIPTION**

Retrieves item data according to it's id.
		
-----------------------------------------

**URL**
		
    /items/owner/{id}
		
**METHOD**
		
    GET

**DESCRIPTION**

Retrieves the item's owner data dat according to the item's id.

-----------------------------------------

**URL**
		
    /users
		
**METHOD**
		
    POST

**DESCRIPTION**

Creates an item.

**JSON PARAMS**

    {		
        "name": "item10", 
        "desc": "Item 10", 
        "owner": "5", 
        "dateAdded": "2015-05-15 14:33:13", 
        "dateExpiry": "2015-05-18 14:33:13",
        "price": 100.00
    }

-----------------------------------------

**URL**
		
    /items/{id}
		
**METHOD**
		
    PUT

**DESCRIPTION**

Updates the item according to it's id.

**JSON PARAMS**

    {		
        "name": "item10", 
        "desc": "Item 10", 
        "owner": "5", 
        "dateAdded": "2015-05-15 14:33:13", 
        "dateExpiry": "2015-05-18 14:33:13",
        "price": 100.00
    }

-----------------------------------------

**URL**

    /items/{id}

**METHOD** 

    DELETE

**DESCRIPTION**

Deletes an item according to it's id.

-----------------------------------------