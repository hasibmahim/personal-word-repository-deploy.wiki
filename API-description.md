Paste this:

```md
# RESTful API description

## Overview

The project implements the **Personal Word Repository API**, a RESTful web API for storing, organizing, and translating personal vocabulary. The main purpose of the API is to let language learners maintain their own word collection in a structured way instead of keeping words in scattered notes or isolated files.

The API exposes the core functionality needed for vocabulary management. It allows users to create and manage words, classify them with parts of speech, group them into categories, and attach translations to them. The API focuses on being a reusable backend service rather than a full end-user application. It is responsible for storing and exposing structured vocabulary data, while user interfaces and learning-oriented processing can be handled by other components.

In a larger architecture, this API would act as one service inside a language-learning ecosystem. A separate client application could provide the user interface for browsing and editing vocabulary, while another service could consume the API to generate study packs or other derived learning views. In this architecture, the Personal Word Repository API is the central vocabulary data service.

This makes the API a component of a larger system rather than a complete standalone product. Its responsibility is clear: store and expose vocabulary data in a structured, reusable way.

---

## Main concepts and relations

The main concepts of the API are **User**, **Word**, **Translation**, **Category**, and **Part of Speech**.

A **User** represents a person who owns a personal vocabulary collection. Each user can store many words and create many categories.

A **Word** is a vocabulary item stored by a user. A word contains the written form, its language, and grammatical information through a part of speech. A word can also belong to one or more categories.

A **Translation** represents one translated meaning attached to a word. A word can have zero or more translations.

A **Category** represents a grouping selected by a user, such as “travel”, “food”, or “verbs”. Categories help organize words into meaningful collections. A category can contain many words, and a word can belong to many categories.

A **Part of Speech** represents the grammatical class of a word, such as noun, verb, adjective, or adverb. Each word has one part of speech, while many words may share the same part of speech.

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
```

---

## API uses

One use of the API is a **client application for language learners**. The client allows users to create accounts, add words, organize them into categories, add translations, and browse their personal vocabulary collection. The client uses the API through normal HTTP requests and treats the API as the main storage backend.

Another use of the API is a **machine-to-machine auxiliary service**. This service can fetch words, translations, and categories from the API and produce derived responses such as random study packs, lists of words missing translations, or category-based study material. This is useful because the main API can remain focused on CRUD-style vocabulary management while the extra processing logic is separated into another component.

These uses show that the API is suitable both for:
- direct use through a human-facing client
- indirect use by another service in the same ecosystem

---

## Related work

One related API is the **Oxford Dictionaries API**:  
https://developer.oxforddictionaries.com/documentation

The Oxford Dictionaries API provides language-related data such as definitions, pronunciations, lexical categories, example sentences, and translations. It is designed as a backend for dictionary and language-learning applications.

This API resembles our project because both deal with words, language data, and translation-related information. However, the role is different. The Oxford Dictionaries API is mainly a reference data service that provides lexical information from a large dictionary database. In contrast, the Personal Word Repository API is a personal storage and organization API where users manage their own vocabulary resources.

The Oxford Dictionaries API can be classified as a **resource-oriented web API with REST-like structure**, although it is more query-oriented than a full CRUD REST API. It uses structured URIs and HTTP methods to access language data, but it is not a pure hypermedia-driven REST API because the client must know the endpoint structure in advance.

Our own API is closer to a **CRUD REST API**, because users create, retrieve, update, and delete their own vocabulary resources such as users, words, categories, and translations.

A suitable example client for the Oxford Dictionaries API is a **dictionary or vocabulary learning application**. Such a client sends requests for words and receives structured lexical information, which it then presents to the user. In the same way, our API is intended to serve as a backend for client applications, but with a focus on personal vocabulary storage rather than external dictionary lookup.

---

## Resources allocation

|Task|Student|Estimated time|
|:--|:--|:--|
|Project topic selection and API idea|Sami|2 h|
|Architecture and overview writing|Syed Mahim|3 h|
|Main concepts and relations section|Sami|2 h|
|Related work research and summary|Syed Mahim|2 h|
|Wiki editing and final review|Sami and Syed Mahim|2 h|
```