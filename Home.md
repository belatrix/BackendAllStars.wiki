# Backend Belatrix AllStars

This document is under construction.

## Endpoints reference

### /api/docs
+ Expected result: Swagger API Documentation (web browser)

![Swagger API](http://i.imgur.com/hkHA5PW.png)

### /api/employee/authenticate/
+ Method: **POST**
+ Parameters: _username=usuario&password=clave_
+ Expected result: Authentication flow, return _token_ and _user_id_
+ Example:

`    curl -X POST -d "username=usuario&password=clave" http://localhost:8000/api/employee/authenticate/`

