Contents:
- [/api/User](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#apiuser)
  - [/Login](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#login)
  - [/Register](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#register)
  - [/GetUser](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#getuser)

***

# /api/User

## /Login

|||
|---|---|
|Description|Get a JWT for an existing user|
|Type|POST|
|URL structure|`http://localhost:5000/api/User/login`|
|Authentication|None|
|Body|JSON|
|Returns|JSON; The JWT|
|||

Sample body:
```json
{
  "userName": "string",
  "password": "string"
}
```
Sample response:
```json
{
  "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJJRCI6IjFiMTU2ZTY3LTVhZmItNGZmMi1hYzRmLTY4NjVmZWI5NzFiYiIsIlVzZXJuYW1lIjoieW9yZ3VzIiwicm9sZSI6IlVzZXIiLCJuYmYiOjE2MTIzMzg5NzIsImV4cCI6MTYxMjkwODAwMCwiaWF0IjoxNjEyMzM4OTcyfQ.dneQidggMu9FD7UXBzn5td3phX3OIgp7y4BygHTqq5Un5D67xH1jZTRQpi9Zqcq76mODvUToAo7j4PFdJtIdtg"
}
```

## /Register

|||
|---|---|
|Description|Add an account to the database and get a JWT|
|Type|POST|
|URL structure|`http://localhost:5000/api/User/register`|
|Authentication|None|
|Body|JSON|
|Returns|JSON; The JWT|

Sample body:
```json
{
  "userName": "string",
  "email": "user@example.com",
  "firstName": "string",
  "lastName": "string",
  "password": "string"
}
```
Sample response:
```json
{
  "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJJRCI6IjFiMTU2ZTY3LTVhZmItNGZmMi1hYzRmLTY4NjVmZWI5NzFiYiIsIlVzZXJuYW1lIjoieW9yZ3VzIiwicm9sZSI6IlVzZXIiLCJuYmYiOjE2MTIzMzg5NzIsImV4cCI6MTYxMjkwODAwMCwiaWF0IjoxNjEyMzM4OTcyfQ.dneQidggMu9FD7UXBzn5td3phX3OIgp7y4BygHTqq5Un5D67xH1jZTRQpi9Zqcq76mODvUToAo7j4PFdJtIdtg"
}
```

## /GetUser

|||
|---|---|
|Description|Get a user via his UserName|
|Type|GET|
|URL structure|`http://localhost:5000/api/User/GetUser?UserName=test`|
|Authentication|None|
|Body|None|
|Returns|JSON; The object of the user|
|||

Sample response:
```json
{
  "profilePictureURL": "https://avatars.githubusercontent.com/u/75525529?s=60&v=4",
  "roles": [
    {
      "name": "User"
    }
  ],
  "friends": [
  ],
  "languages": [
    {
      "id": "cf40034d-75d7-4792-821d-c16220a5b928"
    }
  ],
  "technologies": [
    {
      "id": "907421d9-1b60-411b-b780-85e65a004b56"
    }
  ],
  "posts": [
    {
      "id": "850d0655-72cb-4477-b69b-35e8645db266"
    }
  ],
  "userName": "test",
  "email": "test@bg.com",
  "firstName": "Test",
  "lastName": "Test"
}
```