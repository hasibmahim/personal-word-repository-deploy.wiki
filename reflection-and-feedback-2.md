# Analysis and reflection

## Student name
---

Sami Häkkilä

---

## Future Work

I would definitely improve the API’s security next. Even though the data is not absolutely security-critical, user accounts should still be handled properly. At the very least, I would make sure that passwords are securely salted and hashed before they are stored in the database.

Secondly, I would add rate limiting to the API. This would restrict how many requests a single client can make within a certain amount of time. Rate limiting would help protect the API from accidental overload and simple abuse.

Input validation would also be important to improve further, especially because of possible XSS risks. Since users may be able to view vocabulary data created by other users, the API and client should make sure that user-provided content is validated and displayed safely.

Additionally, the API currently uses a simple hardcoded API key that is validated in a Python script. With this key, it is possible, for example, to fetch all users from the API. In the future, this should be replaced with proper authentication, such as JWT. I would also add proper authorization, where different roles have different permissions inside the API.

For the client application, I would make it more interactive, game-like, and visually appealing. The current client shows the main functionality, but the learning experience could be improved with better visual feedback, more interactive study modes, and a more polished user interface.

---

## Lessons learnt

Perhaps the biggest learning outcome for me was working with SQLAlchemy and understanding that APIs like this should be built using a solid framework. A good framework speeds up development and can also improve security and structure when it is used correctly.

Another important lesson was the importance of API documentation. OpenAPI documentation in particular is very useful because it is visually clear, readable, and easy to test through tools such as Swagger UI. It makes the API easier to understand both for developers and for people reviewing the project.

I also learned how to structure projects in a more professional way. Many of the basics of Flask, tools, web development, and concepts like return codes, `POST`, and `GET` were already familiar to me, but this project served as a good refresher. It also improved my ability to manage the bigger picture of a web API project.

The project showed me that the API is not only about writing endpoints. The database design, documentation, client, testing, deployment, and team workflow all affect whether the final system works properly.

---

## Comments about the project

One challenge our team faced was definitely using Git. We could have worked much more efficiently with it and made better use of its features. For some reason, we were unable to get write access working properly, which may have been due to repository policies inherited during forking. We did not fully resolve this issue and eventually ended up cloning the repository when we transferred development responsibility.

Designing the database was both interesting and educational. It was challenging for a while, especially because `WordCategory` included a many-to-many relationship between words and categories. We managed to solve this by using a lookup table / association table between words and categories. This helped make the database structure more correct and flexible.

In practice, the easiest parts of the project were the documentation and the initial planning phase. These parts were easier to approach because they were more about organizing and explaining ideas. The more difficult parts came later, when the API, database, client, tests, and deployment all had to work together.

Overall, the project was useful because it connected many different parts of web development into one system. It was not only about implementing one feature, but about making a complete API-based project that could be documented, tested, deployed, and used by a client.

---

## Comments about the course

The course is quite extensive, but very educational in many ways. It covers many important parts of web API development, including REST principles, Flask, databases, documentation, clients, testing, and deployment.

If there is something I would have liked more of, it would be guidance on how to use Git effectively together with group members. Since Git is such an important part of software development, more practical examples of team-based Git workflows would have been useful.

Test automation could also have been covered in more depth. Testing is very important in API development, and it would be useful to spend more time on how to design good automated tests, how to interpret coverage, and how to use tests during development.

Perhaps the course could offer an option to focus more deeply on either test automation or cloud deployment. Both are important topics, but they are also large areas by themselves. A deeper optional path could help students learn one of them more thoroughly.

Overall, the course was demanding but useful. It gave a good practical view of how real web API projects are built and how different parts of a system need to work together.

---

# Use of AI

**AI is forbidden in this section**