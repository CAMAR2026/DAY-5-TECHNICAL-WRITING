# API Reference: AI Assistant

## Overview
This API allows users to send questions to an AI assistant and receive generated responses.

## Endpoint

POST /api/ai/chat

## Request Headers

Content-Type: application/json

## Request Body

{
  "message": "Explain artificial intelligence"
}

## Successful Response

Status Code: 200 OK

{
  "success": true,
  "response": "Artificial intelligence is the simulation of human intelligence by machines."
}

## Error Responses

### 400 Bad Request
The message is missing or invalid.

### 500 Internal Server Error
The server encountered an unexpected error.

## Description of Fields

| Field | Type | Description |
|---|---|---|
| message | String | User's question |
| success | Boolean | Indicates whether the request succeeded |
| response | String | AI-generated answer |

## Notes
- Always provide a valid message.
- Send requests using JSON.
- Check the response status code.