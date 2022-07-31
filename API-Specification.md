# User APIs

## Login
***
Authenticates the user’s credentials against the database, and returns a Sliding JWT token (valid for 24H). Subsequent requests require this token in the header. The token also has the following user information encoded:
* is_superuser
* username
* email
* first_name
* lastname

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
Success
Code: 200 OK
```
{
"token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoic2xpZGluZyIsImV4cCI6MTY1OTMzMTMxNSwiaWF0IjoxNjU5MjQ0OTE1LCJqdGkiOiJlMWI1MjdjNmM0MDM0Yjk1YTdhNjg2OGM0Y2Q0NTI5YSIsInJlZnJlc2hfZXhwIjoxNjU5MzMxMzE1LCJ1c2VyX2lkIjo2MywiaXNfc3VwZXJ1c2VyIjp0cnVlLCJ1c2VybmFtZSI6ImFkbWluIiwiZW1haWwiOiJhZG1pbkBleGFtcGxlLmNvbSIsImZpcnN0X25hbWUiOiJBZG1pbiIsImxhc3RfbmFtZSI6IkFkZGVkIn0.ZgK4NHMLXTbMkNynikqlU1VkFodXBqkGGZELERUOYPo"
}
```

Error
Code:
```
```

Error
Code: 
```
```


## Get All Professors
***
Get all of the professors in the system.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin. 

### URL
GET /api/users/

### Request Form Data
n/a

### _Example Request_
```
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| list of users | AppUser | User information |

### _Example Response_
Success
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

Error
Code
```
```

## Create New Professor
***
Create a new professor based on information given and create associated preferences with default values.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/users/

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| username | string | netlink id | required | 
| password | string | netlink account password | required |

### _Example Request_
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
| list of users | AppUser | User information |

### _Example Response_
Success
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

Error
Code
```
```


# Courses APIs

# Preference APIs

# Schedule APIs

## Authorization
Header
```
Authorization: Bearer <JWT Token>
```