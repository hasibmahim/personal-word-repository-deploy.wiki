# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client application is a **browser-based GUI client** for the Personal Word Repository API. Its purpose is to provide a clear and usable interface for language learners who want to manage their personal vocabulary collection without working directly with raw API requests.

A user would want to use this application because it offers a simple workflow for:
- creating and activating a learner profile
- adding new words
- organizing words into categories
- attaching translations to words
- viewing a dashboard summary of the stored collection
- requesting study-oriented views through the auxiliary service
- taking a quiz generated from stored vocabulary and getting immediate feedback

The GUI is built on top of the same REST API that stores the actual data. The API provides the core functionality used by the client, including:
- user creation and retrieval
- word creation, listing, editing, and deletion
- category creation, listing, editing, and deletion
- translation creation, listing, editing, and deletion
- listing parts of speech
- health checking and API documentation

The client also communicates with the auxiliary service for study-pack functionality. In that way, the client acts as the human-facing part of the larger ecosystem, while the main API remains the central data backend.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

The main use cases of the client are:
- create a user
- activate a saved user
- create a category
- create a word
- update a word
- delete a word
- add a translation
- update a translation
- delete a translation
- browse words and categories
- view dashboard summary
- request study packs
- request quiz packs
- answer quiz questions and view score

API resources used for these use cases:

| Use case | Main API / Service resources |
|:--|:--|
| Create user | `POST /users` |
| Activate saved user | local client state + `GET /users/{user_id}` when needed |
| Create category | `POST /categories` |
| Browse categories | `GET /categories?user_id=...` |
| Update category | `PUT /categories/{category_id}` |
| Delete category | `DELETE /categories/{category_id}` |
| Create word | `POST /words` |
| Browse words | `GET /words?user_id=...` |
| Update word | `PUT /words/{word_id}` |
| Delete word | `DELETE /words/{word_id}` |
| Add translation | `POST /words/{word_id}/translations` |
| Browse translations | `GET /words/{word_id}/translations` |
| Update translation | `PUT /translations/{translation_id}` |
| Delete translation | `DELETE /translations/{translation_id}` |
| List parts of speech | `GET /parts-of-speech` |
| View random study pack | `GET /study-pack/random` |
| View missing-translations pack | `GET /study-pack/missing-translations` |
| View category study pack | `GET /study-pack/by-category` |
| View quiz pack | `GET /study-pack/quiz` |

### Use case diagram

```mermaid
flowchart LR
    Learner((Learner))
    A[Create user]
    B[Activate user]
    C[Manage words]
    D[Manage categories]
    E[Manage translations]
    F[View dashboard]
    G[Open study packs]
    H[Open quiz pack]
    I[Answer quiz and view score]

    Learner --> A
    Learner --> B
    Learner --> C
    Learner --> D
    Learner --> E
    Learner --> F
    Learner --> G
    Learner --> H
    Learner --> I
```

---

## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

The GUI uses a left-side navigation panel and a main content area. The navigation gives access to:
- Dashboard
- Users
- Words
- Categories
- Study Packs

The main content area changes depending on the selected view. It shows:
- current active learner
- data entry forms
- resource lists
- detail editing views
- study-pack results
- quiz-pack questions, answer choices, score summary, and correct/incorrect feedback

### Layout diagram

```mermaid
flowchart TD
    Layout[GUI Layout]
    Layout --> Sidebar[Left sidebar navigation]
    Layout --> Header[Top active learner header]
    Layout --> Content[Main content area]

    Sidebar --> DashboardNav[Dashboard]
    Sidebar --> UsersNav[Users]
    Sidebar --> WordsNav[Words]
    Sidebar --> CategoriesNav[Categories]
    Sidebar --> StudyPacksNav[Study Packs]

    Content --> Forms[Creation and edit forms]
    Content --> Lists[Resource lists]
    Content --> Summary[Dashboard summary cards]
    Content --> StudyResults[Study pack result panels]
    Content --> QuizResults[Quiz questions and score panel]
```

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

The screen workflow is straightforward:
- the user starts on the dashboard
- the user creates or activates a profile
- then creates categories and words
- then opens a word detail page to manage translations
- then returns to the dashboard or opens study packs
- from the study packs page the user can also request a quiz pack and submit answers for scoring

### Screen workflow diagram

