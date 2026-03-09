# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:  
Express wraps `node:http` which means it is built on top of it and makes working with servers easier. With `node:http`, you have to manually create the server, check the request method, check the URL, and send the response yourself. For example you would have to write logic like checking if `req.method === "GET"` and if the URL equals `/api/users`. In Express you can just write `app.get('/api/users', ...)` and Express handles the routing and request parsing automatically. Express basically removes a lot of the manual work and makes the code cleaner and easier to manage.

---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:  
Controllers are functions that handle the main logic for an endpoint and send the response back to the client. They usually process the request, get data, and return something like JSON. Middleware are functions that run before the controller and can modify the request or response. Middleware can do things like logging, authentication, or parsing JSON data. The request first passes through middleware and then goes to the controller which finishes handling the request.

---

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:  
Query strings and route parameters are both used to send information in a URL to the server. They are similar because both help the server know what data the client is requesting. The difference is that route parameters are part of the path like `/users/:id` while query strings come after a `?` like `/users?age=20`. Route parameters are usually used to identify a specific resource such as a user id. Query strings are usually used for filtering, sorting, or searching data.

---

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:  
A relative path like `/api/quotes` means the request is sent to the same server and origin that the application is running on. A full URL like `https://dog.ceo/api/breeds/image/random` is used when you are calling an external API from a different server. When the request is on the same origin, the browser already knows the protocol, host, and port so you only need the path. That is why we usually do not write `http://localhost:8080/api/quotes` because the browser already knows the base URL. Using a relative path keeps the code cleaner and avoids hardcoding the server address.