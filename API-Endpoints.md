Contents:
- [/api/User](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#apiuser)
  - [/Login](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#login)
  - [/Register](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#register)
  - [/GetUser](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints#getuser)
  - [/ProfilePicture](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#profilepicture)
  - [Get User By Id](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#get-user-by-id)
  - [Update User By Id](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#update-user-by-id)
  - [Delete User By Id](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#delete-user-by-id)
- [/api/Role](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#apirole)
  - [Create Role](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#create-role)
  - [Get Role By Id](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#get-role-by-id)
  - [Update Role By Id](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#update-role-by-id)
  - [Delete Role By Id](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#delete-role-by-id)
- [/api/Feed](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#apifeed)
  - [/GetPosts](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#getposts)
  - [/GetUserPosts](https://github.com/Team-Kaleidoscope/DevHive/wiki/API-Endpoints/API-Endpoints#getuserposts)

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

## /ProfilePicture

|||
|---|---|
|Description|Update the profile picture of the given User|
|Type|PUT|
|URL structure|`http://localhost:5000/api/User/ProfilePicture?UserId=27e203bd-5312-4831-9334-cd3c20e5d672`|
|Authentication|JWT, [Authorization Type 2](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|Multipart Form|
|Returns|JSON; The link to the uploaded profile picture|
|||

Sample body:
|Name|Value|
|---|---|
|Picture|`new-profile-picture.png` (this is the actual file)|

Sample response:
```json
{
  "profilePictureURL": "https://avatars.githubusercontent.com/u/75525529?s=60&v=4"
}
```

## Get User By Id

|||
|---|---|
|Description|Get a user via his Id|
|Type|GET|
|URL structure|`http://localhost:5000/api/User?Id=27e203bd-5312-4831-9334-cd3c20e5d672`|
|Authentication|JWT, [Authorization Type 2](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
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

## Update User By Id

|||
|---|---|
|Description|Modify the values in an existing user (account)|
|Type|PUT|
|URL structure|`http://localhost:5000/api/User?Id=27e203bd-5312-4831-9334-cd3c20e5d672`|
|Authentication|JWT, [Authorization Type 2](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|JSON|
|Returns|JSON; The updated user object|
|||

Sample body:
```json
{
  "userName": "string",
  "email": "user@example.com",
  "firstName": "string",
  "lastName": "string",
  "password": "string",
  "friends": [
    {
      "userName": "string"
    }
  ],
  "roles": [
    {
      "name": "string"
    }
  ],
  "languages": [
    {
      "name": "string"
    }
  ],
  "technologies": [
    {
      "name": "string"
    }
  ]
}
```
Sample response:
```json
{
  "profilePictureURL": "https://avatars.githubusercontent.com/u/75525529?s=60&v=4",
  "roles": [
    {
      "name": "User"
    }
  ],
  "friends": [],
  "languages": [
    {
      "id": "33397a3b-46eb-424f-8e19-d88dbf3e953b"
    },
    {
      "id": "cea85a74-4820-42ff-b64f-61d7e9bfc696"
    }
  ],
  "technologies": [
    {
      "id": "907421d9-1b60-411b-b780-85e65a004b56"
    }
  ],
  "posts": [],
  "userName": "test",
  "email": "test1@bg.com",
  "firstName": "Tester",
  "lastName": "Tester"
}
```

## Delete User By Id

|||
|---|---|
|Description|Delete an existing user from the database `WARNING: THIS IS IRREVERSIBLE`|
|Type|DELETE|
|URL structure|`http://localhost:5000/api/User?Id=27e203bd-5312-4831-9334-cd3c20e5d672`|
|Authentication|JWT, [Authorization Type 2](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|None|
|Returns|Nothing|
|||

***

# /api/Role

## Create Role

|||
|---|---|
|Description|Add a new Role to the DataBase|
|Type|POST|
|URL structure|`http://localhost:5000/api/Role`|
|Authentication|JWT, [Authorization Type 3](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|JSON|
|Returns|JSON; The result role object, only with the role Id|
|||

Sample body:
```json
{
  "name": "string"
}
```
Sample response:
```json
{
  "id": "1cc9773f-8d9a-4bfd-83ca-2099dc787a39"
}
```

## Get Role By Id

|||
|---|---|
|Description|Get an existing Role via it's Id|
|Type|GET|
|URL structure|`http://localhost:5000/api/Role?Id=1cc9773f-8d9a-4bfd-83ca-2099dc787a39`|
|Authentication|JWT, [Authorization Type 1](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|None|
|Returns|JSON; The role object, only with it's name|
|||

Sample response:
```json
{
  "name": "Test"
}
```

## Update Role By Id

|||
|---|---|
|Description|Modify the values (name) of an existing role|
|Type|PUT|
|URL structure|`http://localhost:5000/api/Role?Id=1cc9773f-8d9a-4bfd-83ca-2099dc787a39`|
|Authentication|JWT, [Authorization Type 3](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|JSON|
|Returns|Nothing|
|||

Sample body:
```json
{
  "name": "string"
}
```

## Delete Role By Id

|||
|---|---|
|Description|Remove an existing Role from the DataBase|
|Type|POST|
|URL structure|`http://localhost:5000/api/Role?Id=1cc9773f-8d9a-4bfd-83ca-2099dc787a39`|
|Authentication|JWT, [Authorization Type 3](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|None|
|Returns|Nothing|
|||

***

# /api/Feed

## /GetPosts

|||
|---|---|
|Description|Get a certain amount of the latest posts of a User's friends|
|Type|POST|
|URL structure|`http://localhost:5000/api/Feed/GetPosts?UserId=27e203bd-5312-4831-9334-cd3c20e5d672`|
|Authentication|JWT, [Authorization Type 1](https://github.com/Team-Kaleidoscope/DevHive/wiki/Authentication#token-validation)|
|Body|JSON|
|Returns|JSON; An array with the selected posts|
|||

Sample body:
```json
{
  "pageNumber": 1,
  "firstPageTimeIssued": "2022-01-30T18:43:01.082Z",
  "pageSize": 5
}
```
Sample response:
```json
{
  "posts": [
    {
      "postId": "850d0655-72cb-4477-b69b-35e8645db266",
      "creatorFirstName": "test",
      "creatorLastName": "Test",
      "creatorUsername": "Test",
      "message": "A sample post",
      "timeCreated": "2021-02-03T10:52:38.271647",
      "comments": [],
      "fileUrls": []
    }
  ]
}
```

## /GetUserPosts

|||
|---|---|
|Description|Get a certain amount of the latest posts from a User|
|Type|POST|
|URL structure|`http://localhost:5000/api/GetUserPosts?UserName=test`|
|Authentication|None|
|Body|JSON|
|Returns|JSON; An array with the selected posts|
|||

Sample body:
```json
{
  "pageNumber": 1,
  "firstPageTimeIssued": "2022-01-30T18:43:01.082Z",
  "pageSize": 5
}
```
Sample response:
```json
{
  "posts": [
    {
      "postId": "850d0655-72cb-4477-b69b-35e8645db266",
      "creatorFirstName": "test",
      "creatorLastName": "Test",
      "creatorUsername": "Test",
      "message": "A sample post",
      "timeCreated": "2021-02-03T10:52:38.271647",
      "comments": [],
      "fileUrls": []
    }
  ]
}
```