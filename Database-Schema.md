# Purpose

Detail the structure of the Firestore database used in the app.

# Database Diagram


# Collections, Documents, Fields, and Data Types

### chats

Description: 

Document structure:

- Document field details
   - buyer_uid (string): The user ID of the buyer in the conversation.


### listings

Description:
 
Document structure:

- Document field details

### nps_responses

Description: 

Document structure:

- Document field details

### userData

Description: 

Document structure:

- Document field details

### userRatings

Description: 

Document structure:

- Document field details




## Relationships between collections
- The `uid` field in `listings`, `buyer_uid`, `seller_uid`, `sender_uid`, `fromUserId`, `toUserId`, and `nps_responses` are all references to the `uid` field in the `users` and `userData` collections.
- The `uid` field in the `listings` collection is a reference to the `uid` field in the `users`/`userData` collections, identifying who created the listing.
- The `college` field in `listings` corresponds to the `univsersity` field in `userData`, linking listings to a specific college community.
- The `messages` collection is a subcollection of the `chats` collection, where each message document belongs to a specific chat via the `chat_id` field.
- The `buyer_uid` and `seller_uid` fields in the `chats` collection are references to the `uid` field in the `users`/`userData` collections.
- The `chat_id` field in `messages` is a reference to the parent document in the `chats` collection.
- The `fromUserId` and `toUserId` fields in `userRatings` are references to the `uid` field in the `users`/`userData` collections.
- The `chatId` field in `userRatings` is a reference to the `chat_id` field in the `chats` collection, linking each rating to the transaction conversation it came from.
- The `avgRating` and `numRatings` fields in `userData` and `listings` are derived from the scores stored in the `userRatings` collection.
- The `uid` field in `nps_responses` is a reference to the `uid` field in the `users`/`userData` collections, identifying which user submitted the response.

# JSON Schema

```{
  "userData": {
    "email": "String",
    "created_time": "DateTime",
    "user_name": "String",
    "univsersity": "String",
    "grad_year": "String",
    "bio": "String",
    "agreedTerms": "Boolean",
    "display_name": "String",
    "uid": "String",
    "phone_number": "String",
    "photo_url": "Image Path",
    "avgRating": "Double",
    "numRatings": "Integer"
  },
  "users": {
    "email": "String",
    "display_name": "String",
    "photo_url": "Image Path",
    "uid": "String",
    "created_time": "DateTime",
    "phone_number": "String",
    "shortDescription": "String",
    "last_active_time": "DateTime",
    "role": "String",
    "title": "String"
  },
  "listings": {
    "title": "String",
    "description": "String",
    "category": "String",
    "created_at": "DateTime",
    "price": "String",
    "uid": "String",
    "email": "String",
    "display_name": "String",
    "photo_url": "Image Path",
    "created_time": "DateTime",
    "phone_number": "String",
    "imageOne": "Image Path",
    "imageTwo": "Image Path",
    "imageThree": "Image Path",
    "college": "String",
    "avgRating": "Double",
    "numRating": "Integer",
    "status": "String"
  },
  "chats": {
    "buyer_uid": "String",
    "buyer_name": "String",
    "seller_uid": "String",
    "seller_name": "String",
    "last_message": "String",
    "last_message_time": "DateTime",
    "chat_id": "String",
    "messages": {
      "text": "String",
      "sender_uid": "String",
      "sender_name": "String",
      "timestamp": "DateTime",
      "chat_id": "String"
    }
  },
  "userRatings": {
    "ratingId": "String",
    "fromUserId": "String",
    "toUserId": "String",
    "chatId": "String",
    "ratingScore": "Integer",
    "createdAt": "DateTime"
  },
  "nps_responses": {
    "score": "Integer",
    "uid": "String",
    "created_at": "DateTime",
    "email": "String",
    "display_name": "String",
    "photo_url": "Image Path",
    "created_time": "DateTime",
    "phone_number": "String"
  }
}
