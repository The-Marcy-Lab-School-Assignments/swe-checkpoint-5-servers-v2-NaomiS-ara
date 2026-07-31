# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 3 points for each response's technical content and up to 3 points for writing quality. This assignment has 5 questions and is worth 18 points.

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: REST API Design

One of these endpoints follows the REST conventions while the other does not. First, identify them correctly. Then explain what REST stands for and provide at least 3 qualities that make an endpoint "RESTful".

1. `GET /api/movies/:id/reviews`
2. `GET /movies/writeReview`

**Your Answer:**
`GET /api/movies/:id/reviews` is the RESTful one. `GET /movies/writeReview` isnt, its using a verb (writtenReview) in the URL instead of a resource/noun, which breaks REST conventions.
REST stands for Representational State Transfer, basically a set of conventions for structuring APIs around resources instead of actions.
Qualities that make an endpoint RESTful:
Resource-based URLs, endpoints are named after nouns (resources), not actions/verbs. /reviews not /writeReview.
HTTP methods carry the action, GET/POST/PUT/PATCH/DELETE tell you what's happening, so the URL doesn't have to.
Statelessness, each request has all the info the server needs (auth, params, etc.), server doesn't hang onto client state between requests.
(plus: predictable, hierarchical structure, nesting like /movies/:id/reviews shows the relationship between resources.)

## Question 2: REST API Design

Complete the API contract below for a **Movie Review** app that lets users create, read, update, and delete reviews. We've provided the `GET /api/movies/:id/reviews` endpoint for you as an example:

- Method: `GET`
- Endpoint:
- Request Body: None
- Description: Returns all reviews for the given movie

Your API contract must include:

- Get a single review for a particular movie by the review's id
- Post a review for a particular movie
- Update a review for a particular movie
- Delete a single review by the review's id

**Your Answer:**
API Contract
Method: GET
Endpoint: /api/movies/:id/reviews/:reviewId
Request Body: None
Description: Returns a single review by its id for the given movie
Method: POST
Endpoint: /api/movies/:id/reviews
Request Body: { rating, content, author } (or whatever fields your review needs)
Description: Creates a new review for the given movie
Method: PUT (or PATCH if partial updates)
Endpoint: /api/movies/:id/reviews/:reviewId
Request Body: { rating, content }
Description: Updates an existing review for the given movie
Method: DELETE
Endpoint: /api/movies/:id/reviews/:reviewId
Request Body: None
Description: Deletes a sin

## Question 3: MVC Architecture

What is the Model-View-Controller (MVC) architecture? Describe the responsibility of each layer. In an Express server, give a concrete example of logic that belongs in the **Model** and logic that belongs in the **Controller**, and explain why we separate them.

**Your Answer:**
MVC splits an app into three layers so each one only has one job:
Model, owns the data and business logic. Talks to the database, runs queries, enforces validation/data rules.
View, what gets shown/sent back to the user (for an Express API this is basically just the JSON response).
Controller, the middleman. Grabs stuff off the request, calls the right Model function(s), sends the response.
Model example: Task.update(id, { completed: true }) the function that actually builds and runs the SQL UPDATE query.
Controller example: the route handler, pulls req.params.id and req.body, calls Task.update(...), wraps it in a try/catch, sends back res.status(200).json(updatedTask).
Why we separate them: keeps each layer swappable and testable on its own, you could swap out the database or change the response format without touching the other layers. It also stops route handlers from turning into a giant tangle of SQL + response logic all mixed together.

## Question 4: In-Memory Data Stores

In simple applications, data is stored in a JavaScript array. What is the significant limitation of this approach compared to a real database?

**Your Answer:**
The big limitation: no persistence. Data living in a JS array only exists in RAM, so the second the server restarts, crashes, or redeploys, everything's gone, a real database writes to disk so data survives.
It also doesn't scale, if you spin up multiple instances of your server, each one has its own separate array in memory, so they're not seeing the same data. On top of that you lose things a real DB gives you for free: concurrency handling (no race conditions on simultaneous writes), indexing/query efficiency, and data integrity constraints (foreign keys, unique constraints, etc.).

## Question 5: Tracing a Request

A user visits a Task Manager app and clicks a button that sends a `PATCH /api/tasks/3` request with the body `{ "completed": true }`. The server prints a log capturing the request that includes the method, URL, request body, and date and time of the request. The database is updated and then the updated task is returned to the client `{ "id": 3, "title": "wash the car", "completed": true }`.

Trace the full path this request takes through the server. In order, describe each component of the server application involved to make the above scenario happen. Use proper technical terminology to describe each component and highlight any important data or messaging that travels between the components.

**Your Answer:**
Client sends PATCH /api/tasks/3 with body { "completed": true }.
Request hits the Express server and goes through the middleware stack first, express.json() middleware parses the raw body into req.body.
A logging middleware runs next, capturing the method (PATCH), URL (/api/tasks/3), req.body, and a timestamp (new Date()), then prints it to the console.
The Express router matches the route pattern PATCH /api/tasks/:id, pulling id = "3" into req.params.
The Controller function for that route runs, reads id from req.params and completed from req.body.
Controller calls the Model (Task.update(id, { completed })), which builds and executes the SQL UPDATE query against the database.
The database updates the row and returns the updated record back up to the Model.
Model hands that updated task object back to the Controller.
Controller sends the response: res.status(200).json({ id: 3, title: "wash the car", completed: true }) that JSON travels back to the client.
Key data traveling between components: the id param + request body going in to the Model, and the updated task object going back out through the Controller to the client.
