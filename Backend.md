The server-side system for the business logic of the university scheduling application.

## Design
### Technologies Used
- Python >= v3.8
- Django v4.0.1
- Django Rest Framework v3.13.1
- Docker 
- PostgreSQL (containerized)
- SimpleJWT v5.2.0
- A few project-specific custom dependencies defined in `requirements.py` & `requirements-testpypi`.

### Architecture
#### DRF
The Backend system follows the Django REST Web Framework (DRF), and uses vertical slicing, where we have an overall project that contains settings and a router that targets each application within the project. Then within each application, we have a serializer, viewset, router, and model.

DRF (Django REST Framework) is composed of 3 layers:
- **Serializer** - Converts the records stored in the database and defined by django models into a format that is transmittable via an API
Usually this is in the form of JSON

- **Viewset** - Defines the functions (CRUD) which will be available via the API, and defines all other necessary business logic for the application.

- **Router** - Defines the URLs which will provide access to each viewset
Surface layer, DRF routers bundles all the URLs needed for a given viewset

There are also models created by django that are used to interact with the DB.

#### System Components/Apps
- `/users` - AppUser model stack for system user accounts (administrators, professors)
- `/preferences` - Preferences model stack for teaching preference records for UVIC professors
- `/courses` - Courses model stack which represent the Frontend-facing course information, viewable by an admin user and used to link frontend inputs to the Schedule-side data models
- `/schedule` - Schedule model and all nested models implement the specification requirements needed to generate a valid university schedule.

#### RESTful API
Our custom API acts as the application's interface between the Frontend UI and the Backend server. The full API specification is found here: [Frontend-Backend RESTful API Specification](https://github.com/seng499-company2/Documentation/wiki/API-Specification#backend-to-frontend)


### Design Decisions
- **Class-based Views** - We extend all classes defined in `<app>/views.py` from `rest_framework.views.APIView` for better separation of HTTP methods across our API specification.

- **Vertical Slicing of Apps** - Each of our system components - Users, Preferences, Courses & Schedule - consists of a full vertical slice of the system's [stack](#drf).

- **User Authentication & Authorization Patterns** - *User Authentication*: To authenticate users, subclassed from Django's native User model from `django.contrib.auth`, against stored credentials in the system and provide them with a time-limited JWT access token, which are used to authenticate all subsequent requests from a unique user session.
*Admin Request Authentication*: To use ClassBased-Views authentication from `authentication.TokenAuthentication`, which checks the request’s Authorization HTTP header for the expected token. Also checking the `user.is_staff` field in the Django User model for permissions.

- **Containerization** - To improve the development workflow via rapid deployment of applications, and isolation of resources & dependencies.


