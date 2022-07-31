# Design
Algorithm 2 is tasked with **predicting** course offering class **capacities** for the scheduler. Its inputs are a schedule for a given year, historical course enrolment data and historical program enrolment data. The algorithm was implemented as a python package called 'capacityforecaster' which can be installed from testpypi using pip. 

## Technologies Used
This entire repo is a python package so all contents are related to that. This repo also contains files related to CI/CD and the necessary files related to uploading the package to test pypi.

The following are the python packages are used throughout for different uses:
* `pytest` used for testing
* `jsonpickle` used for json formatting
* `pmdarima` used for statistical module
* `setuptools` used for uploading package to pypi

## Architecture
The following is a data flow diagram of the modules within the `capacityforecaster` python package.
![alt text](https://github.com/seng499-company2/Documentation/blob/main/imgs/Forcaster%20Module%20Architecture.png "Module Architecture")
Each module has a specific purpose which will be explained in more detail below. Blue modules help with processing and directing data while the two red modules are the main forecasting modules used to predict capacities for class sizes. 

## Forecaster
**API specification** can be found in the [integration page](https://github.com/seng499-company2/Documentation/wiki/Integration)

***Basic Flow of Algorithm***
1. Forecaster starts by 
   * validating the given inputs, 
   * computing bounds for max and min number of seats to assign, 
   * and preprocessing the inputs.
2. It then determines which courses should use the statistical or heuristic approach.
3. Then it forecasts capacities using determined approaches.
4. After it does a check to make sure all values make sense.
5. Then it post-processes the data.
6. And finally does one last sanity check.
  
## Modules
### Pre-processor
This modules purpose is to validate and process the input data (json converted to python dict) by converting it into an intermediary object that makes the data easier to work with for the other modules. 

Its main tasks are to:
* Validate input data
* Compute bounds
* Create intermediary object
* Mark static courses
* Collect only necessary fields from schedule (courses, capacities, etc)
* Link historical course enrolment data to each course

Further documentation can be found in the code: [preprocessor.py](https://github.com/seng499-company2/algorithm2/blob/master/src/forecaster/preprocessor.py)

### Determinator
This modules purpose is to determine which of the forecasting modules to use for each course. This depends on how much course enrolment data there is as well as manual overrides if wanted.

Its main tasks are to:
* Mark courses for either statistical or heuristic forecasting
* Allow for manual overrides of which forecasting approach to use

Further documentation can be found in the code: [determination.py](https://github.com/seng499-company2/algorithm2/blob/master/src/forecaster/determination.py)

### Statistical 
This modules purpose is to forecast capacities using historical enrolment data as input. The module uses python `pmdarima` package (a package that implements auto ARIMA) to forecast capacities given historical course enrolment data. The capacities are determined using statistical time series forecasting where the optimal parameters for the model are calculated for each dataset.

Its main tasks are to:
* Assign a capacity for each course marked by the guarantor

Further documentation can be found in the code: [statistical.py](https://github.com/seng499-company2/algorithm2/blob/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/src/forecaster/statistical.py)

### Heuristic
This modules purpose is to forecast capacities using historical program enrolment data as input.  The module calculates the capacities in multiple ways depending on how much input data it's given. 

The main heuristic is the program growth which is calculated using the enrolment data input. To get the capacity this heuristic is multiplied by the previous years enrolment for that class in that term. 

If there is no previous year enrolment data for that course then a second heuristic is used which calculates the average capacity for every other course in that same level (eg 3rd year courses) and uses that as the capacity for that course.

The last heuristic is a hard coded capacity as follows:
* For a 1st year course -> capacity = 100
* For a 2nd year course -> capacity = 80
* For a 3rd year course -> capacity = 60
* For a 4th year course -> capacity = 50
* For none of the above -> capacity = 80

Its main tasks are to:
* Guarantee a capacity for each course marked by the guarantor

Further documentation can be found in the code: [heuristic.py](https://github.com/seng499-company2/algorithm2/blob/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/src/forecaster/heuristic.py)

### Guarantor
This modules purpose is to verify the output is guaranteed to be as expected. It makes sure all courses from input are in the output, all courses have a capacity filled in, and that the total number of seats assigned isn't beyond our calculated bounds of max and min enrolment.

Its tasks are to:
* Check all course offerings from input are present in output
* Check that all course offerings have a positive integer capacity
* There is a normal amount of seats assigned for the year for the given yearly enrolment
* Verify both the intermediate object before it is preprocessed and the final output object as well

Further documentation can be found in the code: [guarantor.py](https://github.com/seng499-company2/algorithm2/blob/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/src/forecaster/guarantor.py)
 
### Post-processor
This modules purpose is to convert the intermediate object back into the input object. Basically, it adds the capacities generated by the forecasting modules from the intermediate object to the final output object. 

Its tasks are to:
* Move capacities from internal object to final output object 
* Split up capacities from a course offering between the course offering sections (if more than 1)

Further documentation can be found in the code: [postprocessor.py](https://github.com/seng499-company2/algorithm2/blob/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/src/forecaster/postprocessor.py)

## Directory Structure
```
/
├── .github/workflows      #CI/CD github workflows
├── data                   #Data used for testing
│   ├── mock               #Mock data inputs
│   └── real               #Realistic data inputs 
├── src/forecaster
│   ├── static_files       #Data used if no input data is provided
│   ├── __init__.py
│   ├── constants.py       #Stores all packages constants for easier maintainer editing
│   ├── determination.py   
│   ├── forecaster.py      #Main package function forecast, starting point of package
│   ├── guarantor.py
│   ├── heuristic.py
│   ├── postprocessor.py
│   ├── preprocessor.py
│   └── statistical.py
└── test                   #Test suite
.gitignore
LICENSE
README.md                  
pyproject.toml             #Used for setup.py to hold dependencies 
requirements.txt           #Package dependencies
setup.py                   #Used for building package for pypi
```
## Design Decisions 
### Modularity
This package was designed with modularity in mind. As the diagram in the architecture section shows there are four helper modules that are designed to aid the forecasting modules with data validation, processing, and verification. The two forecasting modules are basically two options for how the capacities are forecasted. These are dynamically chosen for which courses to forecast depending on input data but they can also be manually overridden to use or another. These could also easily be swapped out for another forecasting module should a better option be developed in the future

### Output Guarantee
One of the design decisions was to guarantee a capacity output even with no historical data. Given a valid input (correct schedule object) capacityforecaster will guarantee an output even with no historical data. Of course the more historical data is provided the better the forecasting.

# Development
## Prerequisites
**Python 3.8+**
## Setup
Install package to use forecaster
1. Open terminal/cmd-prompt 
2. Run `pip install -i https://test.pypi.org/simple/ capacityforecaster`

Upgrade package if package was updated to a newer version
1. Open terminal/cmd-prompt 
2. Run `python3 -m pip install --upgrade capacityforecaster`

Install repo for development
1. Clone repo to local machine
2. `cd` into repo on local machine in terminal/cmd-prompt 
3. \*Optional\* create virtual environment for repo
4. Run `pip install -r requirements.txt`

## Test
Once repo is cloned and dependencies installed:
1. Open terminal/cmd-prompt
2. Navigate to repo
3. Run `pip install .`
4. Run `cd test`
5. Run `python -m pytest` to run all tests or run `python -m pytest <name of test file>.py` to run a specific test file

## CI/CD
Github actions is used for both continuous integrations (CI) and continuous deployment (CD). Two yaml files can be found in the [.github/workflows](https://github.com/seng499-company2/algorithm2/tree/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/.github/workflows) directory which each correspond to CI and CD. 

[CI](https://github.com/seng499-company2/algorithm2/blob/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/.github/workflows/continuous_integrations.yml) involves running our tests on some different versions of python each time a push or merge(to master) is performed

[CD](https://github.com/seng499-company2/algorithm2/blob/5a363e0c95fd877540ef8d78b5e7cdb6ae2a2157/.github/workflows/continuous_%20deployment.yml) involves building the package and uploading it to test pypi each time a merge(to master) is performed
## Style Guide
Python programming using [PEP-8](https://pep8.org/)






