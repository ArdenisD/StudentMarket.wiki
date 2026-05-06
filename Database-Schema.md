# Purpose

Detail the structure of the Firestore database used in the app.

# Database Diagram


# Collections and Documents

### chats

### listings

### nps_responses

### userData

### userRatings

# Fields and Data Types

### chats
- Fields


### listings
- Fields

### nps_responses
- Fields

### userData
- Fields

### userRatings
- Fields




## Relationships
- The `uid` field in `listings`, `buyer_uid`, `seller_uid`, `sender_uid`, `fromUserId`, `toUserId`, and `nps_responses` are all references to the `uid` field in the `users` and `userData` collections.
- 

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
}```