### Database Schemas
![scheduler_django_models.png](https://github.com/seng499-company2/Documentation/blob/main/imgs/scheduler_django_models.png)


### Deployment

After doing a thorough and careful comparison ([deployment report](https://docs.google.com/document/d/12BIbUfy8PcUx8_SZv8LXNFMAzxrmTzSx_-kDTz-JR2w/edit#heading=h.f27z7y7md78c)) of a few different deployment platforms, we decided to deploy our system on AWS.

#### AWS EC2 Instance (Prod)
For our production instance, we decided to host it on an AWS EC2 instance. One of the reasons to go with EC2 instead of ECS (which was the logical choice since our app is containerized) was to create a platform independence with our deployment (CD) mechanism (explained below). In addition, for better performance and data persistence we created an external database for the production instance (AWS RDS). For the main app we created an EC2 instance, and followed the below mentioned steps so that the system can be deployed programatically.

* Install `docker`
* Install `docker compose` (new version without the `-`)
* Edit the sshd config on the instance to allow ssh connections
* Set up a Github deploy key (for our repo) on the instance with only read access to pull the latest changes from master.

#### Github CD workflow

We use a [Github workflow](https://github.com/seng499-company2/back-end/blob/main/.github/workflows/aws-CD.yml) to deploy the app to the EC2 instance. The workflow uses this [Github Action](https://github.com/marketplace/actions/ssh-remote-commands) to set up and run commands remotely over ssh. Largely, the Github action runs a script to do the following on the EC2 instance:

* `cd` into `$HOME` and remove the current clone of our repo (if it exists)
* Using the deploy key set up, re-clone the repo to get the latest version of our repo
* Create the `.env.prod` file - this file is created on the fly to avoid hardcoding (and committing) secrets (AWS and database creds) in our repo
  * These secrets are saved and fetched from Github secrets - the reason here is twofold, a) this secures our prod instance as our repo is public, b) it creates a nice separation and platform independence - one could just switch the creds of the server and database to wherever they want to deploy the app and run the script. This script doesn't assume that the system is hosted on AWS.
* Lastly, the script stops and remove all running containers and images (to conserve storage and other resources) and starts the app using `docker compose`

## Development Onboarding

### Prerequisites
This application uses Django 4.0.1, which requires Python >=3.8. This application uses PostgreSQL; to run migrations, see [Database Migrations](#database-migrations).

### Setup
To run the application, first make sure you have [docker](https://docs.docker.com/desktop/) and [docker compose](https://docs.docker.com/compose/install/) installed.


### Running Locally
To build and run the application, from the root directory run:
```
docker-compose up --build   //Add -d flag to run the containers in the background (detached mode)
```

Now in a separate terminal, apply any missing migrations using the command. The scheduler_service will say `You have # unapplied migration(s)` when starting the docker container if you are missing them.
```
docker-compose exec web python manage.py migrate
```

Then go to [http://localhost:8000/](http://localhost:8000/) to see the Django app up and running. 
To stop the docker containers either use `ctrl c` if not running in detached mode or use the command
```
docker-compose down # Add -v flag to remove the volumes along with the containers
```
-----

To populate the database with pre-configured courses & professor information, open a shell in the scheduler container and then run the following bash script from the repository's root:
```
./init_db.sh
```

The script populates the database and writes to the `data/` directory. The script makes sure the initialization is only one once.
If run a second time, the script would skip the initialization step. **Note**: The database is populated via a custom Python script, `initialize.py`, and the CSV files found in `\db_initialization`. The values of entries in the CSV files can be safely edited as per the column headers configured - for further changes, please familiarize with the parser script (changes are at your own risk).

#### (Re)Populating the database in production
To do the above in Production, `psql` into the database and run the following commands:
```
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;

GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
```

and then ssh into the production server and run through the regular initialization procedure.

### Future Development
This project was built using the GitFlow workflow model, where development was done in features and branched directly off of `main` for development, then features were put up for PR before being merged into `main`. The current state of the project exists on the `main` branch.

Since the app has been containerized, any changes that you make will be picked up by Docker as long as the application is running. 

When developing the app, if you add or modify Django `models`, you will have to apply them to the database. See the [Database Migrations](#database-migrations) sections for more information. If you have the admin user created as well, you can hit the admin endpoint through [http://localhost:8000/admin](http://localhost:8000/admin) to view users, groups and any registered models you've created. More information found in [Django Admin Page](#django-admin-page).

#### Database Migrations

When developing, if you create or modify models you need to apply them to the database.

First you need to tell Django that you made some changes to the models and you would like the changes to be stored as a migration.

To do this, ensure that the application and database are running in Docker and in a terminal use the following command:

```
docker-compose exec web python manage.py makemigrations
```

Now create those model tables in the database:

```
docker-compose exec web python manage.py migrate
```

This will take all the migrations that haven't been applied and runs them against your db.

#### Django Admin Page
Django created a useful admin interface where you can manage the data in the application. It can be reached by the admin endpoint `http://<running_application>/admin/`, which allows you view your data and modify it as needed.

To access this interface, create an admin user in the database. This can be done with the command:
```
docker-compose exec web python manage.py createsuperuser --email admin@example.com --username admin
```
It will ask you to insert a password. Please remember the password as you will use it to login. 

To view a specific model's data from the admin interface, it needs to be registered within the app's admin file. Please check out the [Django Documentation](https://docs.djangoproject.com/en/4.0/intro/tutorial02/#introducing-the-django-admin) for an example and more information. Once it is setup, go to [http://localhost:8000/admin](http://localhost:8000/admin) to access it. 

### Testing
To test the application, ensure that the app is running with Docker. Then open up a new terminal. 

Within the root folder, run the command

```
docker-compose exec web python manage.py test
```

It will run the tests and notify you of any failures. Currently, the system is configured with 63 unit tests across all Django apps.

To run a specific app's test cases, use the command

```
docker-compose exec web python manage.py test <app_name>
```

OR alternatively, on Unix-like systems: 

```
$ ./test.sh
```  

will bring up all docker containers, run the tests, and teardown the docker containers.

Lastly, for the full documentation of developer-related help, see the README in the repository.

### CI/CD
We run two GitHub workflows:
* **Django CI** - This workflow runs all our tests with the latest version of the app and makes sure we add no breaking changes. This runs on every push (even in dev/feature branches) on a PR.
* **AWS CD** - This is the workflow that deploys the application to a server (EC2 instance) but the script is platform independent (as explained above). Unlike the above workflow, we only trigger this workflow when we tag a release on GitHub. This way we can be sure about what version of the code is running in production and we can be super selective and careful about deploying to production - making sure no bugs or breaking changes get in production.

### Style Guide 
We would recommend following [PEP 8](https://peps.python.org/pep-0008/) style guide for Python best practices, however it is not enforced in this project. 