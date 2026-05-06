# Purpose

This page has details about the configuration and usage of various backend services integrated into StudentMarket. These include authentication, cloud functions, database, security, metrices/analytics, A/B testing, and remote configuration.

# Authentication

### Authentication Usage 

Authentication verifies user credentials at login and supports new account creation.

### Authentication Method

- Email/Password: StudentMarket uses email and password authentication for user registration, login, and ensure user accounts are secure.

### Custom Authentication Rules

There is no custom rules or integrations for authentication other than the standard Firebase Authentication methods.

# Cloud Functions

### Cloud Function: myAI
The `myAI` Cloud Function is used to help a seller set a price for their services and/or item with the help of GEMINI.

### Function Trigger

- This function is triggered when a user navigates to the AI help screen, enters a prompt and then hits enter. Users can get to there from the Create listing screen by clicking on the "Use AI for Pricing" button.

### Cloud Function Code:
```
const {onRequest} = require("firebase-functions/v2/https");
const axios = require("axios");


exports.myAI = onRequest(
    {cors: [/flutterflow\.app$/, /flutterflow\.io$/]},
    async (request, response) => {
      const GEMINI_API_KEY = "AIzaSyCB_Ytqid6_B_KYgGdTAvCVAilDv16ENao";


      const requestJson = request.body;
      let promptResponse = "No prompt provided.";


      if (requestJson && "prompt" in requestJson) {
        const prompt = requestJson.prompt;
        console.log(`Received request for prompt: ${prompt}`);


        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${GEMINI_API_KEY}`;
        const requestData = {
          contents: [{
            parts: [{text: prompt}],
          }],
        };


        try {
          const response = await axios.post(apiUrl, requestData, {
            headers: {
              "Content-Type": "application/json",
            },
          });
          promptResponse = response.data.candidates[0].content.parts[0].text;
        } catch (error) {
          console.error("Error generating content:", error);
          promptResponse = "Error generating content";
        }
      }
      console.log(promptResponse);
      response.send({response_text: promptResponse});
    });
```

### Deployment

The Cloud function is deployed using Flutterflow, as it has intergration with Firebase functions which allows it to function.

# Database Security

The database security rules are set by Firebase and Flutterflow. The rules are read/write and delete/create access.

# Metrics/Analytics

Metric 1 -   - 

Metric 2 -   - 

Metric 3 -   - 

Metric 4 -   - 

# A/B Testing and Remote Configuration

### Signup Button Text Test

The signup button on the login page is an A/B test StudentMarket has, it is also a Remote Configuration. The configurations take place on the text of the button, the baseline description which is given to 50% of users and variant A which is given the other 50%. The purpose of this is to see if there is any increase in the amount of conversions between the two variations.