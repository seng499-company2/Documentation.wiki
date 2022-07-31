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

#### RESTful API
Our custom API acts as the application's interface between the Frontend UI and the Backend server. The full API specification is found here: [Frontend-Backend RESTful API Specification](https://github.com/seng499-company2/Documentation/wiki/API-Specification#backend-to-frontend)


### Design Decisions
- **Class-based Views** - We extend all classes defined in `<app>/views.py` from `rest_framework.views.APIView` for better separation of HTTP methods across our API specification.

- **Vertical Slicing of Apps** - Each of our system components - Users, Preferences, Courses & Schedule - consists of a full vertical slice of the system's [stack](#drf).

- **User Authentication & Authorization Patterns** - *User Authentication*: To authenticate users, subclassed from Django's native User model from `django.contrib.auth`, against stored credentials in the system and provide them with a time-limited JWT access token, which are used to authenticate all subsequent requests from a unique user session.
*Admin Request Authentication*: To use ClassBased-Views authentication from `authentication.TokenAuthentication`, which checks the request’s Authorization HTTP header for the expected token. Also checking the `user.is_staff` field in the Django User model for permissions.

- **Containerization** - To improve the development workflow via rapid deployment of applications, and isolation of resources & dependencies.


### Database Schemas
TODO


### Deployment
#### AWS EC2 Instance (Prod)
...

#### CI/CD Pipeline
...

## Development Onboarding

### Prerequisites
This application uses Django 4.0, which requires Python >=3.8. This application uses PostgreSQL; to run migrations, see [Database Migrations](#database-migrations).

### Setup

### Running Locally

### Testing

### CI/CD

### Style Guide 
