```md
# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://www.dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

The project uses a relational database for storing users and their personal vocabulary collections. The database is designed to support the main concepts introduced in Deadline 1: users, words, translations, categories, and parts of speech.

The database is implemented using **SQLAlchemy ORM** and uses **SQLite** as the default database backend. The design focuses on keeping the model small, consistent, and easy to extend later in the project.

### User

The `User` model represents a person who owns a personal word repository.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String(36)|Must be a valid UUID-like string|Primary identifier of the user|Primary key, default value generated|Referenced by `Word.user_id`, `Category.user_id`|
|email|String(120)|Must contain a valid email format|User email address|Unique, not null|Used to identify a user logically|
|password_hash|String(128)|Non-empty string|Hashed user password|Not null|No direct foreign key relation|
|created_at|DateTime|Valid datetime|Time when the user was created|Default value set automatically|No foreign key relation|

### Word

The `Word` model represents a vocabulary item stored by a user.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String(36)|Must be a valid UUID-like string|Primary identifier of the word|Primary key, default value generated|Referenced by `Translation.word_id`, `WordCategory.word_id`|
|user_id|String(36)|Must match an existing user id|Owner of the word|Not null|Foreign key to `User.id`|
|text|String(100)|Non-empty string|The stored vocabulary item|Not null|No direct foreign key relation|
|language|String(10)|Short language code|Language of the stored word|Not null|No direct foreign key relation|
|part_of_speech_id|Integer|Must match an existing part of speech id|Grammatical class of the word|Not null|Foreign key to `PartOfSpeech.id`|
|created_at|DateTime|Valid datetime|Time when the word was created|Default value set automatically|No direct foreign key relation|

### Translation

The `Translation` model represents a translated meaning attached to a word.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String(36)|Must be a valid UUID-like string|Primary identifier of the translation|Primary key, default value generated|No incoming foreign keys in current design|
|word_id|String(36)|Must match an existing word id|The word that this translation belongs to|Not null|Foreign key to `Word.id`|
|text|String(100)|Non-empty string|Translated word or meaning|Not null|No direct foreign key relation|
|language|String(5)|Short language code|Language of the translation|Not null|No direct foreign key relation|
|note|String(200)|Optional text|Extra information about the translation|Nullable|No direct foreign key relation|

### Category

The `Category` model represents a user-defined grouping for words.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String(36)|Must be a valid UUID-like string|Primary identifier of the category|Primary key, default value generated|Referenced by `WordCategory.category_id`|
|name|String(50)|Non-empty string|Name of the category|Not null|Part of unique constraint with `user_id`|
|user_id|String(36)|Must match an existing user id|Owner of the category|Not null|Foreign key to `User.id`|

Additional key:
- unique constraint on `(user_id, name)` so one user cannot create two categories with the same name

### PartOfSpeech

The `PartOfSpeech` model represents the grammatical class of a word.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Positive integer|Primary identifier of the part of speech|Primary key|Referenced by `Word.part_of_speech_id`|
|code|String(20)|Short unique code|Short machine-friendly code such as noun or verb|Unique, not null|No direct foreign key relation|
|name|String(50)|Non-empty string|Human-readable grammatical class name|Unique, not null|No direct foreign key relation|
|description|String(200)|Optional text|Optional explanation of the class|Nullable|No direct foreign key relation|

### WordCategory

The `WordCategory` model is a join table that implements the many-to-many relationship between words and categories.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|word_id|String(36)|Must match an existing word id|Linked word|Primary key component|Foreign key to `Word.id`|
|category_id|String(36)|Must match an existing category id|Linked category|Primary key component|Foreign key to `Category.id`|

### Relations summary

- one `User` can own many `Word` records
- one `User` can own many `Category` records
- one `Word` belongs to one `User`
- one `Word` has one `PartOfSpeech`
- one `Word` can have many `Translation` records
- one `Word` can belong to many `Category` records
- one `Category` can contain many `Word` records

### Database diagram

```mermaid
erDiagram
    USER ||--o{ WORD : owns
    USER ||--o{ CATEGORY : owns
    PART_OF_SPEECH ||--o{ WORD : classifies
    WORD ||--o{ TRANSLATION : has
    WORD }o--o{ CATEGORY : grouped_in

    USER {
        string id
        string email
        string password_hash
        datetime created_at
    }

    WORD {
        string id
        string user_id
        string text
        string language
        int part_of_speech_id
        datetime created_at
    }

    TRANSLATION {
        string id
        string word_id
        string text
        string language
        string note
    }

    CATEGORY {
        string id
        string user_id
        string name
    }

    PART_OF_SPEECH {
        int id
        string code
        string name
        string description
    }

    WORD_CATEGORY {
        string word_id
        string category_id
    }
```

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

The database implementation is included in the repository.

The repository contains:
- SQLAlchemy ORM models in `wordrepo/models.py`
- database initialization and population script in `init_db.py`
- the SQLite database setup used by the project
- dependency files `requirements.txt` and `requirements-dev.txt`
- setup and running instructions in `README.md`

The database is populated through the initialization script, which creates the schema and inserts default parts of speech and example data needed for testing and development.

---

# Use of AI

---

AI tools were used to help:
- review the structure of the database documentation
- improve the wording of the model descriptions
- check that the write-up matches the implemented models clearly

All final content was manually reviewed and adjusted before submission.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database model planning|Sami|2 h|
|ORM model implementation|Syed Mahim|3 h|
|Relationships and constraints review|Sami|2 h|
|Database initialization and population script|Syed Mahim|2 h|
|Wiki write-up and final review|Sami and Syed Mahim|2 h|
```