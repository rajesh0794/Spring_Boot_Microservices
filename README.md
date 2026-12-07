SPRING BOOT BACKEND DEVELOPMENT ROADMAP
December 2026 Edition | 35 Weeks | Beginner to Advanced

Original roadmap by Mohamed Zkrallah
https://github.com/muhammadzkralla

HOW TO USE THIS ROADMAP

Each week has a learning goal and a practical checkpoint. Build on the same project across several weeks so you can see how each new skill improves a working application.

Recommended setup: Java 21 or later, a stable Spring Boot release compatible with your JDK, Maven Wrapper, Git, PostgreSQL and an IDE of your choice.

WEEKS 1–10 | BEGINNER
Milestone: Build a Student and Course Management REST API.

WEEK 1 — GIT AND GITHUB
Learn: Repositories, commits, branches, pull requests and GitHub Actions.
Build: Create a project repository. Add a README on a feature branch and open a pull request. Configure a Markdown check and show that it catches an error before you merge.

WEEK 2 — HTML, CSS AND JAVASCRIPT
Learn: Semantic HTML, responsive forms, keyboard accessibility and the Fetch API.
Build: Create a book-search page using sample JSON. Show a loading message, an empty result and a helpful error when the request fails.

WEEK 3 — HTTP AND REST APIs
Learn: Requests, responses, headers, status codes, JSON and HTTP caching.
Build: Send GET and POST requests to a sample API. Inspect an ETag header, repeat the GET with If-None-Match and explain why the server can return 304.

WEEK 4 — JAVA PROGRAMMING
Learn: Variables, conditions, loops, methods, arrays and switch expressions.
Build: Write a grade calculator. Test a normal mark, an exact grade boundary and an invalid mark such as 105.

WEEK 5 — OBJECT-ORIENTED PROGRAMMING
Learn: Classes, interfaces, encapsulation, composition and Java records.
Build: Model Student and Course. Use a record for a read-only course summary. Give the enrollment class responsibility for preventing duplicate registrations.

WEEK 6 — JAVA ESSENTIALS AND MAVEN
Learn: Collections, generics, exceptions, file handling and dependency management.
Build: Create a command-line library app that saves and loads books. Commit the Maven Wrapper and verify that a fresh checkout builds with mvnw.cmd test on Windows.

WEEK 7 — GETTING STARTED WITH SPRING BOOT
Learn: Spring Initializr, starters, application configuration, Spring MVC and REST controllers.
Build: Generate a Spring Boot project and create GET /books and POST /books. Verify that a newly created book appears in the list.

WEEK 8 — SQL AND POSTGRESQL
Learn: Tables, primary keys, foreign keys, joins and database constraints.
Build: Create student, book and course tables. Give each book a unique ISBN. Demonstrate that PostgreSQL rejects a duplicate ISBN and an invalid student reference.

WEEK 9 — SPRING DATA JPA
Learn: Entities, repositories, relationships, transactions and DTO projections.
Build: Connect the book API to PostgreSQL. List books with their owners, inspect the SQL logs and count how many queries one page requires. Try a projection and compare.

WEEK 10 — PROJECT 1: STUDENT MANAGEMENT API
Build: Create endpoints to register students, manage courses, enroll students and assign books.
Checkpoint: Supply sample data and a request file that demonstrates enrollment, book assignment, duplicate enrollment handling and a 404 response for a missing student.


WEEKS 11–25 | INTERMEDIATE
Milestones: Build an e-commerce backend and a real-time chat application.

WEEK 11 — SPRING CORE AND CONFIGURATION
Learn: Beans, constructor injection, profiles, typed configuration and the purpose of AOP.
Build: Make the maximum number of books a student can borrow configurable. Change the limit in a test profile and verify that the service enforces it.

WEEK 12 — VALIDATION AND ERROR HANDLING
Learn: Jakarta Bean Validation, @Valid, @RestControllerAdvice and ProblemDetail.
Build: Submit an invalid enrollment request. Return a consistent error response with the HTTP status and the field the client needs to correct.

