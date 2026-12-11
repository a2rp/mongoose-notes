# Chapter 002: Installation and Project Setup

## Learning goals

Install Mongoose, organize a small Node.js project, and run a database-backed script without putting credentials in source control.

## 1. Check Node.js and npm

Mongoose runs in Node.js. Check that both tools are available:

```bash
node --version
npm --version
```

If either command is missing, install a supported Node.js release from the official Node.js site, then open a new terminal. Your project should use a Node.js version supported by the Mongoose release you install.

## 2. Create a project

```bash
mkdir reading-list
cd reading-list
npm init -y
npm install mongoose
```

`npm init -y` creates `package.json`, which records project metadata and dependencies. `npm install mongoose` installs Mongoose into this project and records it as a dependency. Do not install it globally: each application should declare the version it uses.

A simple structure is:

```text
reading-list/
  src/
    db.js
    models/
      Book.js
    index.js
  .env                 # local only; do not commit
  .gitignore
  package.json
```

## 3. Add a start script

In `package.json`, add a script under `scripts`:

```json
{
  "scripts": {
    "start": "node src/index.js"
  }
}
```

Keep the existing package fields and dependencies. Run the application with `npm start`.

## 4. Configure secrets safely

A database URI may contain a username and password. Store it in an environment variable instead of writing it into JavaScript or committing it.

For local development, you can use Node's built-in environment variable support in a recent Node version, or use a package such as `dotenv`. Example `.env`:

```text
MONGODB_URI=mongodb://127.0.0.1:27017/reading_list
```

Add `.env` to `.gitignore`:

```gitignore
node_modules/
.env
```

Load the value and fail clearly if it is missing:

```js
const uri = process.env.MONGODB_URI;
if (!uri) throw new Error('Set MONGODB_URI before starting the app');
```

A committed `.env.example` can document variable names using harmless placeholders:

```text
MONGODB_URI=mongodb://127.0.0.1:27017/reading_list
```

Do not put real credentials in that example.

## 5. Keep database setup separate

A connection module makes startup and tests easier to reason about:

```js
// src/db.js
const mongoose = require('mongoose');

async function connectDatabase(uri) {
  await mongoose.connect(uri);
  console.log('MongoDB connected');
}

module.exports = { connectDatabase };
```

Then in your entry point, call the connection before database work. When setup fails, let the error reach a clear top-level handler instead of silently continuing.

## Exercises

1. What does `package.json` remember for your project?
2. Why should `.env` normally be ignored by Git?
3. Where would you put a reusable connection function?

### Answers

1. Project metadata, scripts, and dependency declarations, among other configuration.
2. It can contain credentials or other private configuration. Ignoring it reduces accidental exposure.
3. In a dedicated module such as `src/db.js`, which can be imported by the application and tests.

## Challenge: create a safe starter

Create a Node project, install Mongoose, add `.env` and `.gitignore`, and write a `connectDatabase(uri)` function. Verify that the URI is read from `process.env.MONGODB_URI`, not a hard-coded password.

### Example solution outline

```js
require('dotenv').config(); // if using dotenv
const { connectDatabase } = require('./db');

async function start() {
  const uri = process.env.MONGODB_URI;
  if (!uri) throw new Error('MONGODB_URI is required');
  await connectDatabase(uri);
}

start().catch((error) => {
  console.error('Startup failed:', error.message);
  process.exitCode = 1;
});
```

## Key takeaways

- Install Mongoose as a project dependency.
- Keep connection setup in a reusable module.
- Keep credentials in environment configuration and ignore local secret files.
- Connect before running database operations.

## Further reading

- [Mongoose Quick Start](https://mongoosejs.com/docs/index.html)
- [Node.js environment variables](https://nodejs.org/api/environment_variables.html)
- [npm package.json](https://docs.npmjs.com/cli/v11/configuring-npm/package-json)
