The ORGA API is a REST API.

# Endpoints

# Security
The API depends on HTTPS. It provides user authentication and each user requires authoriation to access certain endpoints defined by its role(s).

## Authentication
The user can log in using the endpoint /api/v1/system/user/login. The endpoint expects a basic HTTP authentication header with username and password. If those match a valid user in the database a token is generated and returned in the response with HTTP status 200. The response contains the base64 encoded username and token in the field 'auth'. If the given credentials are invalid the HTTP status 401 is returned.
All other endpoints require a HTTP 'Authentication' header with the returned token.
The token is stored for the given user in the database and will be invalidated 1 hour after the last API request.
To log off the enpoint /api/v1/system/user/logoff is provided. It will return the HTTP status 401 on successfull loggoff.

## Authorization
The API defines the required user role for each endpoint and method. If the user is unauthorized the HTTP status 403 is returned. To give an user access to certain endpoints the user entry in /api/v1/system/user/<id> must be altered by an user with the admin role.