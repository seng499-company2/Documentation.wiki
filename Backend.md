The server-side system for the business logic of the application.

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
Our custom API acts as the application's interface between the Frontend UI and the Backend server. ...


### Design Decisions
- **Class-based Views** - We extend all classes defined in `<app>/views.py` from `rest_framework.views.APIView` for better separation of HTTP methods across our API specification.

- ****


### Database Schemas

### Deployment

## Development

### Prerequisites

### Setup

### Running Locally

### Testing

### CI/CD

### Style Guide 
