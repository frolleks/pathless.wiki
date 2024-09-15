Welcome to **Pathless**—an HTTP router for Node.js. In this guide, you'll learn how to set up your first Pathless application, from project initialization to creating a simple "Hello World" route.

## 1. Initialize Your Project

To get started, create a new project directory and initialize it with your package manager of choice.

### Using npm:
```bash
$ mkdir my-pathless-app && cd my-pathless-app
$ npm init -y
```

### Using Yarn:
```bash
$ mkdir my-pathless-app && cd my-pathless-app
$ yarn init -y
```

### Using pnpm:
```bash
$ mkdir my-pathless-app && cd my-pathless-app
$ pnpm init
```

This will generate a `package.json` file to manage your project dependencies.

## 2. Install Pathless

Now, install Pathless using your preferred package manager:

### Using npm:
```bash
$ npm install pathless
```

### Using Yarn:
```bash
$ yarn add pathless
```

### Using pnpm:
```bash
$ pnpm add pathless
```

This will add **Pathless** to your project’s dependencies.

## 3. Create a "Hello World" App

Once Pathless is installed, let's create a simple "Hello World" application to ensure everything is working. Create a new file, `app.js`, in your project folder.

Here’s the code for your first Pathless application:

### For CommonJS:
```js
// CommonJS
const { createApp } = require("pathless");

const app = createApp();

app.get("/", (req, res) => {
  res.text("Hello from Pathless");
});

app.listen(3000, () => {
  console.log("Server is running on http://localhost:3000");
});
```

### For ES Modules (ESM):
```js
// ES Modules (ESM)
import { createApp } from "pathless";

const app = createApp();

app.get("/", (req, res) => {
  res.text("Hello from Pathless");
});

app.listen(3000, () => {
  console.log("Server is running on http://localhost:3000");
});
```

This code sets up a basic server with a single route (`GET /`) that returns the text "Hello from Pathless" when accessed.

## 4. Running Your Application

Now that you’ve created your app, let’s run it.

```bash
$ node app.js
```

Once the application is running, open your browser and navigate to `http://localhost:3000`. You should see the text **"Hello from Pathless"** displayed in your browser.

## 5. What’s Next?

Now that you've successfully set up your first Pathless app, you're ready to explore more advanced features such as:

- Defining routes for different HTTP methods like `POST`, `PUT`, `DELETE`.
- Handling dynamic routes with parameters.
- Using middleware for logging, authentication, and more.
- Organizing routes using modular routers.

Check out the [Routing Documentation](https://github.com/frolleks/pathless/wiki/Routing) for more details on how to make the most of Pathless.

