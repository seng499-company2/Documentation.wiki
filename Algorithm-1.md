# Design
. . . 

## Technologies Used
. . . 

## Architecture
. . . 
  
## Execution Stages
. . . 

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
