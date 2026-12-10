# Fakes and mocks at system boundaries

Use this file when the test reaches something you do not control: a network service, a database, the clock, randomness, the file system, environment variables or another process. For choosing expected values and assertions, see `testing.md`.

Terms used below:

- **System boundary**: the point where your code hands work to something outside the repository's control or outside the process, such as a payment provider, an email service, a database server, the system clock or the operating system.
- **Test double**: anything that stands in for a real dependency during a test.
- **Fake**: a small working stand-in with real behavior, such as an in-memory store or a local HTTP server that answers like the provider.
- **Stub**: a stand-in that returns fixed answers.
- **Mock**: a stand-in that records how it was called so the test can assert on those calls.

## 1. Decide whether to replace anything

Go through this list in order; the first item that applies decides.

1. The dependency is your own code (a class, module or function in this repository): use the real one. Do not mock it.
2. The dependency is a local resource the repository already runs in tests (a test database, a temporary directory, an in-memory queue): use it the way existing tests do.
3. The dependency is outside the process and slow, costly, rate-limited, nondeterministic, or needs credentials you were not given: replace it at the boundary with a fake or stub.
4. The dependency is time, randomness, or generated identifiers: control it with a fixed clock, a seeded generator or a fixed sequence passed in at the boundary.

Replace things in this order of preference: a fake or stub at an existing boundary, then the repository's existing test helper for that boundary, then a new double. Never replace a collaborator inside the code under test to make a test easier.

## 2. What to replace and what to keep real

Replace at the boundary:

- external APIs: payments, email, SMS, storage buckets, third-party auth, AI model APIs;
- the clock and timers;
- random numbers and generated identifiers;
- network calls to other services you do not own;
- the file system when the repository has no temporary-directory pattern, or when the case needs a failure the real file system cannot produce on demand (disk full, permission denied).

Keep real:

- your own modules and classes, including the ones the code under test calls;
- pure functions, parsers, validators and formatters;
- the database when the repository provides a test database or in-memory engine; replace it only when existing tests already do;
- the file system when a temporary directory is enough.

## 3. Where the boundary goes in the code

Doubles are easy when the dependency is passed in, and hard when the code builds it inside itself.

- **Passed in**: the function or constructor takes the client, clock or store as a parameter, or reads it from a context object. The test passes a double. This is the preferred shape.
- **Built inside**: the code creates the client itself from a global or an environment variable. Look for an existing override the repository already uses (a configuration value for the base URL, a test setting, a module-level replacement the test framework supports). Use that.
- **No override exists**: adding one is a production change. If the request does not include production changes, stop and report the smallest change that would create the seam. Do not add a test-only export or flag on your own; see "Production code only tests call" in `testing.md`.

Prefer one function per external operation over one generic request function. With separate `getUser`, `listOrders` and `createOrder` functions, a test replaces only the one it needs and gives it a single fixed answer. A double for a single `request(path, options)` function has to inspect its arguments to decide what to return, and that branching logic becomes untested code inside the test.

## 4. Building the double

1. Start from the real contract. Use the provider's published schema, an existing contract file in the repository, or a recorded response from a test account. Do not invent field names or status codes.
2. Return only the fields the code reads, with the exact names and types the provider uses.
3. Make the double refuse what it does not expect. An unknown route, method or request shape should fail loudly with a clear message, not return an empty success. A silent default lets a broken request pass.
4. Validate what the code sends. If a request body schema is available, check each request against it and fail the test on a mismatch.
5. Include the failure answers the code must handle: timeouts, server errors, rate-limit responses with a retry delay, malformed bodies, duplicate deliveries for webhooks, and expired tokens. One case per failure mode the request names.
6. Compute time-based values when the response is built, from the controlled clock, not as literals written when the test was written. A retry header that says "retry at" a fixed past date tests nothing.
7. Keep the double next to existing doubles for the same service if there are any, and reuse them. Do not create a second double for a service that already has one.

## 5. Safety rules for fakes of network services

- Bind a local fake server to the loopback address only (for example `127.0.0.1`) on a port the operating system assigns. Do not hard-code a port; another worktree may be using it.
- Point the code at the fake through its configured base URL or injected transport. Before the test runs, check that the configured URL is a plain loopback address. If it is anything else, fail the test rather than send traffic out.
- Use synthetic credentials shaped like test-mode keys. Refuse to run if a credential looks like a live or production key.
- Give the fake an idle timeout and stop it in the test's clean-up, including after a failure, as the profile's clean-up step requires.
- Never record from a production account. Recorded responses come only from synthetic or sandbox accounts.
- Before saving a recorded response, keep only the fields on an explicit allowlist: status, protocol headers, the schema shape and synthetic identifiers. Drop names, emails, addresses, free-text notes, IP addresses and auth headers. Scrubbing by pattern misses ordinary personal text; allowlisting does not.

## 6. What to assert when a double is involved

Assert outcomes an outside observer could see:

- what the external service received: the request body, the headers that carry meaning (idempotency key, signature), the number of charges or messages;
- what the code returned or stored, read back through its own interface;
- that an effect happened at most once when the requirement says so, for example one charge after a retried webhook;
- that nothing was sent when the requirement says nothing should be, paired with a case where something is sent, so the test can see a send at all.

Do not assert:

- that an internal helper was called, or in what order internal helpers ran;
- debug log lines, unless logging is the contract;
- the exact sequence of calls to the double, unless the order is visible to the outside system (for example, "create customer" must reach the provider before "charge customer").

Apply the wrong-result edit from `testing.md` section 5 here too: if the test stays green when the code under test mishandles the double's answer, the test is asserting on the double rather than on the code.

## 7. Recognising mock-heavy tests

A test has too many doubles when any of these is true:

- more lines set up doubles than exercise and assert behavior;
- the double contains branching logic to decide what to return;
- the main assertion is on how a double was called rather than on an outcome;
- the test doubles a module from this repository;
- the test would still pass if the code under test were replaced with a function that only calls the doubles in the same order.

When you see one, move the seam outward so more real code runs, or replace several mocks with one fake that behaves like the real service.

## 8. Record what the double does not prove

A fake proves the code works against your understanding of the service, not against the service. In the "not proven" line of the value record, name the gaps that apply:

- changes in the provider's schema or error codes since the contract was captured;
- provider behaviors the code depends on but the contract does not state, such as parsing an error message's wording;
- transport details: real TLS, proxies, connection resets, chunked responses;
- live account rules: fraud checks, hosted login or consent screens, quota windows, real retry timing.

A passing test with a fake never stands in for a live check the request requires. If the request needs proof against the real service and you have no approved access, escalate.

## 9. Language notes

- In TypeScript and JavaScript, module-replacement features in test frameworks are global to the test file. Reset them between tests, and prefer passing the dependency in over replacing a module.
- In Python, patch the name where the code under test looks it up, not where it is defined, and use the patch as a context manager or decorator so it is undone after the test.
- In Go, take an interface or a function value as a parameter; avoid package-level variables reassigned in tests, which leak across parallel tests.
