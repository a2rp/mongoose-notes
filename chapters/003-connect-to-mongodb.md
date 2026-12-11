# Chapter 003: Connect to MongoDB

## Learning goals

Connect an application to a local or hosted MongoDB database, handle connection failures, and close the connection cleanly.

## 1. Use an explicit connection URI

A local development URI often looks like this:

```text
mongodb://127.0.0.1:27017/reading_list
```

The pieces are the protocol, host, port, and database name. Prefer `127.0.0.1` for local examples because it avoids some IPv4/IPv6 localhost resolution surprises. A hosted provider supplies a different URI, often using `mongodb+srv://`. Treat the full URI as a secret if it contains credentials.

## 2. Connect before database work

```js
const mongoose = require('mongoose');

async function main() {
  await mongoose.connect(process.env.MONGODB_URI);
  console.log('Connected to', mongoose.connection.name);
  // Define/use models and run database work here.
}

main().catch((error) => {
  console.error('Could not start:', error.message);
  process.exitCode = 1;
});
```

`mongoose.connect()` returns a promise. `await` ensures that startup waits for connection readiness before later code uses the database. Do not start listening for API requests if your app cannot serve them without the database, unless you have deliberately designed an offline/degraded mode.

## 3. A reusable connection module

```js
// src/db.js
const mongoose = require('mongoose');

async function connectDatabase(uri) {
  if (!uri) throw new Error('Database URI is required');
  await mongoose.connect(uri);
  return mongoose.connection;
}

async function disconnectDatabase() {
  await mongoose.disconnect();
}

module.exports = { connectDatabase, disconnectDatabase };
```

The URI is passed in rather than read inside the module. This makes the function easier to test and reuse with different environments.

## 4. Connection events and errors

You can observe the default connection:

```js
mongoose.connection.on('error', (error) => {
  console.error('MongoDB connection error:', error.message);
});

mongoose.connection.on('disconnected', () => {
  console.warn('MongoDB disconnected');
});
```

A listener is useful for operational logging, but it does not replace handling the initial `connect()` promise. Log enough to diagnose a problem, but avoid printing the URI because it may expose credentials.

## 5. Close connections

Short scripts should disconnect after work. Long-running servers should close cleanly when they receive a termination signal:

```js
async function shutdown(signal) {
  console.log(`Received ${signal}; closing database connection`);
  await mongoose.disconnect();
  process.exit(0);
}

process.once('SIGINT', () => shutdown('SIGINT'));
process.once('SIGTERM', () => shutdown('SIGTERM'));
```

In production code, coordinate this with your HTTP server too: stop accepting requests, wait for in-flight work, then close the database.

## Common connection mistakes

- Incorrect hostname, port, or database name.
- Database server is not running or network access is blocked.
- Hosted database IP access rules do not include the application environment.
- Credentials contain reserved URI characters that were not encoded.
- The app starts queries before awaiting its connection.

## Exercises

1. What does `await mongoose.connect(uri)` guarantee to the next line when it succeeds?
2. Why should connection errors not print the entire URI?
3. Name two common causes of a failed connection.

### Answers

1. The returned connection promise has resolved; the app can proceed with database operations on that connection.
2. A URI can include usernames, passwords, or other private connection details.
3. Examples: MongoDB is stopped, an incorrect URI, network/firewall restrictions, or hosted IP access rules.

## Challenge: controlled startup and shutdown

Write a script that reads `MONGODB_URI`, exits with a useful error when missing, connects, prints the database name, then disconnects.

### Solution

```js
const mongoose = require('mongoose');

async function main() {
  const uri = process.env.MONGODB_URI;
  if (!uri) throw new Error('Set MONGODB_URI');
  await mongoose.connect(uri);
  console.log(`Connected to ${mongoose.connection.name}`);
  await mongoose.disconnect();
}

main().catch((error) => {
  console.error(error.message);
  process.exitCode = 1;
});
```

## Key takeaways

- `connect()` is asynchronous: await it before issuing queries.
- Use environment configuration and never log secrets.
- Handle initial connection errors and close connections during shutdown.

## Further reading

- [Mongoose Connections](https://mongoosejs.com/docs/connections.html)
- [Mongoose Quick Start](https://mongoosejs.com/docs/index.html)
