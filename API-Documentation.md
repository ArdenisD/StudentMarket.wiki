# Purpose

This page provides information about the Web APIs and cloud functions used within this application, including endpoints, request methods, and data formats.

# API Endpoints

### 1. Hipolabs API

Base URL: `http://universities.hipolabs.com`

Endpoint: `search?name=rhode&country=United+States&limit=500`

Full Path: `http://universities.hipolabs.com/search?name=rhode&country=United+States&limit=500`

Request Method: `GET`

Purpose: Retrieves data which are the names of universities.

Request Format:

Parameters:
- `name` - a String representing the university name
- `country` - a String representing the filter of what country
- `limit` - a Integer representing the caping of results returned

Response Format:

Down below is an example which is part of the output the API returns as a JSON file.

```
{
    "alpha_two_code": "US",
    "state-province": null,
    "country": "United States",
    "domains": [
      "ccri.edu"
    ],
    "web_pages": [
      "http://www.ccri.edu"
    ],
    "name": "Community College of Rhode Island"
  },
```



### 2. Cloud Function - `myAI`

Base URL: `https://myai-4zjpx7ubfa-uc.a.run.app`

Request Method: `POST`

Purpose: The cloud function helps the user set the price for the service and/or item they are selling.

Request Format:
```
{
  "prompt": "<message>"
}
```

Response Format:
```
{
  "response_text": "Hello there! How can I help you today?"
}
```

# Request and Response Formats

### Request Headers
None

### Request Parameters
For the Hipolabs API the `name`, `country, and `limit` parameters are required.

### Response body
- For the Hipolabs API the response includes details of many universities in the format of a JSON file.
- For the cloud function `myAI`, the response differs depending on what the service and/or item entered is and comes back as a body JSON.

# Authentication
- Hipolabs API:
No authentication mechanism is required.

- Cloud function - `myAI`:
No authentication mechanism is required.