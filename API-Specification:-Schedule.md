
Here are all of the available APIs for the scheduling system. It is broken up by the following topics
* [[ User APIs |API Specification: Users]]
* [[ Courses APIs |API Specification: Courses]]
* [[ Preferences APIs |API Specification: Preferences]]
* [Schedule APIs](#schedule-apis)

_Please note:_

1. For cases where you see non-primitive data types in the form data, please refer to our [database documentation](https://github.com/seng499-company2/Documentation/wiki/Backend#database-schemas) for detailed information.
2. Due to the nature of this topic, the real data returned produces a long response. Therefore, to make this document more readable some example request and response data have been shorten as indicated by **...** in the example

# Schedule APIs
This document contains information about the following schedule API(s):
* [Generate Schedule](#generate-schedule)


## Generate Schedule 
Generate a schedule using a either company 1 or 2 algorithms.

### Authentication and Permissions
N/A

### URL
GET /schedule/{year}/{semester}/{company-id}*

_*Please note:_ year and semester are not taken into consideration. Only company id is used to indicate to backend which company algorithm packages should be used to generate the schedule. This was done in order to support plug and play. 


### Request Form Data
N/A

### _Example Request_
N/A

### Response Form Data
| Parameter   | Type | Description |
| ----------- | ---- | ----------- |
| fall | schedule | schedule for the fall semester |
| spring | schedule | schedule for the spring semester |
| summer | schedule | schedule for the summer semester |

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

Code: 500 Internal Server Error
```
Error: No possible schedule found for the given constraints while assigning professors. 
```

**Error**


Code: 500 Internal Server Error
```
ERROR WITH ALGORITHMS
```

**Error**

Code: 500 Internal Server Error
```
Error generating schedule! Did you initialize the database?
```