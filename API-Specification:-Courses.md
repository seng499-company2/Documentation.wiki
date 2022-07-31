Here are all of the available APIs for the scheduling system. It is broken up by the following topics
* [[ User APIs |API Specification: Users]]
* [Courses APIs](#courses-apis)
* [[ Preferences APIs |API Specification: Preferences]]
* [[ Schedule APIs |API Specification: Schedule]]

_Please note:_

1. For cases where you see non-primitive data types in the form data, please refer to our [database documentation](https://github.com/seng499-company2/Documentation/wiki/Backend#database-schemas) for detailed information.
2. Due to the nature of this topic, the real data returned produces a long response. Therefore, to make this document more readable some example request and response data have been shorten as indicated by **...** in the example

# Courses APIs
This document contains information about the following course API(s):
* [Get All Courses](#get-all-courses)
* [Create Course](#create-course)
* [Get Course](#get-course)
* [Update Course](#update-course)
* [Delete Course](#delete-course)

## Get All Courses
Get all courses and their information.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
GET /api/courses/

### Request Form Data
n/a

### _Example Request Data_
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
Create a new course with given information.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/courses/

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| course | course | course information | required | 

### _Example Request Data_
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
Get a course's information that is being offered along with the professors who are willing to teach it. 

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/courses/{course_code}

### Request Form Data
N/A

### _Example Request Data_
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
Update a course's information.

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
POST /api/courses/{course_code}

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| course | course | course information | required | 

### _Example Request Data_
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
Delete a course

### Authentication and Permissions
Requires JWT Token in header and user must be an admin.

### URL
DELETE /api/courses/{course_code}

### Request Form Data
N/A

### _Example Request Data_
N/A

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