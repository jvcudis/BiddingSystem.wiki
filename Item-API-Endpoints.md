**URL**

    /api/items

**METHOD**

    GET

**DESCRIPTION**

Retrieves all items.
		
-----------------------------------------

**URL**

    /api/items/{id}

**METHOD** 

    GET

**DESCRIPTION**

Retrieves item data according to item id.
		
-----------------------------------------

**URL**
		
    /api/items/owner/{id}
		
**METHOD**
		
    GET

**DESCRIPTION**

Retrieves the item's owner (seller) data according to the user id.

-----------------------------------------

**URL**
		
    /api/items
		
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
		
    /api/items/{id}
		
**METHOD**
		
    PUT

**DESCRIPTION**

Updates an item according to the item id.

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

    /api/items/{id}

**METHOD** 

    DELETE

**DESCRIPTION**

Deletes an item according to the item id.

-----------------------------------------