WEEK 13 — UNIT AND INTEGRATION TESTING
Learn: JUnit, Mockito, Spring MVC tests, Testcontainers and OpenAPI documentation.
Build: Unit-test an enrollment rule. Then run a repository integration test against PostgreSQL with Testcontainers and verify that the database enforces unique ISBNs.

WEEK 14 — PAGINATION, FILTERING AND FILE UPLOADS
Learn: Pageable, sorting, multipart requests, filters and interceptors.
Build: Add a paginated book search and a cover-image upload. Use the book ID as a sorting tie-breaker. Verify that two books with the same title appear once each across pages.

WEEK 15 — SPRING SECURITY
Learn: SecurityFilterChain, password encoding, authentication and role-based authorization.
Build: Allow students to view courses and admins to create them. Test the same protected endpoint as an anonymous user, a student and an admin.

WEEK 16 — OAUTH 2.0 AND JWT
Learn: OAuth 2.0, OpenID Connect, access tokens and resource servers.
Build: Connect your API to a development identity provider. Accept a valid access token and verify that the API rejects expired tokens and tokens intended for a different API.

WEEK 17 — EMAIL AND SMS NOTIFICATIONS
Learn: Message templates, provider sandboxes, delivery status and retries.
Build: Send a test enrollment confirmation through a sandbox transport. Simulate a temporary failure and check what happens when the application retries.

WEEK 18 — HIBERNATE AND SQL PERFORMANCE
Learn: Fetch strategies, the N+1 query problem, indexes and PostgreSQL query plans.
Build: Load representative order data and measure a customer-order lookup with EXPLAIN ANALYZE. Add an index and compare the plan, rows examined and execution time.

WEEK 19 — PROJECT 2: E-COMMERCE BACKEND
Build: Create products, categories, carts, orders and customer accounts. Protect admin operations and validate checkout requests.
Checkpoint: Submit two concurrent checkouts with the same idempotency key. Verify that only one order is stored and both requests identify the same order.

WEEK 20 — MONGODB AND DOCUMENT MODELING
Learn: Collections, embedded documents, references and access patterns.
Build: Store an order with its line items and purchase-time prices. Change the catalog price and verify that the historical order total stays correct.

WEEK 21 — ASYNCHRONOUS JAVA AND VIRTUAL THREADS
Learn: Executors, CompletableFuture, blocking I/O and Java virtual threads.
Build: Run the same simulated slow I/O workload with a conventional executor and with virtual threads. Compare latency and concurrency. Record any connection-pool limit that affects the result.

WEEK 22 — SPRING WEBFLUX AND R2DBC
Learn: Mono, Flux, reactive database access, backpressure and cancellation.
Build: Stream a sequence of order updates. Use StepVerifier to request a few items and then cancel. Verify that the publisher respects demand.

WEEK 23 — REDIS AND CACHING
Learn: Cache-aside reads, expiry and invalidation after writes.
Build: Cache a product lookup in Redis. Update the price and confirm that the next read returns the updated value. Test the same lookup after the entry expires.

WEEK 24 — REAL-TIME COMMUNICATION
Learn: Server-sent events, WebSocket and the role of WebRTC in media applications.
Build: Create a one-way order-status feed with server-sent events and a two-way chat with WebSocket. Disconnect each client and observe how it recovers.

WEEK 25 — PROJECT 3: REAL-TIME CHAT
Build: Implement authenticated chat rooms, persistent messages and reconnect support.
Checkpoint: Disconnect a client, send two messages and reconnect using the last received message ID. Verify that both missed messages appear once and in order.


WEEKS 26–35 | ADVANCED
Milestone: Deploy and observe an event-driven e-commerce system.

WEEK 26 — PAYMENT INTEGRATION
Learn: Stripe test mode, payment states, signed webhooks and idempotent processing.
Build: Process a test payment and verify the webhook signature. Deliver the same test event twice and confirm that the application records only one payment transition.

