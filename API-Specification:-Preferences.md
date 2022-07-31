Here are all of the available APIs for the scheduling system. It is broken up by the following topics
* [[ User APIs |API Specification: Users]]
* [[ Courses APIs |API Specification: Courses]]
* [Preference APIs](#preference-apis)
* [[ Schedule APIs |API Specification: Schedule]]

_Please note:_

1. For cases where you see non-primitive data types in the form data, please refer to our [database documentation](https://github.com/seng499-company2/Documentation/wiki/Backend#database-schemas) for detailed information.
2. Due to the nature of this topic, the real data returned produces a long response. Therefore, to make this document more readable some example request and response data have been shorten as indicated by **...** in the example

# Preference APIs
This document contains information about the following preference API(s):
* [Get Preferences as Admin](#get-preferences-as-admin)
* [Update Preferences as Admin](#get-preferences-as-admin)
* [Get Preferences as Prof](#get-preferences-as-prof)
* [Update Preferences as Prof](#get-preferences-as-prof)

## Get Preferences as Admin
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

## Update Preferences as Admin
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

## Get Preferences as Prof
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

## Update Preferences as Prof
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
