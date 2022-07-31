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
**Success**

Code: 200 OK
```
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoic2xpZGluZyIsImV4cCI6MTY1OTMzOTA1OSwiaWF0IjoxNjU5MjUyNjU5LCJqdGkiOiJjYTg1YTI1OWZkNTI0NjFkOGNjOWI4ZDljODY1NzcwNyIsInJlZnJlc2hfZXhwIjoxNjU5MzM5MDU5LCJ1c2VyX2lkIjo2MywiaXNfc3VwZXJ1c2VyIjp0cnVlLCJ1c2VybmFtZSI6ImFkbWluIiwiZW1haWwiOiJhZG1pbkBleGFtcGxlLmNvbSIsImZpcnN0X25hbWUiOiJBZG1pbiIsImxhc3RfbmFtZSI6IkFkZGVkIn0.lAEFrL_64mJORHJi7UrF0O3WKDpqoFR42e3gtKPcc2o"
}
```

**Error**

Code:
```
```

**Error**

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

**Error**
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

Code
```
```

## Update Professor
***
Update a professor's information. 

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/users/{professor-username}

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
| list of users | AppUser | User information |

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

**Error

Code
```
```


## Delete Professor
***
Delete professor from the system.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
DELETE /api/users/{professor-username}

### Request Form Data
N/A

### _Example Request_
```
```

### Response Form Data
N/A

### _Example Response_
**Success**

Code: 204 No Content
```
```

**Error**

Code
```
```


# Courses APIs

## Get All Courses
***
Get all courses and their information.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
GET /api/courses/

### Request Form Data
n/a

### _Example Request_
```
n/a
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| list of users | AppUser | User information |

### _Example Response_
**Success**

Code: 200 OK
```
[
    {
        "course_code": "CSC111",
        "course_title": "Fundamentals of Programming with Engineering Applications",
        "pengRequired": {
            "fall": true,
            "spring": true,
            "summer": false
        },
        "yearRequired": 1,
        "fall_sections": [
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            },
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            }
        ],
        "spring_sections": [
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            },
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            }
        ],
        "summer_sections": []
    },
    {
        "course_code": "CSC225",
        "course_title": "Algorithms and Data Structures I",
        "pengRequired": {
            "fall": false,
            "spring": false,
            "summer": false
        },
        "yearRequired": 2,
        "fall_sections": [
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            },
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            }
        ],
        "spring_sections": [
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            },
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            }
        ],
        "summer_sections": [
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            },
            {
                "professor": null,
                "capacity": 0,
                "maxCapacity": 250,
                "timeSlots": []
            }
        ]
    }
]
```

**Error**

Code
```
```

# Preference APIs

# Schedule APIs

## Authorization
Header
```
Authorization: Bearer <JWT Token>
```