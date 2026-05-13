# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description

The **Personal Word Repository API** is a RESTful web API for storing, organizing, and translating personal vocabulary. Its main purpose is to help language learners build their own vocabulary collection in a structured way instead of keeping words in scattered notes or separate files.

The API focuses on vocabulary management. It allows users to store words, classify them with grammatical information, organize them into categories, and attach one or more translations to each word. The API itself is not meant to be a complete learning platform. Instead, it acts as a reusable backend component that stores and exposes language-learning data for other clients and services.

The main functionality provided by the API is:

- **Manage users** – users can be created and stored in the system.
- **Manage vocabulary** – users can add, edit, and delete words in their own collection.
- **Organize words** – words can be linked to categories and grammatical classes.
- **Provide translations** – each word can have one or more translations in another language.
- **Support external learning services** – separate clients and services can reuse the same vocabulary data through the API.

In a larger architecture, the Personal Word Repository API acts as a **central vocabulary backend** inside a language-learning ecosystem. In the current project, this larger ecosystem is already visible through the deployed components:

- a **browser-based GUI client** for human users
- the **main REST API** for storing and retrieving vocabulary data
- a **separate auxiliary study-pack service** for derived learning views such as random packs, missing-translation packs, category packs, and quiz packs

This architecture keeps responsibilities separate. The API is responsible for storing and exposing structured vocabulary data, while user interfaces and derived study logic are handled by other components.

---

## Main concepts and relations

### User
A user represents an individual language learner. Each user owns a personal vocabulary collection. A user can create and manage words and categories.

### Word
A word is the main vocabulary item stored in the system. It represents a word that the learner wants to save in their personal repository.

Each word includes:
- the word text
- the language of the word
- grammatical information through a part of speech
- zero or more category links
- zero or more translations

A word belongs to exactly one user.

### Translation
A translation represents one meaning of a stored word in another language. Each translation belongs to exactly one word.

Each translation includes:
- translated text
- language of the translation
- optional note for context or usage

A word may have many translations.

### Category
A category is a user-defined grouping label for words. Categories help users organize their vocabulary into sets such as “travel”, “food”, or “verbs”.

A category belongs to one user. A category may contain many words, and a word may belong to many categories.

### Part of Speech
A part of speech describes the grammatical class of a word, such as:
- noun
- verb
- adjective
- adverb

Each word has exactly one part of speech, while many words may share the same part of speech.

### Relations summary
- one user can own many words
- one user can own many categories
- one word belongs to one user
- one word can have many translations
- one word has one part of speech
- one word can belong to many categories
- one category can contain many words

### API diagram

```mermaid
erDiagram
    USER ||--o{ WORD : owns
    USER ||--o{ CATEGORY : owns
    PART_OF_SPEECH ||--o{ WORD : classifies
    WORD ||--o{ TRANSLATION : has
    WORD }o--o{ CATEGORY : grouped_in
```

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

A **human-usable client** for this API is the project’s browser-based GUI client. It provides an interface for learners to create a user profile, add words, create categories, attach translations, browse stored vocabulary, and interact with study-pack features. The GUI client uses the API as its main data backend and communicates through normal HTTP requests.

Typical API usage by the GUI client includes:
- `POST /users` to create a user
- `GET /words?user_id=...` to list a user’s words
- `POST /words` to create a new word
- `PUT /words/{id}` to replace an existing word representation
- `DELETE /words/{id}` to remove a word
- `GET /categories?user_id=...` to list categories
- `POST /words/{word_id}/translations` to add translations
- `PUT /translations/{id}` to replace an existing translation representation

A **machine-to-machine auxiliary service** for this API is the project’s separate study-pack service. It does not store the main vocabulary data itself. Instead, it reads words, categories, and translations from the main API and transforms them into derived learning-oriented responses.

Typical API usage by the auxiliary service includes:
- `GET /words?user_id=...` to fetch a user’s vocabulary
- `GET /words?category_id=...` to fetch words from one category
- `GET /categories?user_id=...` to retrieve category data
- `GET /words/{word_id}/translations` to inspect existing translations

This service provides features such as:
- random study packs
- words missing translations
- category-based study sets
- quiz packs with answer options

These two consumers show clearly that the API is useful both for:
- a direct human-facing frontend
- a separate service that performs extra processing on top of the API data

---

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

One related API is the **Oxford Dictionaries API**:  
https://developer.oxforddictionaries.com/documentation

The Oxford Dictionaries API provides language-related data such as definitions, lexical categories, pronunciations, example sentences, and translations. It is designed as a backend for dictionary and language-learning applications that need structured vocabulary and lexical information.

This API resembles our project because both deal with words, grammatical information, and translation-related data. However, the role is different. The Oxford Dictionaries API is mainly a **reference data API** that provides dictionary content from an external lexical database. In contrast, the Personal Word Repository API is a **personal storage and organization API** where users manage their own vocabulary resources.

The Oxford Dictionaries API can be classified as a **resource-oriented web API with REST-like structure**. It uses structured URIs and HTTP methods to retrieve lexical information. However, it is not a pure hypermedia-driven REST API, because the client must know the endpoint structure in advance instead of discovering actions through hypermedia controls.

The Personal Word Repository API is closer to a **CRUD REST API**, because the main actions are create, retrieve, update, and delete operations on resources such as users, words, categories, and translations.

An example client for the Oxford Dictionaries API would be a **dictionary or vocabulary-learning application**. Such a client sends a request for a word and receives structured lexical information, which it then presents to the user. For example, a mobile dictionary app could retrieve the part of speech, pronunciation, and examples for a searched word. In a similar way, our API works as a backend for a learner-facing client, but our API stores user-owned vocabulary instead of only querying a public lexical database.

---

# Use of AI

---

OpenAI tools were used to help refine the wording and structure of the write-up, check consistency with the implemented project, and improve clarity. The final content was manually reviewed and edited before submission.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing RESTful API overview|Sami Häkkilä|2 h|
|Writing main concepts and relations|Sami Häkkilä|2 h|
|Writing API consumers section|Syed Mahim|2 h|
|Writing related work section|Syed Mahim|2 h|
|Final wiki review and editing|Sami Häkkilä and Syed Mahim|2 h|
```