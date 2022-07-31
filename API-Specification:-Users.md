Here are all of the available APIs for the scheduling system. It is broken up by the following topics
* [Users APIs](#user-apis)
* [[ Courses APIs  |API Specification: Courses ]]
* [[ Preferences APIs |API Specification: Preferences]]
* [[ Schedule APIs |API Specification: Schedule]]


_Please note:_

1. For cases where you see non-primitive data types in the form data, please refer to our [database documentation](https://github.com/seng499-company2/Documentation/wiki/Backend#database-schemas) for detailed information.
2. Due to the nature of this topic, the real data returned produces a long response. Therefore, to make this document more readable some example request and response data have been shorten as indicated by **...** in the example

# User APIs
This document contains information about the following user API(s):
* [Login](#login)
* [Get All Professors](#get-all-professors)
* [Create new professor](#create-new-professor)
* [Update Professor](#update-professor)
* [Delete Professor](#delete-professor)

## Login
Authenticates the user’s credentials against the database, and returns a Sliding JWT token (valid for 24H). Subsequent requests require this token in the header, see [authorization and permissions](#authorization-and-permissions) for more information. 

### Authentication and Permissions
N/A

### URL
POST api/login/

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| username | string | netlink id | required | 
| password | string | netlink account password | required |

### _Example Request Data_
```
{
    "username": "rlittle",
    "password": "professor123"
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| token | string | JWT token needed to authenticate further requests | 

### _Example Responses_
**Success**

Code: 200 OK
```
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoic2xpZGluZyIsImV4cCI6MTY1OTMzOTA1OSwiaWF0IjoxNjU5MjUyNjU5LCJqdGkiOiJjYTg1YTI1OWZkNTI0NjFkOGNjOWI4ZDljODY1NzcwNyIsInJlZnJlc2hfZXhwIjoxNjU5MzM5MDU5LCJ1c2VyX2lkIjo2MywiaXNfc3VwZXJ1c2VyIjp0cnVlLCJ1c2VybmFtZSI6ImFkbWluIiwiZW1haWwiOiJhZG1pbkBleGFtcGxlLmNvbSIsImZpcnN0X25hbWUiOiJBZG1pbiIsImxhc3RfbmFtZSI6IkFkZGVkIn0.lAEFrL_64mJORHJi7UrF0O3WKDpqoFR42e3gtKPcc2o"
}
```

**Error**

Code: 401 Unauthorized
```
{
    "detail": "No active account found with the given credentials"
}
```

**Error**

Code: 400 Bad Request
```
{
    "password": [
        "This field is required."
    ]
}
```


## Get All Professors
Get all of the professors in the system.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin. 

### URL
GET /api/users/

### Request Form Data
N/A

### _Example Request Data_
N/A

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| List of users | AppUser | Prof information |

### _Example Response_
**Success**

Code: 200 OK
```
[
    {
        "user": {
            "username": "cberg",
            "first_name": "Celina",
            "last_name": "Berg",
            "email": "cberg@uvic.ca",
            "is_superuser": false
        },
        "prof_type": "RP",
        "is_peng": false,
        "is_form_submitted": true
    },
    {
        "user": {
            "username": "bbird",
            "first_name": "Bill",
            "last_name": "Bird",
            "email": "bbird@uvic.ca",
            "is_superuser": false
        },
        "prof_type": "RP",
        "is_peng": false,
        "is_form_submitted": true
    },
]
```

## Create New Professor
Create a new professor based on information given and create associated preferences with default values.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/users/

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| user | User | Basic user information | required | 
| prof_type | string | type of professor | Optional |
| is_peng | boolean | indicates if user has their PENG | Optional |
| is_form_submitted | boolean | indicates if user has submitted their preferences | required |

### _Example Request Data_
```
{
    "user": {
        "username": "seng_prof",
        "password": "snek",
        "first_name": "sengg",
        "last_name": "add",
        "email": "sengg@test.ca",
        "is_superuser": false
    },
    "prof_type": "TP",
    "is_peng": false,
    "is_form_submitted": false
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| user | AppUser | User information |

### _Example Response_
**Success**

Code: 201 Created
```
{
    "user": {
        "username": "seng_admin",
        "first_name": "sengg",
        "last_name": "add",
        "email": "sengg@test.ca",
        "is_superuser": true
    },
    "prof_type": "TP",
    "is_peng": false,
    "is_form_submitted": false
}
```

**Error**

Code: 400 Bad Requests
```
is_form_submitted
```

## Update Professor
Update a professor's information. 

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/users/{professor-username}

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| user | User | Basic user information | required | 
| prof_type | string | type of professor | Optional |
| is_peng | boolean | indicates if user has their PENG | Optional |
| is_form_submitted | boolean | indicates if user has submitted their preferences | required |

### _Example Request Data_
```
{
    "user": {
        "username": "seng_prof",
        "password": "snek",
        "first_name": "sengg",
        "last_name": "update",
        "email": "update_email@test.ca",
        "is_superuser": false
    },
    "prof_type": "TP",
    "is_peng": false,
    "is_form_submitted": false
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| user | AppUser | User information |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "user": {
        "username": "seng_prof",
        "first_name": "sengg",
        "last_name": "update",
        "email": "update_email@test.ca",
        "is_superuser": false
    },
    "prof_type": "TP",
    "is_peng": false,
    "is_form_submitted": false
}
```

**Error**

Code: 404 Not Found

## Delete Professor
Delete professor from the system.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
DELETE /api/users/{professor-username}

### Request Form Data
N/A

### _Example Request Data_
N/A

### Response Form Data
N/A

### _Example Response_
**Success**

Code: 204 No Content

**Error**

Code: 404 Not Found

## Authorization and Permissions
For requests that require authorization, the header must contain the following:
```
Authorization: Bearer <JWT Token>
```
where the token will authenticate the user before responding to the request. 

The token also has the following user information encoded:
* is_superuser
* username
* email
* first_name
* last_name

which are used to determine what user is making the request and if they are an admin or not with the `is_superuser` field.

If any requests that require authentication are sent without it, it will return:

**Error**

Code: 401 Unauthorized
```
{
    "detail": "Given token not valid for any token type",
    "code": "token_not_valid",
    "messages": [
        {
            "token_class": "SlidingToken",
            "token_type": "sliding",
            "message": "Token is invalid or expired"
        }
    ]
}
```

If the user does not have permissions to perform the request (e.g. not an admin), it will return:

**Error**

Code: 403 Forbidden
```
{
    "detail": "You do not have permission to perform this action."
}
```
