**URL**

    /bids

**METHOD**

    GET

**DESCRIPTION**

Retrieves all bids.
		
-----------------------------------------

**URL**

    /bids/{id}

**METHOD** 

    GET

**DESCRIPTION**

Retrieves bid data according to the bid id.
		
-----------------------------------------

**URL**
		
    /bids/owner/{id}
		
**METHOD**
		
    GET

**DESCRIPTION**

Retrieves the bid's owner (bidder) data according to the user id.

-----------------------------------------

**URL**
		
    /bids/item/{id}
		
**METHOD**
		
    GET

**DESCRIPTION**

Retrieves the bid's item data according to the item id.

-----------------------------------------

**URL**
		
    /bids
		
**METHOD**
		
    POST

**DESCRIPTION**

Creates a bid.

**JSON PARAMS**

    {		
        "itemId": 2, 
        "ownerId": 5, 
        "offerPrice": 200, 
        "offerDate": "2015-05-15 14:33:13"
    }

-----------------------------------------

**URL**
		
    /bids/{id}
		
**METHOD**
		
    PUT

**DESCRIPTION**

Updates a bid according to the bid id.

**JSON PARAMS**

    {		
        "itemId": 2, 
        "ownerId": 5, 
        "offerPrice": 200, 
        "offerDate": "2015-05-15 14:33:13"
    }

-----------------------------------------

**URL**

    /bids/{id}

**METHOD** 

    DELETE

**DESCRIPTION**

Deletes a bid according to the bid id.

-----------------------------------------