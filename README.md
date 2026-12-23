# nodejs-backend-development

# Node.js Backend Development: Important Notes, Questions, and Answers

This guide summarizes core concepts, common interview questions, and practical answers for Node.js backend development.

## 1. Node.js Fundamentals

### Important notes

- Node.js is a JavaScript runtime built on Chrome's V8 engine.
- It uses an event-driven, non-blocking I/O model.
- Node.js is suitable for APIs, real-time applications, streaming, and I/O-heavy services.
- JavaScript is single-threaded in its main execution context.
- Expensive CPU work can block the event loop, so use worker threads or separate jobs/services.
- CommonJS uses `require()` and `module.exports`; ES Modules use `import` and `export`.
- Node.js is not ideal as the only runtime for high-CPU tasks such as complex scientific calculations.

### Questions and answers

**Q1: What is Node.js?**

A JavaScript runtime used to execute JavaScript outside a browser. It provides APIs for files, networking, operating systems, and other server capabilities.

**Q2: Why is Node.js fast?**

Its V8 JavaScript engine and event-driven, non-blocking I/O model allow one process to handle many concurrent operations efficiently.

**Q3: What does single-threaded mean?**

JavaScript code generally runs on one main thread. Node.js uses internal threads through libuv and supports worker threads for JavaScript work. I/O operations can complete without blocking JavaScript execution.

**Q4: What is the difference between CommonJS and ES Modules?**

CommonJS uses `require()` and `module.exports`. ES Modules use `import` and `export`. Prefer ES Modules for modern projects, but remain consistent within a package.

**Q5: What is the difference between `process.nextTick()`, microtasks, and timers?**

`process.nextTick()` runs next-tick callbacks after the current JavaScript call stack. Promise microtasks run after the stack and before the next timer phase. Timers execute callbacks in the timers event-loop phase.

## 2. Event Loop and Asynchronous Programming

### Important notes

- Never block the event loop with synchronous file operations or heavy loops.
- Use callbacks, promises, or `async`/`await`.
- `async`/`await` is promise-based syntax, not a separate asynchronous system.
- Always handle promise rejections.
- Keep I/O operations concurrent with `Promise.all()` only when operations can safely run together.
- Use `Promise.allSettled()` when all results are needed even if some fail.

### Questions and answers

**Q1: What is an event loop?**

The event loop schedules and executes callbacks when asynchronous operations complete. It allows Node.js to continue running while I/O is in progress.

**Q2: What is callback hell?**

Deeply nested callbacks that make code difficult to read and maintain. Promises and `async`/`await` provide clearer control flow.

**Q3: How does `Promise.all()` differ from `Promise.allSettled()`?**

`Promise.all()` rejects immediately when one promise rejects. `Promise.allSettled()` waits for every promise and returns the status of each result.

**Q4: How should errors be handled in asynchronous code?**

Use `try/catch` around `await` operations and `.catch()` for promise chains. Log and return an appropriate HTTP error from the application layer.

Example:

```js
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await userService.findById(req.params.id);

    if (!user) {
      return res.status(404).json({ message: "User not found" });
    }

    return res.json({ data: user });
  } catch (error) {
    return next(error);
  }
});
```

## 3. Modules and Package Management

### Important notes

- A module encapsulates code and dependencies.
- Use `npm init` to create a package and `npm install` to add dependencies.
- Keep runtime dependencies in `dependencies`.
- Keep build tools and test frameworks in `devDependencies`.
- Commit a lock file (`package-lock.json`) for reproducible installations.
- Use environment variables for configuration.
- Never commit API keys, passwords, private keys, or tokens.

### Questions and answers

**Q1: What is package.json?**

It describes package metadata, scripts, dependencies, entry points, and runtime configuration.

**Q2: What is the difference between dependencies and devDependencies?**

Runtime dependencies are required to execute the application. Dev dependencies are generally needed only during development or testing.

**Q3: What is middleware?**

Middleware is a function in the Express request pipeline that can inspect or modify a request, end the response, or pass control to the next function.

## 4. Express.js and REST APIs

### Important notes

