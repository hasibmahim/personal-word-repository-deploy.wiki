# Analysis and reflection

## Student name
---

Syed Mahim

---

## Future Work

If I continued this project, the first thing I would improve is authentication and authorization. Right now the project shows that authentication works, but it is still not enough for a real personal word repository. In a real system, users should only be able to see and change their own words, categories, translations, and study data. This would make the API safer and more realistic.

I would also improve the database. SQLite was okay for this course because it is easy to use and simple to run locally. But if this project was deployed properly for real users, I would use PostgreSQL instead. It would be better for cloud deployment, multiple users, and long-term data storage. I would also improve database migrations, because the database structure will probably change when the API grows.

For the REST API, I would make validation and error responses more consistent. Some endpoints already return clear status codes and validation errors, but not everything is fully standardized. I would make one common error format for all endpoints. This would make the client easier to build, because it would not need to handle different error formats in different places.

I would also improve caching. Caching would be useful for GET requests that are repeated often and do not change all the time, for example parts of speech or collection reads. But caching also needs proper invalidation. If a word, category, or translation changes, the cached response should not return old data. So I would add clearer cache rules.

For the client application, I would improve the user experience. The current client and GUI show the main features, but they are still quite basic. I would add better client-side validation, clearer success messages, and better error messages. This would make the app easier to use and would also reduce invalid requests to the API.

For the auxiliary study-pack service, I would add more learning-related features. Good improvements would be spaced repetition, progress history, quiz difficulty levels, and statistics about practiced words. At the moment, the service mostly supports fetching and using study data, but in the future it should help the user actually learn better.

---

## Lessons learnt

If I started this project again, I would plan the whole system earlier. At the beginning, I mostly focused on finishing the current deadline. Later I realized that the API, database, OpenAPI documentation, tests, client, auxiliary service, Docker, and deployment are all connected. A decision in one part can affect many other parts.

I would also define the API contract earlier. Small things like how `PUT` should work, what status codes should be returned, and what the response body should look like became important later. These decisions affected the tests, documentation, client, and auxiliary service. If I had decided them earlier, I would have avoided some fixes near the end.

I also learned more about decoupling during this project. The main API and the auxiliary study-pack service were built as separate services with different responsibilities. This was useful because they could be deployed, updated, restarted, and debugged independently instead of being one tightly connected application. If the auxiliary service crashes, the main API can still continue serving its normal CRUD operations. On the other hand, if the main API crashes, the auxiliary service process may still be running, but it cannot provide meaningful study-pack data because it depends on the main API as its data source. So I learned that decoupling does not always mean that services are completely independent in functionality, but it does improve separation of concerns, maintenance, and fault isolation.

One thing that was suggested for service communication was using `202 Accepted`. This made sense because I deployed the system in three different containers. When services are separated like this, a request can be accepted first, and the actual processing can continue between containers. So `202` is useful when the API accepts the request but the full result is not ready immediately.

I would write tests earlier too. Tests helped me find problems in validation, status codes, and API behavior. But if I had written them from the beginning, they would have guided the implementation better. Instead of fixing many things later, I could have caught problems earlier.

Another thing I would do differently is update documentation continuously. In this project, some documentation had to be corrected after the code changed. In the future, I would try to keep the OpenAPI file, README, wiki, and implementation updated at the same time. Otherwise the documentation can easily become different from the real system.

I would also deploy earlier. Local development and deployment are not the same. Deployment showed problems with environment variables, Docker builds, routes, ports, and service communication. Some problems only appeared after putting the system in Rahti. If I had tested deployment earlier, the final integration would have been less stressful.

Project management was also important because Sami Häkkilä and I had to coordinate our work across the different deadlines, keep the Git repository and wiki aligned, and make sure that changes in the API, client, auxiliary service, and deployment did not conflict with each other.

The main lesson is that a REST API project is not only about writing endpoints. The hard part is keeping the design, implementation, validation, testing, documentation, client, service communication, and deployment consistent.

---

## Comments about the project

The easiest part of the project was understanding the basic CRUD structure after the first exercises. Creating resources, adding database models, and writing GET, POST, PUT, and DELETE methods became easier with practice. The exercises helped because they introduced Flask, SQLAlchemy, routing, validation, and API design step by step.

The hardest part was integration. The API could work locally, but the project became more difficult when the client, auxiliary service, tests, OpenAPI documentation, Docker setup, and deployment all had to work together. A small change in one place could break something else. For example, if I changed a route or response format, I might also need to update the client, auxiliary service, tests, and documentation.

Communication between the services was also something I understood better during the project. Since the API, client, and auxiliary service were deployed in separate containers, they were not just one single application running in one place. This made the communication between them more important, especially when checking URLs, environment variables, and whether each service was using the correct deployed API route.

The separation between the main API and the auxiliary service also made the architecture easier to understand. The main API was responsible for storing and exposing the vocabulary data. The auxiliary service was responsible for using that data to create study packs and quiz-related responses. This made the project cleaner because the main API did not need to contain all the study logic. It also meant that if one service had a problem, the other service was not automatically broken at the process level, even though some features still depended on communication between them.

Deployment was also difficult. Running the app locally is much easier than running it in a cloud environment. I had to deal with Docker, Rahti, public routes, environment variables, ports, and checking whether the deployed version was actually using the latest code. These issues were not always easy to see from the code.

Documentation was also harder than I expected. It is easy to write what the API should do, but harder to keep the documentation correct when the implementation changes. The OpenAPI documentation, README, and wiki needed to match the actual system, not just the plan.

The most useful part of the project was building a full system instead of only a small API. By the end, the project had a REST API, database, tests, API documentation, deployment, client, and auxiliary study-pack service. This made the project feel more real. It also helped me understand how different parts of a web system depend on each other.

---

## Comments about the course

I think the course was useful because the exercises built the needed skills step by step. The early Flask and database exercises made the API project easier to understand. The exercises about REST principles, addressability, connectedness, validation, OpenAPI, hypermedia, clients, and deployment were also useful because they were directly connected to the project.

The project deadlines were helpful because they forced steady progress. The project was not left until the end. It was divided into parts like API planning, database design, implementation, documentation, deployment, client, auxiliary service, and final reflection. This helped make the final system possible to finish.

One thing that should not be changed is the connection between the exercises and the project. The exercises gave examples that could be reused or adapted in the project. This was useful because the project requirements were quite large.

One thing that could be improved is explaining some final project expectations earlier. Some requirements became clearer only after later deadlines. For example, deployment, client integration, auxiliary service behavior, and documentation consistency made more sense only when the whole system was connected. It would help to show more examples of what a complete final project structure can look like.

I also think more troubleshooting examples for deployment would help. Deployment problems are sometimes hard to understand because the issue can be in Docker, Rahti, environment variables, ports, routes, or the application code. A checklist for common deployment problems would be useful.

Overall, the course was demanding but useful. It gave practical experience with real web API development, not only theory. The most valuable part was learning that implementation, testing, documentation, deployment, and clients all depend on API design.

---

# Use of AI

**AI is forbidden in this section**
