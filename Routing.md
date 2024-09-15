**Pathless** provides a flexible, intuitive routing system that makes it easy to define routes, handle HTTP methods, manage middleware, and organize your application into modular routers.

## Getting Started with Routing

### Creating an App

To define routes, you need to create an instance of an app. You can then specify HTTP methods (like `GET`, `POST`, etc.) and assign handler functions for those routes.

### Example: Basic Route

Here's an example that sets up a route to return a "Hello World" message:

```js
import { createApp } from "pathless";

const app = createApp();

// Define a GET route for the root path
app.get("/", (req, res) => {
  res.text("Hello World");
});

// Start listening on port 3000
app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

This route listens for `GET` requests on the root URL `/` and responds with the text "Hello World."

## HTTP Methods

Pathless supports all common HTTP methods like `GET`, `POST`, `PUT`, `DELETE`, and `PATCH`. You can define a route for each method using the corresponding method in the app instance.

### Example: Defining Routes for Different HTTP Methods

```js
app.get("/users", (req, res) => {
  res.json({ message: "List of users" });
});

app.post("/users", (req, res) => {
  res.json({ message: "User created" });
});

app.put("/users/:id", (req, res) => {
  res.json({ message: `User with ID ${req.params.id} updated` });
});

app.delete("/users/:id", (req, res) => {
  res.json({ message: `User with ID ${req.params.id} deleted` });
});
```

In this example:
- **GET `/users`** returns a list of users.
- **POST `/users`** creates a new user.
- **PUT `/users/:id`** updates an existing user.
- **DELETE `/users/:id`** deletes a user by ID.

### Route Parameters

Pathless allows you to define **dynamic route parameters** using the colon `:` notation. These parameters are extracted and available in `req.params`.

### Example: Route with Parameters

```js
app.get("/users/:id", (req, res) => {
  const userId = req.params.id;
  res.json({ message: `User with ID ${userId}` });
});
```

In this case, the `:id` part of the route is dynamic. When a request like `/users/123` is made, `req.params.id` will be `123`.

## Middleware

Pathless supports middleware functions that allow you to execute code before or after route handlers. Middleware is useful for tasks like authentication, logging, or request parsing.

### Global Middleware

You can apply middleware globally to all routes:

```js
app.use((req, res, next) => {
  console.log("Request received:", req.method, req.url);
  next();
});
```

In this example, the middleware logs every request made to the server.

### Route-Specific Middleware

You can also apply middleware to specific routes:

```js
app.use("/admin", (req, res, next) => {
  console.log("Admin route accessed");
  next();
});

app.get("/admin/dashboard", (req, res) => {
  res.text("Admin Dashboard");
});
```

Here, the middleware will only be executed for routes that start with `/admin`.

## Modular Routers

Pathless allows you to break your application into smaller, modular routers. You can define separate routers and mount them to different paths.

### Example: Using a Modular Router

```js
import { createApp, createRouter } from "pathless";

const app = createApp();
const userRouter = createRouter();

// Define routes inside the user router
userRouter.get("/", (req, res) => {
  res.json({ message: "List of users" });
});

userRouter.get("/:id", (req, res) => {
  res.json({ message: `User with ID ${req.params.id}` });
});

// Mount the user router at '/users'
app.use("/users", userRouter);

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

In this example:
- The `/users` router handles routes like `/users` and `/users/:id`.
- You can easily modularize different parts of your application (e.g., users, products) using routers.

## Handling Request Body

Pathless includes body-parsing middleware by default. It supports JSON, URL-encoded, and multipart form data.

### Example: Parsing JSON Body

```js
app.post("/users", (req, res) => {
  const { name, age } = req.body;
  res.json({ message: `User ${name} (${age} years old) created.` });
});
```

In this case, if the client sends a JSON body, it will be automatically parsed and made available on `req.body`.