- Express provides routing and middleware for HTTP applications.
- Use plural resource names, for example `/users` and `/users/:id`.
- Use correct HTTP methods: `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
- Use correct status codes:
  - `200`: success
  - `201`: resource created
  - `204`: success with no response body
  - `400`: invalid request
  - `401`: not authenticated
  - `403`: authenticated but not authorized
  - `404`: resource not found
  - `409`: conflict
  - `422`: valid syntax but unprocessable data
  - `500`: unexpected server error
- Validate and sanitize input at the boundary.
- Centralize error handling.
- Do not trust client-provided IDs or authorization claims.
- Use pagination for large collections.
- Use route parameters for identities and query parameters for filtering, sorting, and pagination.

### Questions and answers

**Q1: What is middleware?**

In Express, middleware receives `(req, res, next)`. It can process requests, terminate responses, or call `next()` to continue.

**Q2: What is the difference between `PUT` and `PATCH`?**

`PUT` is generally a full replacement of the resource. `PATCH` applies partial changes.

**Q3: What is the difference between authentication and authorization?**

Authentication proves who the user is. Authorization decides what that authenticated identity is allowed to do.

**Q4: What is CORS?**

CORS controls whether browsers allow a web page to make cross-origin HTTP requests to a server. It is not a replacement for authentication or authorization.

**Q5: How should a REST API respond consistently?**

Use consistent JSON structures and status codes.

```json
{
  "data": {
    "id": "123",
    "name": "Abhi"
  }
}
```

Errors can use:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required"
  }
}
```

**Q6: What is idempotency?**

An operation is idempotent if repeated requests have the same resulting state. `GET`, `PUT`, and `DELETE` are normally designed to be idempotent. `POST` normally creates a resource and may need an idempotency key for retries.

Example Express application:

```js
import express from "express";

const app = express();

app.use(express.json());

app.get("/health", (req, res) => {
  res.json({ status: "ok" });
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({
    error: {
      code: err.code || "INTERNAL_ERROR",
      message: err.status ? err.message : "An unexpected error occurred"
    }
  });
});

app.listen(process.env.PORT || 3000);
```

## 5. Validation and Error Handling

### Important notes

- Validate required fields, types, formats, lengths, and allowed values.
- Return field-level validation errors when useful.
- Return `400` or `422` for invalid client input.
- Centralize unexpected server errors.
- Add a unique error code for client handling.
- Avoid logging secrets or personal data unnecessarily.
- Use structured logs with request IDs.

### Questions and answers

**Q1: Where should validation occur?**

Validate immediately after a request reaches the application, before database or business logic. Revalidate at trust boundaries and use database constraints for critical integrity rules.

**Q2: What is the difference between operational and programmer errors?**

Operational errors are expected runtime failures, such as network or database timeouts. Programmer errors are bugs, such as accessing an undefined property.

**Q3: Should an API expose internal error details?**

No. Return a safe message and log the full error only on the server.

## 6. Authentication and Security

### Important notes

- Hash passwords with Argon2 or bcrypt.
- Never use plain text passwords or fast hashes such as MD5 or SHA-256 alone.
- Use HTTPS in production.
- Store secrets in environment variables or a secrets manager.
- Set secure cookie attributes: `HttpOnly`, `Secure`, and `SameSite`.
- Prevent SQL injection with parameterized queries or safe ORM operations.
- Escape output or use framework protections to prevent XSS.
- Enforce authorization on every protected route and sensitive operation.
- Rate-limit authentication and public endpoints.
- Validate uploaded files and do not execute or serve them from executable locations.
- Use security headers and CORS allowlists.
- Rotate secrets and revoke compromised sessions.

### Questions and answers

**Q1: What is JWT?**

JWT is a compact token format containing claims. A signed JWT is useful for integrity, but the server must validate issuer, audience, expiration, and signature.

**Q2: Where should a JWT be stored?**

An `HttpOnly`, `Secure`, `SameSite` cookie is generally safer from XSS than browser storage. Storage and revocation depend on the threat model and deployment.

**Q3: What is the difference between session-based authentication and JWT?**

Session authentication stores server-side session state or uses a session store. JWT authentication carries claims in a token. Both require secure transport, expiration, and correct authorization.

**Q4: How do you prevent SQL injection?**

Use parameterized queries or validated ORM operations. Never build SQL strings by concatenating untrusted input.

**Q5: What is CSRF and how is it prevented?**

Cross-Site Request Forgery tricks a browser into sending a request with its credentials. Prevention includes SameSite cookies, CSRF tokens, origin checking, and secure cookie configuration.

**Q6: What is rate limiting?**

Rate limiting restricts how many requests a client or account can make within a time window. It protects APIs from abuse and brute-force attacks.

## 7. Databases

### Important notes

- SQL databases provide structured schemas and transactions.
- NoSQL databases provide flexible document, key-value, column, or graph models.
- Choose based on relationships, consistency, scale, and access patterns.
- Use migrations to change database schemas.
- Use indexes on columns frequently used for filtering or sorting.
- Avoid unbounded queries and `SELECT *` for large tables.
- Use transactions for operations that must succeed or fail together.
- Use connection pooling and configure limits.
- Back up databases and test restore procedures.

### Questions and answers

**Q1: What is ACID?**

Atomicity, consistency, isolation, and durability: transaction guarantees in relational databases.

**Q2: What is a transaction?**

A group of database operations that commit together or roll back together.

**Q3: What is normalization?**

Normalization organizes data to reduce redundancy and update anomalies. Denormalization may improve read performance but requires careful consistency management.

