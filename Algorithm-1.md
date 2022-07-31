# Design
Algorithm 1 assigns professor and timeslots to courses for one scheduling year, according to a set of hard and soft constraints. It takes as input a set of course sections to schedule, where each section has been assigned to a semester, and a set of professors that can be assigned, including their qualifications and teaching preferences. Algorithm 1 is implemented as a python package called 'coursescheduler' which can be installed from pypi.

## Technologies Used
- <code>pytest</code> for testing
- <code>flake8</code> for linting
- <code>black</code> for code formatting

## Schedule Generation
The algorithm is executed by calling <code>coursescheduler.generate_schedule()</code> with valid inputs as defined in the API specification. This triggers the following execution stages:<br>

*Basic Flow of Algorithm*
1. Validate input against API specification
2. Convert inputs to internal data structures
3. Assign professors to courses, satisfying hard constraints
4. Improve assignment of professors to courses, according to soft constraints
5. Assign timeslots to courses, satisfying hard constraints
6. Improve assignment of timeslots to courses, according to soft constraints
7. Convert internal data structures to output conforming to API specification
8. On success, return generated schedule; otherwise return descriptive error message.

These stages are executed in a thread; if an error or timeout occurs, the thread terminates and returns an error message. These stages are detailed in the next section.
  
## Execution Stages
### Input Validation
. . . 

### Conversion to Internal Data Structures
. . . 

### CSP 1: Assignment of Professors to Courses 
. . . 

### CSP 2: Assignment of Timeslots to Courses
. . . 

### Conversion from Internal Data Structures
. . . 

## Directory Structure
```
/
├── .github/workflows                  #CI github workflow
├── src                   
│   ├── coursescheduler    
│   │   ├── temp_json_input      
│   │   │   ├── professor_object.json  #Mock professor input  
│   │   │   └── schedule_object.json   #Mock course input 
│   │   ├── __init__.py 
│   │   ├── constraints.py             #Constraint classes
│   │   ├── csp.py                     #CSP class, search algorithms
│   │   ├── datamodels.py              #Conversions to and from internal data structures
│   │   ├── models.py                  #Input validation
│   │   ├── scheduler.py               #Configuration and execution of algorithm.
│   │   └── verifyconstraints.py               
│   └── local_dev.py                   #For debugging, quick testing 
└── tests                              #Test suite.
.gitignore
LICENSE
README.md                  
pyproject.toml             #Used for setup.py to hold dependencies 
requirements.txt           #Package dependencies
setup.py                   #Used for building package for pypi
```
## Design Decisions 
### Constraint Satisfaction Programming
. . . 

### Problem Decomposition
. . . 

# Development
## Prerequisites, Setup, and Tests
. . . 

## Debugging and Quick Testing
. . . 

## CI
. . . 

## Deployment
. . . 

## Style Guide
Python programming using [PEP-8](https://pep8.org/)
