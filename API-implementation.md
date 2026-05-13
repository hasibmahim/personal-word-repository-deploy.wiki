# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Users collection|`/users`|Create users and list users with authentication|`GET`, `POST`|Yes|
|Single user|`/users/{user_id}`|Retrieve, replace, and delete one user|`GET`, `PUT`, `DELETE`|Yes|
|Words collection|`/words`|Create words and list words, optionally filtered by user or category|`GET`, `POST`|Yes|
|Single word|`/words/{word_id}`|Retrieve, replace, and delete one word|`GET`, `PUT`, `DELETE`|Yes|
|Word translations collection|`/words/{word_id}/translations`|List translations for one word and create a new translation|`GET`, `POST`|Yes|
|Single translation|`/translations/{translation_id}`|Retrieve, replace, and delete one translation|`GET`, `PUT`, `DELETE`|Yes|
|Categories collection|`/categories`|Create categories and list categories, optionally filtered by user|`GET`, `POST`|Yes|
|Single category|`/categories/{category_id}`|Retrieve, replace, and delete one category|`GET`, `PUT`, `DELETE`|Yes|
|Parts of speech collection|`/parts-of-speech`|List parts of speech and create a new part of speech|`GET`, `POST`|Yes|
|Single part of speech|`/parts-of-speech/{pos_id}`|Replace and delete one part of speech|`PUT`, `DELETE`|Yes|
|Health check|`/healthz`|Simple endpoint for checking whether the API is running|`GET`|Yes|
|OpenAPI file|`/openapi.yaml`|Serve the raw OpenAPI specification|`GET`|Yes|
|Swagger UI|`/docs`|Serve interactive API documentation|`GET`|Yes|

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
The implementation is included in the repository. The codebase contains:
- the Flask application and resource routing in `wordrepo/api.py`
- ORM models in `wordrepo/models.py`
- resource implementations in `wordrepo/resources/`
- JSON schema validation in `wordrepo/validation.py`
- database initialization script in `init_db.py`
- automated tests in `tests/`
- setup and running instructions in `README.md`

The API can be started locally with Flask after installing dependencies and initializing the database. The README contains the setup, run, Docker, deployment, and test commands.

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
The project includes a functional testing suite in `tests/test_api.py`. The tests cover:
- successful CRUD operations
- full-representation `PUT` requests
- invalid request bodies
- invalid JSON bodies
- missing resources
- duplicate resource conflicts
- authentication failure cases
- caching behavior for parts of speech
- health check and documentation endpoints

The tests helped identify and fix several important issues during implementation, especially:
- missing validation for malformed request bodies
- incorrect or missing `404` handling when referenced resources did not exist
- duplicate resource creation conflicts that needed proper `409` responses
- category and translation workflow edge cases
- collection filtering behavior for words and categories
- inconsistencies between partial update behavior and strict `PUT` replacement semantics

The tests also confirmed that the API returns the expected status codes in both successful and failing cases.

Verified current result:
- `python -m pytest -q`
- `96 passed`

Coverage was also verified with:
- `python -m pytest --cov=wordrepo --cov-report=term-missing -q`

Verified coverage result:
- `100%` for the `wordrepo` package

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

The API follows the main REST principles in the following ways.

### Addressability

Important concepts are exposed as addressable resources through stable URIs. For example:
- `/users/{user_id}` identifies one user
- `/words/{word_id}` identifies one word
- `/translations/{translation_id}` identifies one translation
- `/categories/{category_id}` identifies one category
- `/words/{word_id}/translations` identifies the translation collection for one word

Collections are also addressable:
- `/users`
- `/words`
- `/categories`
- `/parts-of-speech`

The API also supports filtered collection access such as:
- `/words?user_id={user_id}`
- `/words?category_id={category_id}`
- `/categories?user_id={user_id}`

### Uniform interface

The API uses HTTP methods consistently:
- `GET` retrieves resources or collections
- `POST` creates new resources
- `PUT` replaces an existing resource representation
- `DELETE` removes resources

Examples:
- `POST /users` creates a user
- `GET /words/{word_id}` returns one word
- `PUT /categories/{category_id}` replaces one category representation
- `DELETE /translations/{translation_id}` deletes one translation and returns `204 No Content`

