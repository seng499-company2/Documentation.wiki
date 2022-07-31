TODO: Add error response

TODO: Figure out what to do for request for data

TODO: Add jwt token header info

Here are all of the available APIs for the scheduling system. It is broken up by the following topics
* [Users APIs](#user-apis)
* [Courses APIs](#courses-apis)
* [Preference APIs](#preference-apis)
* [Schedule APIs](#schedule-apis)

Please note that due to the nature of this topic the real data return produces quite a long response, therefore some example requests and response data have been shorten as indicating by **...** to make this document more readable.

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
| list of courses | course | Course information |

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

## Create Course
***
Create a new course with given information.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/courses/

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| course | course | course information | required | 

### _Example Request_
```
{
        "course_code": "SENG599",
        "course_title": "This test course does not exist",
        "pengRequired": {
            "fall": true,
            "spring": true,
            "summer": false
        },
        "yearRequired": 3,
        "fall_sections": [
            {
                "professor": {"id": 0, "name": "Boss Hog"},
                "capacity": 251,
                "maxCapacity": 300, 
                "timeSlots": []

            }
        ],
        "spring_sections": [],
        "summer_sections": []
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| course | course | Course information |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "course_code": "SENG599",
    "course_title": "This test course does not exist",
    "pengRequired": {
        "fall": true,
        "spring": true,
        "summer": false
    },
    "yearRequired": 3
}
```

**Error**

Code
```
```

## Get Course
***
Get a course's information that is being offered along with the professors who are willing to teach it. 

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/courses/{course_code}

### Request Form Data
N/A

### _Example Request_
```
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| course | course | Course information |
| willingProfessors | User | Professor willing to teach |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "Course": {
        "course_code": "SENG499",
        "course_title": "Design Project II",
        "pengRequired": {
            "fall": false,
            "spring": false,
            "summer": false
        },
        "yearRequired": 4,
        "fall_sections": [],
        "spring_sections": [],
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
    },
    "willingProfessors": {
        "12": {
            "username": "ljackson",
            "name": "LillAnne Jackson",
            "willingness": 2
        },
        "5": {
            "username": "ddamian",
            "name": "Daniela Damian",
            "willingness": 3
        }
    }
}
```

**Error**

Code
```
```

## Update Course
***
Update a course's information.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/courses/{course_code}

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| course | course | course information | required | 

### _Example Request_
```
{
    "course_code": "SENG599",
    "course_title": "This test course does not exist, but has been updated",
    "pengRequired": {
        "fall": true,
        "spring": true,
        "summer": false
    },
    "yearRequired": 3,
    "fall_sections": [
        {
            "professor": {"id": 0, "name": "Boss Hog"},
            "capacity": 251,
            "maxCapacity": 300, 
            "timeSlots": []

        }
    ],
    "spring_sections": [],
    "summer_sections": []
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| course | course | Course information |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "course_code": "SENG499",
    "course_title": "Design Project II",
    "pengRequired": {
        "fall": false,
        "spring": false,
        "summer": false
    },
    "yearRequired": 4,
    "fall_sections": [],
    "spring_sections": [],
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
```

**Error**

Code
```
```

## Delete Course
***
Delete a course

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
DELETE /api/courses/{course_code}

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

# Preference APIs

## Get a Professor's Preference
***
As an admin, get the preferences for a professor and full list of course codes.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
GET /api/preferences/{professor-id}

### Request Form Data
n/a

### _Example Request_
n/a

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| resource | preference | user preference |
| course_code | string | Course name |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "resource": {
        "professor": "cberg",
        "is_submitted": true,
        "taking_sabbatical": false,
        "sabbatical_length": "NONE",
        "sabbatical_start_month": 0,
        "preferred_times": {
            "fall": {
                "friday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "monday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "tuesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "thursday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "wednesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ]
            },
            "spring": {
                "friday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "monday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "tuesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "thursday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "wednesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ]
            },
            "summer": {
                "friday": [],
                "monday": [],
                "tuesday": [],
                "thursday": [],
                "wednesday": []
            }
        },
        "courses_preferences": {
            "CSC111": {
                "difficulty": 1,
                "willingness": 2
            },
            ...
            "SENG499": {
                "difficulty": 0,
                "willingness": 0
            }
        },
        "preferred_non_teaching_semester": "summer",
        "preferred_courses_per_semester": {
            "fall": 1,
            "spring": 2,
            "summer": 0
        },
        "preferred_course_day_spreads": [
            "F",
            "Th",
            "T",
            "W"
        ]
    },
    "course_codes": [
        "ECE360",
        ...
        "MATH122"
    ]
}
```

**Error**

Code
```
```

## Update Preferences
***
As an admin, update the preferences for a professor.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/preferences/{professor-id}

### Request Form Data
n/a

### _Example Request_
```
{
    "professor": "cberg",
    "is_submitted": true,
    "taking_sabbatical": true,
    "sabbatical_length": "HALF",
    "sabbatical_start_month": 1,
    "preferred_times": {
        "fall": {
            "friday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "monday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "tuesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "thursday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "wednesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ]
        },
        "spring": null,
        "summer": null
    },
    "courses_preferences": {
        "CSC111": {
            "difficulty": 1,
            "willingness": 2
        },
        ...
        "SENG499": {
            "difficulty": 0,
            "willingness": 0
        }
    },
    "preferred_non_teaching_semester": "",
    "preferred_courses_per_semester": {
        "fall": 1,
        "spring": 0,
        "summer": 0
    },
    "preferred_course_day_spreads": [
        "F",
        "Th",
        "T",
        "W"
    ]
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| preference | preference | user preference |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "professor": "cberg",
    "is_submitted": true,
    "taking_sabbatical": true,
    "sabbatical_length": "HALF",
    "sabbatical_start_month": 1,
    "preferred_times": {
        "fall": {
            "friday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "monday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "tuesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "thursday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "wednesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ]
        },
        "spring": null,
        "summer": null
    },
    "courses_preferences": {
        "CSC111": {
            "difficulty": 1,
            "willingness": 2
        },
        ...
        "SENG499": {
            "difficulty": 0,
            "willingness": 0
        }
    },
    "preferred_non_teaching_semester": "",
    "preferred_courses_per_semester": {
        "fall": 1,
        "spring": 0,
        "summer": 0
    },
    "preferred_course_day_spreads": [
        "F",
        "Th",
        "T",
        "W"
    ]
}
```

**Error**

Code
```
```

## Get Preferences
***
Get the preferences for the logged in professor.

### Authentication and Permissions
Requires JWT Token in header.

### URL
GET /api/preferences/

### Request Form Data
n/a

### _Example Request_
n/a

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| resource | preference | user preference |
| course_code | string | Course name |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "resource": {
        "professor": "cberg",
        "is_submitted": true,
        "taking_sabbatical": false,
        "sabbatical_length": "NONE",
        "sabbatical_start_month": 0,
        "preferred_times": {
            "fall": {
                "friday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "monday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "tuesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "thursday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "wednesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ]
            },
            "spring": {
                "friday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "monday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "tuesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "thursday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ],
                "wednesday": [
                    [
                        "8:30",
                        "9:00"
                    ],
                    ...
                    [
                        "21:30",
                        "22:00"
                    ]
                ]
            },
            "summer": {
                "friday": [],
                "monday": [],
                "tuesday": [],
                "thursday": [],
                "wednesday": []
            }
        },
        "courses_preferences": {
            "CSC111": {
                "difficulty": 1,
                "willingness": 2
            },
            ...
            "SENG499": {
                "difficulty": 0,
                "willingness": 0
            }
        },
        "preferred_non_teaching_semester": "summer",
        "preferred_courses_per_semester": {
            "fall": 1,
            "spring": 2,
            "summer": 0
        },
        "preferred_course_day_spreads": [
            "F",
            "Th",
            "T",
            "W"
        ]
    },
    "course_codes": [
        "ECE360",
        ...
        "MATH122"
    ]
}
```

**Error**

Code
```
```

## Update Preferences
***
Update the preferences for the logged in user.

### Authentication and Permissions
Requires JWT Token in header and professor being updated must be the logged in user.

### URL
POST /api/preferences/

### Request Form Data
n/a

### _Example Request_
```
{
    "professor": "cberg",
    "is_submitted": true,
    "taking_sabbatical": true,
    "sabbatical_length": "HALF",
    "sabbatical_start_month": 1,
    "preferred_times": {
        "fall": {
            "friday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "monday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "tuesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "thursday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "wednesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ]
        },
        "spring": null,
        "summer": null
    },
    "courses_preferences": {
        "CSC111": {
            "difficulty": 1,
            "willingness": 2
        },
        ...
        "SENG499": {
            "difficulty": 0,
            "willingness": 0
        }
    },
    "preferred_non_teaching_semester": "",
    "preferred_courses_per_semester": {
        "fall": 1,
        "spring": 0,
        "summer": 0
    },
    "preferred_course_day_spreads": [
        "F",
        "Th",
        "T",
        "W"
    ]
}
```

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| preference | preference | user preference |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "professor": "cberg",
    "is_submitted": true,
    "taking_sabbatical": true,
    "sabbatical_length": "HALF",
    "sabbatical_start_month": 1,
    "preferred_times": {
        "fall": {
            "friday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "monday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "tuesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "thursday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ],
            "wednesday": [
                [
                    "8:30",
                    "9:00"
                ],
                ...
                [
                    "21:30",
                    "22:00"
                ]
            ]
        },
        "spring": null,
        "summer": null
    },
    "courses_preferences": {
        "CSC111": {
            "difficulty": 1,
            "willingness": 2
        },
        ...
        "SENG499": {
            "difficulty": 0,
            "willingness": 0
        }
    },
    "preferred_non_teaching_semester": "",
    "preferred_courses_per_semester": {
        "fall": 1,
        "spring": 0,
        "summer": 0
    },
    "preferred_course_day_spreads": [
        "F",
        "Th",
        "T",
        "W"
    ]
}
```

**Error**

Code
```
```

# Schedule APIs
## Generate Schedule 
***
Generate a schedule using a company's algorithm.

### Authentication and Permissions
N/A

### URL
GET /schedule/{year}/{semester}/{company-id}*

**Ex.** GET /schedule/2022/FALL/1

*Please note that year and semester are not taken into consideration, just year.

### Request Form Data
n/a

### _Example Request_
n/a

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| schedule | schedule | schedule for a given year broken up by semester |

### _Example Response_
**Success**

Code: 200 OK
```
{
    "fall": [
         {
            "course": {
                "code": "CSC111",
                "title": "Fundamentals of Programming with Engineering Applications",
                "pengRequired": {
                    "fall": true,
                    "spring": true,
                    "summer": false
                },
                "yearRequired": 1
            },
            "sections": [
                {
                    "professor": {
                        "id": "18",
                        "name": "Hausi Muller"
                    },
                    "capacity": 250,
                    "maxCapacity": 250,
                    "timeSlots": [
                        {
                            "dayOfWeek": "TUESDAY",
                            "timeRange": [
                                "12:30",
                                "13:20"
                            ]
                        },
                        {
                            "dayOfWeek": "WEDNESDAY",
                            "timeRange": [
                                "12:30",
                                "13:20"
                            ]
                        },
                        {
                            "dayOfWeek": "FRIDAY",
                            "timeRange": [
                                "12:30",
                                "13:20"
                            ]
                        }
                    ]
                },
                {
                    "professor": {
                        "id": "18",
                        "name": "Hausi Muller"
                    },
                    "capacity": 128,
                    "maxCapacity": 250,
                    "timeSlots": [
                        {
                            "dayOfWeek": "TUESDAY",
                            "timeRange": [
                                "12:30",
                                "13:20"
                            ]
                        },
                        {
                            "dayOfWeek": "WEDNESDAY",
                            "timeRange": [
                                "12:30",
                                "13:20"
                            ]
                        },
                        {
                            "dayOfWeek": "FRIDAY",
                            "timeRange": [
                                "12:30",
                                "13:20"
                            ]
                        }
                    ]
                }
            ]
        },
        ...
    ],
    "spring": [
       {
            "course": {
                "code": "CSC230",
                "title": "Introduction to Computer Architecture",
                "pengRequired": {
                    "fall": true,
                    "spring": false,
                    "summer": false
                },
                "yearRequired": 2
            },
            "sections": [
                {
                    "professor": {
                        "id": "33",
                        "name": "Michael Zastre"
                    },
                    "capacity": 90,
                    "maxCapacity": 250,
                    "timeSlots": [
                        {
                            "dayOfWeek": "MONDAY",
                            "timeRange": [
                                "13:30",
                                "16:20"
                            ]
                        }
                    ]
                },
                {
                    "professor": {
                        "id": "33",
                        "name": "Michael Zastre"
                    },
                    "capacity": 30,
                    "maxCapacity": 250,
                    "timeSlots": [
                        {
                            "dayOfWeek": "MONDAY",
                            "timeRange": [
                                "13:30",
                                "16:20"
                            ]
                        }
                    ]
                }
            ]
        },
        ...
    ],
    "summer": [
        {
            "course": {
                "code": "ECE260",
                "title": "Continuous-Time Signals and Systems",
                "pengRequired": {
                    "fall": false,
                    "spring": false,
                    "summer": false
                },
                "yearRequired": 2
            },
            "sections": [
                {
                    "professor": {
                        "id": "34",
                        "name": "Michael Adams"
                    },
                    "capacity": 90,
                    "maxCapacity": 250,
                    "timeSlots": [
                        {
                            "dayOfWeek": "TUESDAY",
                            "timeRange": [
                                "11:30",
                                "12:20"
                            ]
                        },
                        {
                            "dayOfWeek": "WEDNESDAY",
                            "timeRange": [
                                "11:30",
                                "12:20"
                            ]
                        },
                        {
                            "dayOfWeek": "FRIDAY",
                            "timeRange": [
                                "11:30",
                                "12:20"
                            ]
                        }
                    ]
                },
                {
                    "professor": {
                        "id": "34",
                        "name": "Michael Adams"
                    },
                    "capacity": 30,
                    "maxCapacity": 250,
                    "timeSlots": [
                        {
                            "dayOfWeek": "TUESDAY",
                            "timeRange": [
                                "11:30",
                                "12:20"
                            ]
                        },
                        {
                            "dayOfWeek": "WEDNESDAY",
                            "timeRange": [
                                "11:30",
                                "12:20"
                            ]
                        },
                        {
                            "dayOfWeek": "FRIDAY",
                            "timeRange": [
                                "11:30",
                                "12:20"
                            ]
                        }
                    ]
                }
            ]
        },
        ...
    ]
}

```

**Error**

Code
```
```


## Authorization
Header
```
Authorization: Bearer <JWT Token>
```