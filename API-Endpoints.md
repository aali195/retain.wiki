# API Endpoints
This section includes all the public API endpoints that can be used for 3rd party extensions. 

A UI for the API is provided through the Django REST framework and can be accessed using any internet browser. Navigating to the link will lead to a page where the endpoint resides. Use the same fields shown for whatever calls that you plan on making.


## Authentication
Retain uses Session and token authentication and requires the user to be authenticated to make use of these end points.


# Login
/api/v1/auth/login/

An email does not need to be provided. You will receive a Token back after logging in.


# Logout
/api/v1/auth/logout/

Allows you to logout of the session.

Registration is currently not supported but may be added in the future.


# Get all visible collections
/api/v1/collections/

/api/v1/collections/  


# Get statements of visible collection
/api/v1/collections/1/statements/


# Get collections created by user



# Create new statements for created collections


# Get user settings
/api/v1/user/settings

# Update (PUT/PATCH) user settings
/api/v1/user/settings 

# Get user subscriptions


# Create new subscriptions


# Get statement to learn


# Create progress for statement


# Get statement to review


# Update statement progress

