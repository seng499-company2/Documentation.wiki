
Here are all of the available APIs for the scheduling system. It is broken up by the following topics
* [[ User APIs |API Specification: Users]]
* [[ Courses APIs |API Specification: Courses]]
* [[ Preferences APIs |API Specification: Preferences]]
* [Schedule APIs](#schedule-apis)

Please note that due to the nature of this topic the real data return produces a long response, therefore some example requests and response data have been shorten as indicating by **...** to make this document more readable.

# Schedule APIs
Here is the list of schedule APIs:
* [Generate Schedule](#generate-schedule)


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