# API Documentation

## Purpose: 
### Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats. 

## API Endpoints: 
### List of API endpoints with descriptions of their purpose. 

1. Google Maps API

Base URL:
https://maps.googleapis.com/maps/api

Endpoint:
/directions/json
(or /geocode/json, /distanceMatrix/json, etc., depending on exactly what you are calling — see note below)

Full Path Example:
https://maps.googleapis.com/maps/api/directions/json?origin=START_LOCATION&destination=END_LOCATION&key=YOUR_API_KEY

Request Method:
GET

Purpose:
This API is used to track the user's running route by calculating distance, drawing a path (polyline) on the map, and updating the user's run progress in real-time.

Request Format
Headers:

No custom headers are required.

Parameters:

origin: Starting latitude and longitude.

destination: Ending latitude and longitude.

key: Google Maps API key.

(Other optional parameters depending on usage: mode=walking, waypoints, etc.)

Response Format
Body Example:

routes: Contains the polyline and detailed step-by-step route info.

distance: Estimated distance between start and end.

duration: Estimated time to complete.

Authentication:
An API key (key parameter) is required and must be passed in the URL query parameters.

## Request and Response Formats: 
### Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema. 

## Authentication: 
### Description of any authentication mechanisms used (e.g. API keys and how they are managed).

