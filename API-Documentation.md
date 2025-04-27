
# Purpose: 
### Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats. 

# API Endpoints: 

## 1. Google Maps API
### Base URL:
No external base URL — Google Maps is integrated using the Google Maps SDK through FlutterFlow.

### Endpoint:
No direct API endpoint is used. The Google Maps widget pulls map data through the SDK.

### Full Path:
N/A — SDK integration within the mobile app handles map rendering.

### Request Method:
N/A

### Purpose:
The Google Maps SDK is used to display a live, interactive map inside the app during a run. It tracks the user's current GPS location, updates a moving marker as the user runs, and allows real-time distance tracking based on the user's path.

### Request Format
Headers:

No custom headers are required.

Parameters:

Google Maps API Key is embedded in the app configuration.

The SDK automatically accesses the device’s current location (with user permission).

### Response Format
Body:
N/A — All map rendering and updates happen inside the app’s interface through the SDK.
The app tracks:

Real-time user location.

Distance traveled (calculated within the app).

### Authentication:
Authentication is handled through the embedded Google Maps API Key configured in the app settings (FlutterFlow -> Settings -> Integrations -> Google Maps).

# Request and Response Formats: 
### Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema. 

## Google Maps API
### Headers:

No custom HTTP headers are required.

### Parameters:

API Key: Configured inside the app (FlutterFlow project settings).

Device Location Access: Requires permission from the user to access device GPS/location services.

### Body Content:

No request body is sent.

The Google Maps SDK automatically requests map tiles and location data internally once permission is granted.

# Authentication: 
### Description of any authentication mechanisms used (e.g. API keys and how they are managed).
## Google Maps API 
The Google Maps API key is stored securely in the FlutterFlow project settings under Integrations > Google Maps.
It authenticates the app's access to Google Maps services without requiring user sign-in.
Key restrictions (based on platform and allowed APIs) are managed through the Google Cloud Console to protect the key from unauthorized use.