WEEK 27 — GRAPHQL WITH SPRING
Learn: Schemas, queries, mutations, resolvers and batch loading.
Build: Query orders and their products in one request. Count repository calls before and after adding batch loading. Verify that the returned data is identical.

WEEK 28 — FIREBASE SERVICES
Learn: Firebase Authentication, the Local Emulator Suite and Firebase Cloud Messaging.
Build: Test sign-in locally with the Authentication emulator. Call a protected Spring endpoint and verify how the client handles an expired session. As an extension, send an order update to a test device.

WEEK 29 — SCHEDULED JOBS
Learn: @Scheduled, cron expressions and coordination across application instances.
Build: Run two instances of a reminder service against one database. Give each scheduled run a unique job key and verify that one reminder is recorded for each due event.

WEEK 30 — JDBC AND DATABASE MIGRATIONS
Learn: JdbcClient, JdbcTemplate, transactions and Flyway migrations.
Build: Add an order-status column to a populated database. Run the migrations on both an empty database and an older copy. Verify that both reach the expected schema and existing orders remain readable.

WEEK 31 — ADVANCED MONGODB
Learn: Aggregation pipelines, projections, compound indexes and execution statistics.
Build: Produce a daily sales report from sample orders. Compare the number of documents examined before and after indexing the pipeline's first match stage.

WEEK 32 — DOCKER AND DEPLOYMENT
Learn: Container images, Spring Boot buildpacks, Docker Compose and readiness checks.
Build: Package your application as an image and run it alongside PostgreSQL. From a fresh checkout, start both services and verify that the application becomes ready and can query its database.

WEEK 33 — MODULAR MONOLITHS AND MICROSERVICES
Learn: Domain boundaries, Spring Modulith, API gateways, service discovery and configuration.
Build: Separate the product and order modules and verify their boundaries. Extract one service, stop it deliberately and document what the calling application does when it is unavailable.

WEEK 34 — EVENT-DRIVEN SYSTEMS
Learn: Kafka, RabbitMQ, event contracts, the transactional outbox and idempotent consumers.
Build: Save an order and its outbox event in one database transaction. Deliver the event twice and verify that the notification service produces one notification.

WEEK 35 — FINAL PROJECT: DISTRIBUTED E-COMMERCE CHECKOUT
Build: Connect order, payment and notification services through a message broker. Package the services with Docker and trace a checkout using OpenTelemetry.
Checkpoint: Demonstrate one successful checkout and one simulated payment timeout. Use the trace to identify where the delay occurred. Show how the order reaches its final state after a retry.


OPTIONAL SPECIALIZATIONS

1. SPRING AI AND RETRIEVAL-AUGMENTED GENERATION
   Build a college circular search with Spring AI, PostgreSQL and pgvector. Prepare ten questions with known source documents. Measure how often the correct document appears in the top three results, then check the answer citations separately.

2. KOTLIN WITH SPRING BOOT
   Port one Java controller and its request DTO to Kotlin. Run the same API tests before and after the change.

3. gRPC
   Use Spring Boot gRPC support to implement an inventory lookup. Set a client deadline and test a successful response and a timeout.

4. CI/CD WITH GITHUB ACTIONS
   Run integration tests on pull requests. Build a container image after merge and deploy that same image by digest.

5. CLOUD DEPLOYMENT
   Deploy one service to AWS, Azure or Google Cloud. Demonstrate configuration, health checks, logs and rollback to the previous release.

6. SYSTEM DESIGN
   Draw the checkout flow. Mark where duplicate requests, delayed events or unavailable services can affect an order. Link each failure mode to a test.


REFERENCE LINKS

Spring Initializr: https://start.spring.io/
Spring Boot documentation: https://docs.spring.io/spring-boot/
Spring Boot 4.1 release highlights: https://spring.io/blog/2026/06/10/spring-boot-4/
Spring learning guides: https://spring.io/guides
Spring projects: https://spring.io/projects
Spring AI: https://spring.io/projects/spring-ai
PostgreSQL documentation: https://www.postgresql.org/docs/
2026 Developer Survey, databases: https://survey.stackoverflow.co/2026/technology/data/da-database
