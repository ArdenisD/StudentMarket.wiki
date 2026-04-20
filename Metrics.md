# DESCRIPTION OF METRICS - [HEART FRAMEWORK](https://docs.google.com/presentation/d/14-b1dHeZts_G9-zYIeCYkWgLUiL_oDnGGIDNVXfwyNQ/edit?usp=sharing)
<img width="877" height="681" alt="Heart Framework for csc305" src="https://github.com/user-attachments/assets/4e260051-bdc5-4c4a-a86d-dec845cc2bf5" />



## **Net Promoter Score (NPS)**  
Collected by adding a survey question after every 5th login by a user:  
"How likely are you to recommend StudentMarket to a friend (0-10)?"  
The response is stored in a Firebase Firestore collection called `user_feedback` with the user's email and score.

## **Adoption (New User Signups)**  
Collected automatically through Firebase Authentication when a new user signs up using their .edu email address. The number of new users per day can be tracked through Firebase Analytics.

## **Daily Active Users (DAU)**  
Collected automatically through Firebase Analytics which tracks the number of unique users opening the app each day.

## **Retention Rate**  
Measured through Firebase Analytics returning user metrics, which track how many users return to the app after their first session (e.g., 7-day or 30-day retention).

## **Click Through Rate (CTR) for Listing Discovery (Golden Path Event)**
Implemented using two Firebase Analytics custom events called listing_impression and listing_click.
CTR = number of listing_click events divided by number of listing_impression events.

## **Message Initiation Rate (Golden Path Conversion Metric)**
Tracked using Firebase Analytics custom events that log every listing_view event and message_seller_click event.
Message Initiation Rate = number of message_seller_click events divided by number of listing_view events.

## Collection methods
