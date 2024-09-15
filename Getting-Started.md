To get started, initialize a project by running:

```bash
# npm
$ npm init
# yarn
$ yarn init
# pnpm
$ pnpm init
```

Then install Pathless:

```bash
# npm
$ npm i pathless
# yarn
$ yarn add pathless
# pnpm
$ pnpm add pathless # or `pnpm i pathless`
```

Then create a hello world app:

```js
const { createApp } = require("pathless");
// ESM
import { createApp } from "pathless";

const app = createApp();

app.get("/", (req, res) => {
  res.text("Hello from Pathless");
});

app.listen(3002, () => {
  console.log("Application is running on port 3002");
});
```