```mermaid
flowchart TD
    Start[Dashboard] --> Users[Users page]
    Users --> Dashboard
    Dashboard --> Words[Words page]
    Dashboard --> Categories[Categories page]
    Dashboard --> StudyPacks[Study Packs page]
    Words --> WordDetail[Word detail page]
    WordDetail --> Words
    Categories --> Dashboard
    StudyPacks --> Dashboard
    StudyPacks --> QuizPack[Quiz pack result]
    QuizPack --> ScoreView[Quiz score and feedback]
    ScoreView --> StudyPacks
```

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

The client implementation is included in the repository under `client/`.

Main client files:
- `client/web.py` for the Flask GUI
- `client/templates/` for the HTML templates
- `client/static/app.css` for the GUI styling
- `client/api_client.py` for communication with the main API
- `client/study_pack_client.py` for communication with the auxiliary service
- `client/storage.py` for local client state
- `client/README.md` for setup and running instructions
- `client/Dockerfile` for online deployment

The client is also deployed online as a separate service.

Live client route:
- `https://wordrepo-gui-pwp-2026.2.rahtiapp.fi`

The repository also still contains the original terminal client in:
- `client/main.py`

Client tests are included in:
- `tests/test_client_helpers.py`

The client supports the final project workflow, including:
- CRUD operations through the API
- study-pack browsing through the auxiliary service
- interactive quiz answering with score calculation and visual feedback

Verified test result:
- `python -m pytest -q`
- `96 passed`

---

# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

The auxiliary service is a separate **study-pack service** that consumes the Personal Word Repository API and produces derived learning-oriented responses.

Its purpose is to keep heavier or more specialized processing outside the main CRUD API. Instead of placing study-pack logic in the main API server, the auxiliary service fetches live vocabulary data from the API and transforms it into useful learning views.

The service currently provides:
- random study packs
- a list of words missing translations
- study packs based on a selected category
- quiz packs built from words that already have translations

This service interacts with the ecosystem in the following way:
- it reads words, categories, and translations from the main API
- it returns processed results through its own endpoints
- the GUI client calls the auxiliary service when the user opens the Study Packs page

This separation keeps the architecture cleaner:
- the main API remains responsible for persistent vocabulary data
- the auxiliary service is responsible for derived study-oriented responses
- the client can use both services together

The quiz functionality is a good example of this separation. The auxiliary service generates the quiz structure and answer options from the stored vocabulary data, while the GUI presents the questions, accepts the user’s choices, and calculates the final score view.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

### Communication diagram

```mermaid
flowchart LR
    User((User))
    GUI[GUI Client]
    Aux[Auxiliary Study Pack Service]
    API[Personal Word Repository API]

    User --> GUI
    GUI --> API
    GUI --> Aux
    Aux --> API
```

The main communication paths are:
- the user interacts with the GUI client
- the GUI uses the main API for CRUD operations
- the GUI uses the auxiliary service for study packs and quiz packs
- the auxiliary service retrieves source data from the main API

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

The auxiliary service implementation is included in the repository under `auxiliary_service/`.

Main service files:
- `auxiliary_service/app.py` for the Flask service and endpoints
- `auxiliary_service/wsgi.py` for WSGI deployment
- `auxiliary_service/Dockerfile` for container deployment
- `auxiliary_service/README.md` for setup and running instructions

The service provides:
- `GET /healthz`
- `GET /study-pack/random`
- `GET /study-pack/missing-translations`
- `GET /study-pack/by-category`
- `GET /study-pack/quiz`

The `quiz` endpoint returns generated multiple-choice quiz questions based on stored vocabulary and available translations.

The service is also deployed online as a separate service.

Live auxiliary service route:
- `https://wordrepo-aux-pwp-2026.2.rahtiapp.fi`

Service tests are included in:
- `tests/test_auxiliary_service.py`

The whole project test suite currently passes successfully.

Verified test result:
- `python -m pytest -q`
- `96 passed`

---

# Use of AI

---

OpenAI tools were used to help:
- review and improve the structure of the Deadline 5 documentation
- assist in implementing and refining the GUI client
- assist in implementing and refining the auxiliary service deployment setup
- assist in implementing and refining the quiz-pack feature and interactive scoring flow
- improve wording and consistency of the wiki write-up

All final code and documentation were manually reviewed, tested, and adjusted before submission.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client design and GUI implementation|Sami Häkkilä and Syed Mahim|5 h|
|Client testing and deployment|Sami Häkkilä and Syed Mahim|3 h|
|Auxiliary service design and implementation|Sami Häkkilä and Syed Mahim|4 h|
|Quiz pack design and integration|Sami Häkkilä and Syed Mahim|2 h|
|Wiki writing, diagrams, and final review|Sami Häkkilä and Syed Mahim|3 h|
```