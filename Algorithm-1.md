# Design
Algorithm 1 assigns professor and timeslots to courses for one scheduling year, according to a set of hard and soft constraints. It takes as input a set of course sections to schedule, where each section has been assigned to a semester, and a set of professors that can be assigned, including their qualifications and teaching preferences. Algorithm 1 is implemented as a python package called 'coursescheduler' which can be installed from pypi.

## Technologies Used
- <code>pytest</code> for testing
- <code>flake8</code> for linting
- <code>black</code> for code formatting

## Architecture
The algorithm uses constraint satisfaction programming to generate the schedule. In constraint satisfaction programming, a problem is modelled as a constraint satisfaction problem (CSP), then solved using a search algorithm. A CSP consists of the following elements:
- A set of variables
- A set of possible values (domain) for each variable
- A set of constraints on how values can be assigned to variables

There are two types of constraints: hard constraints (which *must* be satisfied) and soft constraints (which *ought* to be satisfied). Each constraint can apply to one or more variables of the CSP. A search is performed to find an assignment of values to variables that satisfies all hard constraints, and maximizes the satisfaction of the soft constraints.

The architecture of this algorithm is based on a simple CSP architecture given in [Classic Computer Science Problems in Python](https://freecontent.manning.com/constraint-satisfaction-problems-in-python/), by David Kopec. An overview of its classes and their interactions is given below:

| Class | Description |
| --- | --- |
| `CSP` |  Stores the variables, domains, and constraints defining a CSP.<br> Implements and executes search algorithms to solve the CSP. |
| `Constraint` | Base class for hard constraints.<br> Stores references to the variables to which a constraint applies. <br> Subclasses must implement the `satisfied()` function, which returns a boolean indicating whether the constraint is satisfied. |
| `SoftConstraint` | Base class for soft constraints.<br> Stores references to the variables to which a constraint applies. <br> Subclasses must implement the `satisfaction_score()` function, which returns a float in the range [0, 1], indicating the degree to which the constraint is satisfied. |

A CSP can then be defined and solved as follows:
1. Implement and instantiate the constraints, passing to each the set of variables to which the constraint applies.
2. Instantiate the CSP, passing it the variables, domains, and constraints.
3. Execute one or more search algorithms of the CSP class to produce a solution.

Further documentation can be found in the code: [csp.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/csp.py)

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

The algorithm decomposes the problem into two CSPs: in the first, professors are assigned to courses; and in the second, timeslots are assigned to courses. Each CSP is solved by first finding a solution satisfying all hard constraints, then optimizing on the result to increase the satisfaction of soft constraints.

The stages above are executed in a thread; if an error or timeout occurs, the thread terminates and returns an error message. These stages are detailed in the next section.

Dataflow Diagram:
<img width="1063" alt="Screen Shot 2022-07-31 at 1 42 17 PM" src="https://user-images.githubusercontent.com/49790257/182044591-71ee34f0-3078-43e8-bc13-3a87b49a6a5b.png">


  
## Execution Stages
### Input Validation
This stage checks if the input conforms to the API specification. If the input does not conform, an exception is thrown with a descriptive error message. This prevents the algorithm from executing on erroneous input, which makes it easy to tell if errors are caused by incorrect input formatting, or by the algorithm itself.<br>

Further documentation can be found in the code: [models.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/models.py)

### Conversion to Internal Data Structures
This stage converts the inputs into data structures optimized for use by the algorithm. This improves the efficiency and readability of the algorithm, and helps decouple the algorithm from changes made to the API specification.<br>

Further documentation can be found in the code: [datamodels.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/datamodels.py)

### CSP 1: Assignment of Professors to Courses 
This stage assigns professors to all course sections in the input. It is solved in two steps:
1. Backtracking search to find a solution satisfying all hard constraints.
2. Local search on the result of the backtracking search, to optimize for soft constraints.

The backtracking search uses the minimum-remaining-values heuristic for variable-selection, which greatly increases its efficiency. When professors are considered for assignment to a course, they are considered in descending order of their preference to teach that course; this results in a more optimal result from the backtracking search, even before the local search is performed. And for each course, the set of possible professors is limited to only those qualified, thereby reducing the size of the search space.

Further documentation can be found in the code: [csp.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/csp.py), [constraints.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/constraints.py)

### CSP 2: Assignment of Timeslots to Courses
This stage assigns timeslots to all course sections in the input, where all assignments must be valid given the result of CSP 1. It is solved in two steps:
1. Backtracking search to find a solution satisfying all hard constraints.
2. Local search on the result of the backtracking search, to optimize for soft constraints. 

The minimum-remaining-values heuristic is again used for the backtracking search. When timeslots are considered for assignment to a course, Monday-Thursday and Tuesday-Wednesday-Friday configurations are always considered before 3-hour configurations, and are also considered in alternation; this encourages an even distribution of timeslots across all days of the week, and avoids assigning 3-hour timeslots when possible, thereby partially satisfying the soft constraints before the local search is performed.

Further documentation can be found in the code: [csp.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/csp.py), [constraints.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/constraints.py)

### Conversion from Internal Data Structures
This stage converts the internal data structures storing the generated schedule into an output conforming to the API specification.

Further documentation can be found in the code: [datamodels.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/datamodels.py)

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
Constraint satisfaction programming was selected from a variety of candidate approaches due to its flexibility and ease of implementation: CSP code is very modular, and can me modified easily to include many constraints and search algorithms. The backtracking search with variable- and value-selection heuristics was chosen to solve for hard constraints since it was the simplest approach likely to meet our performance expectations. The local search was chosen for soft constraints since it was relatively straightforward to implement and produced good results. The majority of the execution time is currently spent on the local search; future work could involve improving its efficiency.

### Problem Decomposition
The scheduling problem is decomposed into two CSPs to improve performance, since this decomposition greatly reduces the size of the search space for the backtracking search. Local search is used to optimize for soft constraints, since backtracking search does not easily accommodate soft constraints. 

### Backtracking Search Optimizations
Both backtracking searches use the minimum-remaining-values heuristic for variable selection since this heuristic provided a greater speedup than the degree heuristic for variable selection, which was also implemented. Forward-checking (where the search space is dynamically reduced as the search progresses) was implemented but ultimately not used, since the additional overhead outweighed the benefits when tested on representative inputs, resulting in a slightly slower execution time.

### Constraints
#### Hard Constraints
There are hard constraints created for each of the constraints that must be satisfied in the scheduler algorithm. Currently some hard constraints are not implemented using the CSP constraint class, but directly in the domain assignment. 
These hard constraints include:
- Qualified Course Prof: The professors are only assigned to courses they are qualified for. 
- Course Requires PENG: Only the professors with PENG's are assigned to courses that require a PENG.
- Research Professor Semester Off: Ensures the researching professor will get 1 semester off of their closing from their `preferredNonTeachingSemester`. 

Hard Constraints currently in use:
- Professor Teaching Load: Ensures the professor's maximum teaching load, an integer, is not violated.
- Course Time Slot Conflicts: Courses in the same year will not have conflicting time slots. And a professor's courses will not conflict.  
- Professor On Leave: The professor that is on leave will not be scheduled:
- > Currently only considers the teaching professors in need of 1 or 2 semesters off, as the `teachingObligations` will always be satisfied and the researching professors will always have their leave fulfilled. 


#### Soft Constraints
The soft constraints are split into 2 classes. One class for CSP 1, and one class for CSP 2. Each constraint class is used to evaluate a candidate schedule against a subset of the soft constraints, returning a value in the range [0, 1], indicating the degree to which the candidate schedule satisfies the soft constraints.

Soft Constraints for CSP 1:
1. Professors are assigned to courses they prefer.
2. Professors are assigned to the number of courses per semester they prefer.

Soft Constraints for CSP 2:
1. Professors are scheduled to teach during hours they prefer.
2. Professors are scheduled to teach in timeslot configurations they prefer (ie 50-minute blocks on Tuesday, Wednesday, and Friday, 80-minute blocks on Monday and Thursday, or a 170-minute block on one day of the week).

In each CSP, the first soft constraint listed is given a greater weight than the second. This weighting is currently hard-coded in the return statement of the `satisfaction_score()` function of each soft constraint class. 

Further documentation can be found in the code: [constraints.py](https://github.com/seng499-company2/algorithm1/blob/main/src/coursescheduler/constraints.py)

***


# Development
## Prerequisites, Setup, and Tests
Setup instructions for development and testing can be found in the [README](https://github.com/seng499-company2/algorithm1/blob/main/README.md).

## Debugging and Quick Testing
To debug and test without having to rebuild the package, run [local_dev.py](https://github.com/seng499-company2/algorithm1/blob/main/src/local_dev.py). This executes <code>generate_schedule()</code> using the mock inputs in the [temp_json_input](https://github.com/seng499-company2/algorithm1/tree/main/src/coursescheduler/temp_json_input) directory.

## CI
Github actions is used for continuous integration (CI). The configuration yaml file can be found in the [.github/workflows](https://github.com/seng499-company2/algorithm1/tree/main/.github/workflows) directory.

## Deployment
. . . 

## Outputs
### Good Inputs
If the algorithm is passed an input following the algorithm specification document, found here: [Algorithm Specification](https://docs.google.com/document/d/163L7pv6w5Z38rUrl2EwRJq-A9ZLllCIO9uYbUkdxi2s/edit?usp=sharing). The algorithm will output a valid schedule for the following calendar year (fall, spring, summer).

More information about inputs and Backend to Algorithm 1 integration can be found here [[Integration|Integration]]
### Overconstrained Input
If the algorithm is passed over constrained inputs, it will return an error. Each error will display a general message of the possible error. In the case of over-constraints, the algorithm is unable to place a professor to a course where they are qualified and available. The error will be displayed as shown below.

<img width="554" alt="Screen Shot 2022-07-30 at 7 09 27 PM" src="https://user-images.githubusercontent.com/49790257/182006634-bc13120a-91a6-492a-8f4e-718827b85233.png">

When this error is produced, it means the CSP algorithm was unable to find an assignment for a professor to course, or course to time slot. In this case, the input would need to be loosened. The overconstrained error mainly occurs when a professor that has a PENG and is qualified and willing to teach a specific course is unavailable for that term.  


### Erroneous Outputs
If the algorithm is passed incorrectly formatted input, it will throw a schema error specifying the exact error. Below is an example of an input where the professor time preferences are set to None, when they should be an empty list or filled out. 
<img width="1012" alt="Screen Shot 2022-07-30 at 7 14 31 PM" src="https://user-images.githubusercontent.com/49790257/182006754-fc775518-370b-4439-9bab-c320ec45de2c.png">


## Style Guide
Python programming using [PEP-8](https://pep8.org/)