The project intentionally uses strict `PUT` semantics. For example, updating a word requires the client to send the full mutable representation of the resource rather than only a changed field.

### Statelessness

The API is stateless because the server does not store client session state between requests. Each request contains the information needed for processing.

Examples:
- creating a word requires the request body to include `user_id`, `text`, `language`, and `part_of_speech_id`
- replacing a word with `PUT` requires the full word representation in that request
- listing users requires the authorization token to be sent with the request
- updating a resource does not depend on server-side session memory from earlier requests

### Connectedness

The API is connected through URI structure and references between resources.

Examples:
- translations are connected to a word through `/words/{word_id}/translations`
- words are connected to users through `user_id`
- words are connected to parts of speech through `part_of_speech_id`
- words and categories are connected through their many-to-many relationship

The resource hierarchy is consistent and helps the client understand how the concepts relate to each other.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The API uses Flask URL variables for resource identifiers such as:
- `<string:user_id>`
- `<string:word_id>`
- `<string:translation_id>`
- `<string:category_id>`
- `<string:pos_id>`

String-based identifiers are used for users, words, translations, and categories because these resources use UUID-like string IDs. This makes the resource identifiers easy to pass in URLs and avoids exposing database-internal integer sequences.

The part-of-speech resource also uses a path variable, but its identifier maps to the database primary key used for that resource. The trade-off is that string identifiers are flexible and human-safe to expose, while integer IDs are simpler for fixed system-level reference data such as parts of speech.

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

The API uses JSON schema validation for incoming request bodies in `wordrepo/validation.py`.

Validation is used for:
- user creation and update
- word creation and update
- translation creation and update
- category creation and update
- part-of-speech creation and update

The schemas enforce:
- required fields for resource creation
- full mutable representations for `PUT` replacement requests
- correct data types for each property
- rejection of unknown extra fields through `additionalProperties: false`

For example:
- user creation requires an email and password
- user update requires a full mutable user representation with email and password
- word creation requires `text`, `language`, `user_id`, and `part_of_speech_id`
- word update requires `user_id`, `text`, `language`, `part_of_speech_id`, and `category_ids`
- translation update requires `word_id`, `text`, `language`, and `note`

This approach makes validation consistent and helps the API return clear `400 Bad Request` responses when the client sends invalid or incomplete input.

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

Caching is implemented for `GET /parts-of-speech`.

This endpoint returns data that changes very rarely compared to user vocabulary data, so it is a good candidate for caching. The API includes:
- an `ETag` header
- `Cache-Control: public, max-age=300`
- support for conditional requests with `If-None-Match`
- `304 Not Modified` when the client already has the latest version

The other GET endpoints are not cached because they return user-managed content that may change frequently:
- `/users`
- `/users/{user_id}`
- `/words`
- `/words/{word_id}`
- `/words/{word_id}/translations`
- `/translations/{translation_id}`
- `/categories`
- `/categories/{category_id}`

These resources are more dynamic, and stale cached results would be more problematic for normal use.

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

The API implements a simple bearer-token authentication mechanism for `GET /users`.

The client must send:
- `Authorization: Bearer API_KEY_12345`

If the token is missing or incorrect, the API returns `401 Unauthorized`.

The reason for protecting this resource is that listing all users is more sensitive than most of the individual user-owned CRUD operations demonstrated in the course project. In the current project scope, full authentication has not been applied to every resource, but this endpoint demonstrates how protected access can be implemented.

Authentication requirements by resource:
- `/users` with `GET`: authentication required
- `/users` with `POST`: no authentication required
- other resources: no authentication required in the current project scope

For API key distribution, a realistic next step would be to assign each client or developer an API key through an account management or configuration system. In the current course implementation, a static demonstration key is used to show the mechanism clearly.

---

# Use of AI

---

OpenAI tools were used to help:
- review the structure of the code
- improve wording and clarity of report text
- check that the documentation matches the implemented API features and tests

All final text was manually reviewed and adjusted before submission.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementing core REST resources|Sami Häkkilä and Syed Mahim|4 h|
|Testing resource behavior and error cases|Syed Mahim|3 h|
|REST conformance and extras write-up|Sami Häkkilä|3 h|
|Documentation review and final wiki editing|Sami Häkkilä and Syed Mahim|2 h|
```