# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---

The API is documented in **OpenAPI 3.0.3** format.

Main documentation file in the repository:
- https://github.com/hasibmahim/personal-word-repository-deploy/blob/main/docs/openapi.yaml

When the API is running, the documentation is also served live through:
- `/docs` for Swagger UI
- `/openapi.yaml` for the raw OpenAPI document

The current public API deployment is available at:
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi`

The live documentation is available at:
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi/docs`
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi/openapi.yaml`

The documentation covers:
- all implemented resource paths
- supported HTTP methods for each path
- request headers and response headers
- request body schemas for `POST` and `PUT`
- response body schemas and examples
- error responses and status codes
- security information for authenticated endpoints
- reusable schemas, parameters, and security schemes under `components`

The media types used by the API are:
- `application/json` for normal API responses
- `application/yaml` for the raw OpenAPI document

The documentation now also reflects the final API behavior:
- `PUT` uses full resource replacement semantics
- `DELETE` returns `204 No Content`
- `400 Bad Request` responses are documented for invalid `POST` and `PUT` bodies

---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

The API is deployed as a containerized web application. The project includes a Docker-based deployment and a Rahti deployment route. Inside the container, `NGINX` acts as the web server and reverse proxy, `Gunicorn` runs the Flask application, and `Supervisor` manages both processes.

```mermaid
flowchart LR
    User((User))
    Route[Rahti Route / Public URL]
    Nginx[NGINX]
    Gunicorn[Gunicorn]
    Api[Flask API]
    Db[(SQLite database)]

    User -->|HTTPS| Route
    Route -->|HTTP| Nginx
    Nginx -->|HTTP| Gunicorn
    Gunicorn --> Api
    Api --> Db
```

Notes:
- the default project setup uses SQLite as configured by the application
- TLS termination is handled by the Rahti/OpenShift route layer
- locally, the same application can also be started with Docker Compose
- the same repository also contains separate deployments for the GUI client and the auxiliary study-pack service, but the focus of this Deadline 4 section is the main REST API deployment

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

### Flask
Flask is the main web framework used to implement the REST API. It handles routing, request processing, and application setup.

Why it is necessary:
- lightweight and well suited for a course project
- easy to combine with RESTful resource design

Possible alternatives:
- FastAPI
- Django REST Framework
- Bottle

### Flask-RESTful
Flask-RESTful is used to organize the API as resource classes and route handlers.

Why it is necessary:
- makes resource-oriented implementation cleaner
- supports structured REST resource definitions

Possible alternatives:
- plain Flask views
- Flask-Smorest
- FastAPI routers

### SQLAlchemy
SQLAlchemy is used as the ORM and database access layer.

Why it is necessary:
- maps Python classes to relational database tables
- simplifies database operations and relationships

Possible alternatives:
- Peewee
- raw SQL
- Django ORM

### SQLite
SQLite is the default database backend used by the project.

Why it is necessary:
- easy to set up
- no separate database server required
- suitable for small-scale project development and demonstration

Possible alternatives:
- PostgreSQL
- MariaDB
- MySQL

### Docker
Docker is used to package the application and its runtime environment into a container.

Why it is necessary:
- makes deployment more reproducible
- avoids “works on my machine” problems
- simplifies cloud deployment

Possible alternatives:
- direct VM/server installation
- Podman

### Docker Compose
Docker Compose is provided for local container-based startup.

Why it is necessary:
- simple local deployment workflow
- easy way to bind the instance directory and start the API

Possible alternatives:
- manual `docker build` and `docker run`
- Podman Compose

### Gunicorn
Gunicorn is used as the WSGI application server for the Flask application.

Why it is necessary:
- production-style application server
- better fit for deployment than Flask’s built-in development server

Possible alternatives:
- uWSGI
- Waitress

### NGINX
NGINX is used as the web server and reverse proxy inside the container.

Why it is necessary:
- handles incoming HTTP traffic
- forwards requests to Gunicorn
- provides a cleaner production-style setup

Possible alternatives:
- Apache HTTP Server
- Caddy

### Supervisor
Supervisor is used to manage both Gunicorn and NGINX inside the same container.

Why it is necessary:
- keeps the required processes running together
- gives simple process control in this deployment model

Possible alternatives:
- s6
- runit
- separate containers for each service

### Rahti Container Cloud
Rahti is the cloud platform used for public deployment of the API.

Why it is necessary:
- provides a public route for accessing the API
- suitable for course deployment tasks
- supports container-based applications

Possible alternatives:
- local Docker deployment only
- virtual machine deployment
- another Kubernetes/OpenShift environment

### TLS / Certificates
For the current Rahti deployment, TLS termination is handled by the platform route. Because of that, certificate management is not implemented manually in the repository.

Possible alternatives:
- self-managed certificates with NGINX
- Let’s Encrypt with a separately managed reverse proxy

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

The deployment-related files are included in the repository:
- `Dockerfile`
- `docker-compose.yml`
- `deploy/nginx.conf`
- `deploy/supervisord.conf`

The README contains:
- dependency installation
- local setup instructions
- database initialization instructions
- local run commands
- Docker and Docker Compose usage
- quick deployment guidance for Rahti
- test execution commands

Current deployment approach:
- local deployment through Docker Compose
- public deployment through Rahti using the repository Dockerfile
- public API access through the generated Rahti route
- live documentation available through `/docs` when deployed

Public deployment route:
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi`

Example working public endpoints:
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi/healthz`
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi/docs`
- `https://wordrepo-api-fresh-pwp-2026.2.rahtiapp.fi/openapi.yaml`

The repository does not contain separate certificate-generation scripts because TLS is handled by the Rahti route layer in the current deployment model.

The final deployment also uses:
- a web server: `NGINX`
- an application server: `Gunicorn`
- process supervision: `Supervisor`
- containerization: `Docker`
- public hosting platform: `Rahti`

This satisfies the requirement of deploying the API in a network-accessible environment and making it available for external use.

---

# Use of AI

---

OpenAI tools were used to help:
- review the structure of the Deadline 4 write-up
- improve wording and organization
- cross-check that the documentation text matches the repository files and deployment setup

All final text was manually reviewed and edited before submission.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|OpenAPI documentation writing and cleanup|Sami Häkkilä|3 h|
|Deployment file setup and Docker configuration|Syed Mahim|3 h|
|Architecture diagram and tools description|Sami Häkkilä and Syed Mahim|2 h|
|README review and final wiki editing|Sami Häkkilä and Syed Mahim|2 h|
```