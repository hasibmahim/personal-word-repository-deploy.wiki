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
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

This project implements the **Personal Word Repository API**, a RESTful web API for storing, organizing, and translating personal vocabulary. The main purpose of the API is to give language learners a reusable backend where they can manage their own word collection, group words into categories, and attach translations and grammatical information to each word.

The API focuses on core vocabulary data management. It stores users, words, translations, categories, and parts of speech, and provides a structured interface for creating, reading, updating, and deleting that information. The API is not intended to be a full learning platform by itself. Instead, it acts as one reusable backend component that other clients and services can build on top of.

In a larger architecture, this API would be one service inside a language-learning ecosystem. A human user might interact with the data through a client application, while another service could consume the same API to generate study packs, summaries, or practice views. In this architecture, the Personal Word Repository API is responsible only for storing and exposing structured vocabulary data, while other components are responsible for presentation, user interaction, and derived learning functionality.

For example, the larger system could contain:
- a browser or desktop client used by learners
- the Personal Word Repository API as the main vocabulary backend
- a separate auxiliary study service that fetches words and translations from the API and creates study-oriented responses

This separation keeps the API focused and makes it easier to reuse in more than one context.

---

## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The main concepts of the API are **User**, **Word**, **Translation**, **Category**, and **Part of Speech**.

A **User** represents a person who owns a personal vocabulary collection. Each user can store many words and create many categories. The user is the owner of the vocabulary data.

A **Word** is a vocabulary item stored by a user. A word contains the actual text, its language, and grammatical information through a part of speech. A word may also belong to one or more categories.

A **Translation** represents one meaning or translated form attached to a word. A word can have zero or more translations. This allows a user to store multiple translated meanings for the same vocabulary item.

A **Category** represents a grouping chosen by a user, such as “travel”, “food”, or “verbs”. Categories help the user organize words into meaningful collections. A category can contain many words, and a word can belong to many categories.

A **Part of Speech** represents the grammatical class of a word, such as noun, verb, adjective, or adverb. Each word has one part of speech, and many words may share the same part of speech.

The relations among the concepts are:
- one user can own many words
- one user can own many categories
- one word belongs to one user
- one word has one part of speech
- one word can have many translations
- one word can belong to many categories
- one category can contain many words

```mermaid
erDiagram
    USER ||--o{ WORD : owns
    USER ||--o{ CATEGORY : owns
    PART_OF_SPEECH ||--o{ WORD : classifies
    WORD ||--o{ TRANSLATION : has
    WORD }o--o{ CATEGORY : grouped_in

API consumers
<details> <summary> :bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong> </summary> <bloquote> Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. </bloquote> </details>
One consumer of the API is a client application for language learners. Its purpose is to let users create accounts, add words, organize them into categories, add translations, and browse their stored vocabulary. The client uses the API by sending HTTP requests to create and retrieve vocabulary data. It does not store the main word data by itself, but instead uses the API as the system of record.

Another consumer is a separate auxiliary study service. Its purpose is to create learning-oriented views such as random study packs, lists of words missing translations, or category-based study sessions. This service uses the API to fetch words, categories, and translations, then processes that data and returns derived responses to a client. This is useful because such study-oriented logic can be kept separate from the main CRUD responsibilities of the API.

These two consumers illustrate that the API is useful both for:

human-facing applications
machine-to-machine service interaction