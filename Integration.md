# Backend to Frontend
Integration is achieved with a RESTful API, which is interacted with through HTTP requests from the Frontend system.

Here are all of the available APIs for the scheduling system. It is broken up by the following topics:
* [[ User APIs |API Specification: Users]]
* [Courses APIs](#courses-apis)
* [[ Preferences APIs |API Specification: Preferences]]
* [[ Schedule APIs |API Specification: Schedule]]

Cross-Origin Resource Sharing (CORS) is used to safely share resources between the frontend and backend systems. The backend/response Access-Control-Allow-Origin header allows the frontend origin to access its resources.

# Plug and Play
The system is able to plug and play the Algorithm 1 and Algorithm 2 system from company 1. The backend is able to interchange between company 2 (our company) and company 1 algorithms. Within the [generate schedule](https://github.com/seng499-company2/Documentation/wiki/API-Specification:-Schedule#generate-schedule) endpoint, a user is able to specify which company's algorithm to use by setting the company id in the URL path to 1 or 2 for company 1 or company 2, respectively. 

The backend sends the same formatted data for company 1's algorithm 1 and 2, and receives a generated schedule in return. Since Company 1's algorithms uses Pypi packages, the backend can specify which package to use to generate the schedule. More information can be found in [schedule views.py](https://github.com/seng499-company2/back-end/blob/main/schedule/views.py)


# Backend to Algorithm 1
This sections assumes that the coursescheduler python package has already been installed. If not yet installed, view the [Algorithm 1 wiki page](https://github.com/seng499-company2/Documentation/wiki/Algorithm-1) under the "Prerequisites, Setup, and Tests" subsection.

## Schedule Generation Function
coursescheduler has a single API function call:
```python
generate_schedule(professors, schedule, jsonDebug=False)
```
### Inputs
* `professors` is a python list of dictionaries. Each dictionary corresponds to one professor, and includes information about the professor's qualifications and preferences.

e.g.
```python
[
  {
    "id": "1",
    "name": "Jane Doe",
    "isPeng": true,
    "facultyType": "RESEARCH",
    "teachingObligations": 3,
    "coursePreferences": [
      {
        "courseCode": "CSC225",
        "enthusiasmScore": 78
      },
      ...
    ],
    "preferredTimes": {
      "fall": {
        "monday": [["8:30", "14:30"], ["16:30", "18:30"]],
        "tuesday": [["8:30", "16:30"]],
        "wednesday": [...],
        "thursday": [...],
        "friday": [...]
      },
      "spring": {
        "monday": [],
        "tuesday": [],
        "wednesday": [],
        "thursday": [],
        "friday": []
      },
      "summer": null
    },
    "preferredCoursesPerSemester": {
      "fall": 3,
      "spring": 0,
      "summer": 0
    },
    "preferredNonTeachingSemester": "SPRING",
    "preferredCourseDaySprads": [ "MTh", "TWF", "F" ]
  },
  {
    "id": "2",
    ...
  },
  ...
]
```

Note that:
- In `coursePreferences`, the range of possible enthusiasm scores is 0 - 195.
- In `preferredTimes`, each semester must be either null, or a dictionary of lists, where each list contains zero or more elements. If a semester is null, it indicates that the professor is on leave for that semester, and so will not be scheduled during that semester. If a list is empty for some day, it indicates no preference for that day.
- `preferredCourseDaySpreads` indicates the timeslot configurations preferred by the professor. `TWF` indicates 50-minute blocks on Tuesday, Wednesday, and Friday, `MTh` indicates 80-minute blocks on Monday and Thursday, and `M`, `T`, `W`, `Th`, and `F` indicate a 170-minute block on the corresponding day.

`schedule` is a python dictionary of lists. Each list contains information about the courses to be scheduled for one semester.

e.g.
```python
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
          "professor": null,
          "maxCapacity": null,
          "capacity": 140,
          "timeSlots": []
        },
        {
          "professor": null,
          "maxCapacity": null,
          "capacity": 60,
          "timeSlots": []
        }
      ]
    },
    {
      "course": {
        "code": "ENGR110"
        "title": "Design and Communication I",
        "pengRequired": {
          "fall": false,
          "spring": false,
          "summer": false
        },
        "yearRequired": 1
      },
      "sections": [
        {
          "professor": {
            "id": "100",
            "name": "John Doe"
          },
          "maxCapacity": null,
          "capacity": 140,
          "timeSlots": [
            {
              "dayOfWeek": "TUESDAY",
              "timeRange": ["8:30", "9:20"]
            },
            {
              "dayOfWeek": "WEDNESDAY",
              "timeRange": ["8:30", "9:20"]
            },
            {
              "dayOfWeek": "FRIDAY",
              "timeRange": ["8:30", "9:20"]
            }
          ]
        },
        ...
      ]
    },
  ],
  "spring": [
  ...
  ],
  "summer": [
  ...
  ]
}
```

Note that:
- Professors may be either null, or a dictionary specifying a professor. If a professor is specified, it will not be modified by the algorithm.
- Timeslots must be a list which is either empty, or contains dictionaries defining a valid timeslot configuration. Valid timeslot configurations are any of the following:
  - The same 50-minute block on each of Tuesday, Wednesday, and Friday
  - The same 80-minute block on each of Monday and Thursday
  - A 170-minute block on any day of the week.
- If a timeslot configuration is specified, it will not be modified by the algorithm.

If a schedule is generated successfully, the algorithm will return an object having the same structure as `schedule`, but with all fields specified (ie where every course section has been assigned a professor and timeslots). Also note that `maxCapacity` and `capacity` are not used by algorithm 1; they are outputs of algorithm 2, and are included only so they can be returned with the final output.

If `jsonDebug` is set to `True`, then `professors` and `schedule` are ignored, and the mock inputs in the [temp_json_input](https://github.com/seng499-company2/algorithm1/tree/main/src/coursescheduler/temp_json_input) directory of the algorithm 1 repo are used.

### Errors
#### Overconstrained Input Error
If the algorithm is passed over constrained inputs, it will return an error. Each error will display a general message of the possible error. In the case of over-constraints, the algorithm is unable to place a professor to a course where they are qualified and available. The error will be displayed as shown below.

<img width="554" alt="Screen Shot 2022-07-30 at 7 09 27 PM" src="https://user-images.githubusercontent.com/49790257/182006634-bc13120a-91a6-492a-8f4e-718827b85233.png">

When this error is produced, it means the CSP algorithm was unable to find an assignment for a professor to course, or course to time slot. In this case, the input would need to be loosened. The overconstrained error mainly occurs when a professor that has a PENG and is qualified and willing to teach a specific course is unavailable for that term.  


#### Erroneous Outputs 
If the algorithm is passed incorrectly formatted input, it will throw a schema error specifying the exact error. Below is an example of an input where the professor time preferences are set to None, when they should be an empty list or filled out. 
<img width="1012" alt="Screen Shot 2022-07-30 at 7 14 31 PM" src="https://user-images.githubusercontent.com/49790257/182006754-fc775518-370b-4439-9bab-c320ec45de2c.png">


# Backend to Algorithm 2
This section assumes that the capacityforecaster python package has already been installed. If not yet installed, view the [Algorithm2](https://github.com/seng499-company2/Documentation/wiki/Algorithm-2) wiki page under the "Setup" subsection.
## Forecaster Function
capacityforecaster has a single API function call:
```python
forecast(course_enrolment, program_enrolment, schedule, force_flag, logging_level, cutoff_year)
```
### Inputs
* `course_enrolment` is a python list of dictionaries each for a historical course offering

e.g. 
```python
[
  {
    "term": "202309",
    "sequenceNumber": "A01",
    "maximumEnrollment": 250,
    "enrollment": 10,
    "subjectCourse": "CSC225"
  },
  {
    ...
  }
]
```
*example has fields missing as it only includes the ones needed for this algorithm
```python
default = None #which signals forecaster to use its preloaded course enrolment data
````
* `program_enrolment` is a python dictionary of dictionaries with enteries for each years enrolment data

e.g.
```python
{
"2014" :
    { "1" : 84,
        "2" : 68,
        "2T" : 8,
        "3" : 54,
        "4" : 21,
        "5" : 17,
        "6" : 4,
        "7" : 1
    },
"2015" : {...}
}
```
```python
default = None #which signals forecaster to use its preloaded program enrolment data
```
* `schedule` is a python dictionary with entries for each semester containing a list of all course offerings.

e.g. 
```python
{
    "fall" :[
        {"course":{"code":"CSC225"}, 
        "sections":[
            {"capacity":10, "maxCapacity": 20},
            {...}
            ]
        },
        {...}
        ],
    "spring" :[...],
    "summer" :[...],
}
```
*example has fields missing as it only includes the ones needed for this algorithm
```python
default = None #which signals forecaster to use its preloaded course enrolment data
```
* `force_flag` is an int that tells forecaster which algorithms to use for forecasting
```python 
int force_flag = 0 #force heuristic forecasting
int force_flag = 1 #force statistical (ARIMA) forecasting
int force_flag = 2 #automatic mode, dynamically decide which courses get which approach
```
```python
default = 2 #automatic mode
```
* `logging_level` is an int which is stored in the following 5 logging variables starting from most verbose(Debug) to least(Critical)
```python
int logging_level = logging.Debug
int logging_level = logging.Info
int logging_level = logging.Warning
int logging_level = logging.Error
int logging_level = logging.Critical
```
```python
default = logging.Info #fairly verbose output
```

* `cutoff_year` is an int which tells the forecaster to only use historical data up to that year (eg 2018)
```python
default = None #no cutoff
```
### Errors

Exception: `Value Error` = Invalid input, either: 
* incorrect input object structure,
* fields missing in input object or
* incorrect type for a field.

Exception: `Algorithm 2 failed to produce an output: <Status>` where `<Status>` can be one of:
* `MISSING_ASSIGMENT` = capacity not assigned for a course
* `BOUNDS_ERROR`      = total seats greater than max or seats lower than min
* `MALFORMED_OUTPUT`  = number of courses in output doesn't match input
* `MISSING_CLASS`     = course missing from output

## Example Script
In this example we are going forecast a schedule using pre-created inputs loaded from json files which can be found in the [data](add data dir link here) directory in the Algorithm 2 repo. It then reads the capacities from the schedule object and exports them to a csv file. This script assumes the package has already been installed via pip and it assumes the 3 input json files are in the same directory as this script.
```python
from forecaster.forecaster import forecast
import json
import csv

def get_schedule_alg2_mock():
    with open("2021Schedule.json") as json_file:
        return json.load(json_file)

def get_historic_course_data():
    with open("historicCourseData2021.json") as json_file:
        return json.load(json_file)

def get_program_enrollment_data():
    with open("programEnrollmentData.json") as json_file:
        return json.load(json_file)

historical_data = get_historic_course_data()
previous_enrollment = get_program_enrollment_data()
schedule = get_schedule_alg2_mock()

schedule = forecast(historical_data, previous_enrollment, schedule, logging.Info)

with open("schedule_w_capacities.json", "w") as outfile:
	json_object = json.dump(schedule, outfile) 

with open('schedule_capacities.csv', 'w', newline='') as file:
	writer = csv.writer(file)

	for term in schedule:
		writer.writerow([term])
		for course_offering in schedule[term]:
			capacity = 0
			for section in course_offering['sections']:
				capacity += section['capacity']
			writer.writerow([None,course_offering['course']['code'],capacity])
```