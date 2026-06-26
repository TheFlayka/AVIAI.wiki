# API Requests
There you can find API documentary of project. All requests, their responses and how it works. In common, all requests to backend start with ***/api/***

Also, if you get bad response, it has always the same structure(validations have different strcuture):
```json
"success": "false",
"status": 400, // Depend on request
"message": "Something wrong", // Depend on request
"error": {} // Only if error is from server(500)
```
Like this structure, successful response also has this sctructure
```json
"success": "true",
"status": 200, // Depend on request
"message": "Ok", // Depend on request
"data": {} // Depend on request
```

## User module
There is a basic operations to interact with user. You can register, login, get, change, delete and recover your profile.

### Register new user
You must to enter special body: 
```json
"username": "@example", // minimum 3 symbols
"name": "Test",
"surname": "", // optional
"password": "secret12" // minimum 6 symbols
```
from url `/api/users POST` you will get successful **201** response without data. It will add user to database

### Login user to system
You must to enter special body: 
```json
"username": "", // minimum 3 symbols
"password": "" // minimum 6 symbols
```
from url `/api/users/profile/login POST` you will get successful **200** response without data.  
You will get cookies: access_token, refresh_token. In DB user get refresh_token data(field)

### Get profile information
from url `/api/users/profile GET` you will get successful **200** response with data:
```json
"data": {
  "username": "@example",
  "name": "Test",
  "surname": "",
  "createdAt": "2026-06-25T16:22:23.437Z",
  "passwordChangedAt": "2026-06-25T16:25:14.890Z"
}
```

### Change profile information
You must to enter special body(All data there is optional, but if you want to change `username`, you must space password: 
```json
  "name": "Test changing",
  "surname": "it will work",
  "username": "@example1",
  "password": "secret12"
```
from url `/api/users/profile PUT` you will get successful **200** response without data

### Change password of user
You must to enter special body: 
```json
  "oldPassword": "secret12",
  "newPassword": "123456"
```
from url `/api/users/profile/password PUT` you will get successful **200** response without data

### Delete user(soft delete)
from url `/api/users/profile DELETE` you will get successful **200** response without data.  
In database your profile will get "Date" in field `deletedAt`. Your refresh_token in database and cookies with access and refresh tokens will be removed

### Recovery user
You must to enter special body: 
```json
  "username": "@example",
  "password": "secret12"
```
from url `/api/users/profile/recovery POST` you will get successful **200** response without data.  
Field `deletedAt` will be set to null

### Logout user
from url `/api/users/profile/logout POST` you will get successful **200** response without data.  
Cookies will be removed, in database field `refreshToken` will be set null



