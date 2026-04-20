# DESCRIPTION OF METRICS - [HEART FRAMEWORK](https://docs.google.com/presentation/d/14-b1dHeZts_G9-zYIeCYkWgLUiL_oDnGGIDNVXfwyNQ/edit?usp=sharing)
<img width="877" height="681" alt="Heart Framework for csc305" src="https://github.com/user-attachments/assets/4e260051-bdc5-4c4a-a86d-dec845cc2bf5" />

## **Net Promoter Score (NPS)**  
- Collected by adding a survey question after every 5th login by a user
- The response is stored in a Firebase Firestore collection

## **Adoption (New User Signups)**  
- Collected automatically through Firebase Authentication
- Tracks when a new user signs up using their .edu email address
- The number of new users per day can be tracked through Firebase Analytics.

## **Daily Active Users (DAU)**  
- Collected automatically through Firebase Analytics
- Tracks the number of unique users opening the app each day

## **Retention Rate**  
- Measured through Firebase Analytics returning user metrics
- Tracks how many users return to the app after their first session

## **Click Through Rate for Listing Discovery**
- Tracked using Firebase Analytics custom events
- CTR is the number of listing_click events divided by number of listing_impression events

## **Message Initiation Rate**
- Tracked using Firebase Analytics custom events
- Message Initiation Rate = number of message_seller_click events divided by number of listing_view events