**Q4: What is an index?**

An index helps the database find rows faster. It improves reads but adds storage and write cost.

**Q5: What is N+1?**

N+1 occurs when code loads a list and performs one additional query for each item. Fix it with joins, eager loading, or batching.

**Q6: What is a database connection pool?**

A pool reuses a limited set of database connections instead of opening and closing a connection for every operation.

## 8. Testing

### Important notes

- Unit tests test isolated functions or classes.
- Integration tests test interactions between components.
- End-to-end tests test the application from an external entry point.
- Mock only external boundaries.
- Use a test database and cleanup between tests.
- Keep tests deterministic and independent.
- Test success paths, validation failures, authorization, and database failures.

### Questions and answers

**Q1: What are unit and integration tests?**

Unit tests isolate one small behavior. Integration tests verify that multiple application components work together.

**Q2: What is TDD?**

Test-driven development writes a failing test, implements the behavior, and refactors while keeping the test passing.

**Q3: What is test coverage?**

Coverage reports the lines or branches executed by tests. High coverage does not guarantee correct behavior or good tests.

## 9. Logging, Monitoring, and Production

### Important notes

- Use structured JSON logs in production.
- Include request IDs and relevant identifiers without secrets or passwords.
- Monitor request latency, error rate, throughput, memory, CPU, and event-loop delay.
- Use health and readiness endpoints.
- Add graceful shutdown for HTTP servers and workers.
- Use process managers or containers for restarts and resource limits.
- Use reverse proxies or load balancers for TLS, routing, and distribution.
- Store logs centrally.
- Define alerts for abnormal error rates and latency.

### Questions and answers

**Q1: What is graceful shutdown?**

It stops accepting new work, closes existing connections, finishes active work, and then exits so requests and jobs are not abruptly lost.

**Q2: What is the difference between liveness and readiness?**

Liveness indicates whether the process is running. Readiness indicates whether it is prepared to serve traffic.

**Q3: What is horizontal scaling?**

Horizontal scaling adds application instances. Shared state must be moved to databases, caches, queues, or object storage.

## 10. Caching and Message Queues

### Important notes

- Cache frequently read, expensive, and relatively stable data.
- Define cache expiration and invalidation rules.
- Use Redis for caching, rate limits, locks, and queues.
- A cache miss is normal and should fall back to the source of truth.
- Queue long-running tasks such as emails, reports, and video processing.
- Use retries with backoff and a dead-letter mechanism.
- Make workers idempotent because messages may be delivered more than once.

### Questions and answers

**Q1: When should data be cached?**

Cache data when reads are frequent, generation is expensive, and slightly stale data is acceptable. Avoid caching highly sensitive or rapidly changing data.

**Q2: How do retries cause duplicate work?**

Network or worker failures can make a successful operation look unsuccessful. Use unique operation IDs or database constraints so repeated work is harmless.

## 11. Architecture and Project Structure

### Recommended structure

```text
src/
  config/
  controllers/
  middleware/
  routes/
  services/
  repositories/
  models/
  utils/
  app.js
server.js
tests/
```

### Important notes

- Separate HTTP concerns from business logic.
- Keep database access in repositories or a dedicated data layer.
- Use dependency injection for testability when it improves the design.
- Follow an existing project convention instead of adding unnecessary abstractions.
- Keep modules focused and small.
- Use environment-specific configuration.

### Questions and answers

**Q1: What is MVC?**

MVC separates application concerns into models, views, and controllers. In APIs, controllers receive HTTP requests and call services or models.

**Q2: What is clean architecture?**

Clean architecture organizes code around business rules and keeps frameworks, UI, and infrastructure as replaceable outer layers.

**Q3: When should microservices be used?**

Use microservices only when independent deployment, scaling, ownership, or failure isolation provides real benefits. A modular monolith is often simpler for smaller systems.

## 12. Quick Interview Revision

1. Node.js is single-threaded for JavaScript execution and uses the event loop for asynchronous I/O.
2. Use `async`/`await` for readable asynchronous code and handle every rejection.
3. Express middleware executes in registration order.
4. Use HTTP status codes that describe the result accurately.
5. Authentication proves identity; authorization proves permission.
6. Never trust client input or expose secrets.
7. Hash passwords and use parameterized database queries.
8. Use migrations, indexes, connection pools, and transactions appropriately.
9. Use pagination and avoid loading all records into memory.
10. Log safely, monitor latency and errors, and add graceful shutdown.
11. Cache intentionally and invalidate based on data ownership.
12. Make background jobs retry safely and idempotently.
13. Add unit, integration, and end-to-end tests for critical behavior.
14. Secure cookies with `HttpOnly`, `Secure`, and `SameSite`.
15. Use HTTPS and least-privilege access in production.