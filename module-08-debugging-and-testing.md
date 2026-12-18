<div align="center">

![Module 8](https://img.shields.io/badge/Module_8-c15f3f?style=for-the-badge&labelColor=221c17)
![Time](https://img.shields.io/badge/⏱_45_min-3b3029?style=for-the-badge&labelColor=221c17)
![Difficulty](https://img.shields.io/badge/Intermediate-c15f3f?style=for-the-badge&labelColor=221c17)

# Debugging and Testing

**Learn how to find and fix problems with AI assistance**

[← Previous](module-07-git-operations.md) · [🏠 Home](README.md) · [Next →](module-09-real-world-project.md)

</div>

---

## What You'll Learn

The two skills that save you the most pain as a developer: debugging and testing. Reading error messages, debugging with a method instead of vibes, writing unit and integration tests, test-driven development, and chasing down performance problems. Getting comfortable with these early pays off more than almost anything else you can learn.

---

## Lesson 1: Reading and Understanding Error Messages

### Anatomy of an Error Message

An error message tells you four things:
- *What* went wrong
- *Where* it happened (file and line)
- *Why* it happened (sometimes)
- The *stack trace* -- the path the code took to get there

---

### Example Error Message

```text
TypeError: Cannot read properties of undefined (reading 'name')
    at getUser (/app/services/userService.js:15:24)
    at /app/routes/users.js:42:18
    at Layer.handle [as handle_request] (/app/node_modules/express/lib/router/layer.js:95:5)
```

How to read it:

**Error Type:** `TypeError` -- the category of error.

**Error Message:** `Cannot read properties of undefined (reading 'name')` -- you're trying to read `.name` off something that's `undefined`.

**Stack Trace:**
- Line 1: Error occurred in `userService.js` at line 15
- Line 2: Called from `users.js` at line 42
- Line 3: Part of Express routing (framework code -- usually safe to ignore)

---

### Getting Help from Claude Code

Paste the error straight in and ask:

```text
I'm getting this error:
TypeError: Cannot read properties of undefined (reading 'name')
    at getUser (/app/services/userService.js:15:24)

Can you explain what this means and how to fix it?
```

Claude Code explains it in plain English, shows you the offending code, suggests a fix, and tells you why it happened in the first place.

---

## Lesson 2: Systematic Debugging Strategies

### The Debugging Process

When something breaks, the temptation is to start changing things at random. Resist it. Follow a process.

**1. Reproduce the Error**
```text
The app crashes sometimes when users log in.
Help me create a reliable way to reproduce this error.
```

**2. Isolate the Problem**
```text
The error happens in the login flow.
Show me the login function and let's trace through it step by step.
```

**3. Identify the Cause**
```text
Read the login function and tell me what could cause it to crash.
```

**4. Fix the Issue**
```text
Add validation to check if the user object exists before accessing properties.
```

**5. Verify the Fix**
```text
Run the tests to make sure the fix works and doesn't break anything else.
```

---

### Using Console Logs for Debugging

Oldest trick in the book, still works great. Have Claude Code add debug logs:

```text
Add console.log statements to the login function to show:
- When the function is called
- What the input parameters are
- What the database query returns
- Any intermediate values
```

Then clean up after yourself:

```text
Remove all the debug console.log statements I added
```

---

### Using Debugger Statements

For finer control, drop a `debugger` statement in:

```text
Add a debugger statement in the calculateTotal function
right before it calculates the tax.
```

Then run with:
```bash
node inspect app.js
```

---

## Lesson 3: Writing Unit Tests

### What are Unit Tests?

Unit tests check that individual functions and components work in isolation. They catch bugs early, double as documentation of how your code should behave, make refactoring far safer, and quietly push you toward better code. If you're not writing them yet, this is the module where that changes.

---

### Writing Your First Test with Claude Code

Jest is a popular JavaScript testing framework. Don't have it yet? Claude Code can install it - just ask: "Set up Jest for testing in this project."

Tell it what to test and which cases matter:

```text
Write unit tests for the calculateTotal function using Jest.

Test cases:
- Calculates correctly with positive numbers
- Returns 0 for empty cart
- Handles discounts correctly
- Throws error for negative prices
```

Claude Code will create something like this:

```javascript
// calculateTotal.test.js
const { calculateTotal } = require('./calculateTotal');

describe('calculateTotal', () => {
  test('calculates correctly with positive numbers', () => {
    const items = [
      { price: 10, quantity: 2 },
      { price: 5, quantity: 1 }
    ];
    expect(calculateTotal(items)).toBe(25);
  });

  test('returns 0 for empty cart', () => {
    expect(calculateTotal([])).toBe(0);
  });

  test('handles discounts correctly', () => {
    const items = [{ price: 100, quantity: 1 }];
    const discount = 0.1; // 10% off
    expect(calculateTotal(items, discount)).toBe(90);
  });

  test('throws error for negative prices', () => {
    const items = [{ price: -10, quantity: 1 }];
    expect(() => calculateTotal(items)).toThrow('Price cannot be negative');
  });
});
```

---

### Running Tests

```text
Run the Jest tests
```

Claude Code runs:
```bash
npm test
```

And shows you the results:
```text
PASS  ./calculateTotal.test.js
  calculateTotal
    ✓ calculates correctly with positive numbers (3ms)
    ✓ returns 0 for empty cart (1ms)
    ✓ handles discounts correctly (2ms)
    ✓ throws error for negative prices (4ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
```

---

### Testing Edge Cases

The happy path is easy. Edge cases are where the bugs hide. Ask for them by name:

```text
Add tests for edge cases to the calculateTotal tests:
- Very large numbers
- Floating point precision
- null or undefined inputs
- Missing quantity field
- Zero quantity
```

---

## Lesson 4: Integration Tests

### What are Integration Tests?

Integration tests check that different parts of your app work together - API endpoints, database operations, auth flows, third-party calls. Unit tests check the pieces; integration tests check the wiring between them.

---

### Writing API Integration Tests

Supertest is a library for testing HTTP endpoints. Need it? Ask Claude Code: "Install Supertest for API testing."

```text
Create integration tests for the /api/users endpoint using Supertest.

Test:
- GET /api/users returns list of users
- POST /api/users creates a new user
- POST /api/users validates required fields
- GET /api/users/:id returns specific user
- GET /api/users/:id returns 404 for non-existent user
- PUT /api/users/:id updates user
- DELETE /api/users/:id deletes user
```

Claude Code creates:

```javascript
// users.test.js
const request = require('supertest');
const app = require('../app');
const db = require('../db');

describe('Users API', () => {
  beforeEach(async () => {
    // Clear database before each test
    await db.clear('users');
  });

  describe('GET /api/users', () => {
    test('returns list of users', async () => {
      const response = await request(app)
        .get('/api/users')
        .expect(200);

      expect(Array.isArray(response.body)).toBe(true);
    });
  });

  describe('POST /api/users', () => {
    test('creates a new user', async () => {
      const newUser = {
        name: 'John Doe',
        email: 'john@example.com'
      };

      const response = await request(app)
        .post('/api/users')
        .send(newUser)
        .expect(201);

      expect(response.body).toMatchObject(newUser);
      expect(response.body).toHaveProperty('id');
    });

    test('validates required fields', async () => {
      const response = await request(app)
        .post('/api/users')
        .send({ name: 'John' }) // missing email
        .expect(400);

      expect(response.body).toHaveProperty('error');
    });
  });

  // More tests...
});
```

---

## Lesson 5: Test-Driven Development (TDD)

### What is TDD?

Short version: write the tests BEFORE the code.

The process is a tight loop:
1. Write a failing test
2. Write the minimum code to make it pass
3. Refactor if needed
4. Repeat

It feels backwards at first. Stick with it - it turns natural fast, and it forces you to decide what the code should actually do before you start typing.

---

### TDD Example with Claude Code

**Step 1: Write the test first**
```text
I want to create a password validator function.
First, write tests for it that check:
- Password is at least 8 characters
- Contains at least one uppercase letter
- Contains at least one number
- Contains at least one special character

Don't write the function yet, just the tests.
```

**Step 2: Watch it fail**
```text
Run the tests
```

Tests fail because the function doesn't exist yet. That's the point.

**Step 3: Implement**
```text
Now create the validatePassword function that makes all the tests pass.
```

**Step 4: Verify**
```text
Run the tests again
```

Tests pass.

**Step 5: Refactor**
```text
The validatePassword function works but is hard to read.
Refactor it to be more clear while keeping tests passing.
```

---

### TDD in Practice: Automating the Workflow

Once the loop feels natural, speed it up by handing Claude Code the whole cycle:

```text
Using TDD, add an email validation utility:

1. Write tests for: valid emails, invalid emails, edge cases (empty string,
   very long emails, unicode characters, multiple @ signs)
2. Run tests -- confirm they fail
3. Implement the minimum code to pass
4. Run tests -- confirm they pass
5. Refactor for readability
6. Run tests one more time to confirm nothing broke

Do all steps in sequence, showing me the test results at each stage.
```

**The power move:** set up a continuous TDD loop where Claude Code watches for failures and fixes them on its own:

```text
Watch the test suite. Every time a test fails:
1. Read the failing test to understand what's expected
2. Find the relevant source code
3. Fix the code to make the test pass
4. Run the full suite to make sure nothing else broke
```

This is how TDD becomes second nature - the tests drive the code, and you spend your attention defining the behavior you want instead of typing the implementation.

### Why "Write the Check First" Matters Even More With AI

TDD isn't only a testing style anymore. When an agent does the work, the test is the thing that tells it - and you - whether the work is actually done.

Three rules I follow:

- **The check comes before the work.** If you write the check after seeing the code, you'll write a check the code already passes.
- **A program should be able to run it.** "Tests pass" or "the build exits 0" can be checked by a machine. "Looks good" can't.
- **No error isn't the same as correct.** A script that runs without crashing can still return the wrong numbers. Check the output, not just the exit code.

Pair this with `/goal` from Module 6 and you get a loop that runs until your check passes:

```text
/goal npm test exits 0, including the new tests for email validation, and no existing test was changed, or stop after 10 turns
```

> The paid Advanced Module 29 builds on this: checks that run every time on their own, retry caps, and gates that decide what still needs your approval. It's in the [Complete Bundle](https://payhip.com/b/S8nU1).

### Tests That Are Hard to Fool

When an agent writes the code, unit tests have a weak spot: they can all pass while the feature is broken, because the same agent that misread the feature also wrote the tests. Before a big change, ask for tests that check the result the way a user would see it:

| Kind | What it checks | Good for |
|------|----------------|----------|
| **End-to-end** | A real flow, from the outside: sign up, log in, pay | Anything a user touches |
| **Property** | Hundreds of generated inputs against a rule that must always hold ("a sorted list has the same items as the input") | Parsers, calculations, data transforms |
| **Before/after** | The same inputs through the old code and the new code, results compared | Refactors and migrations, where behavior must not change |

Ask for them **before** any code changes, then read them yourself. A short test file is much faster to review than the whole change at the end:

```text
We're moving checkout from the old Charges API to Payment Intents. Before you change any code, write the tests that tell us it's done, in tests/acceptance/. Focus on what could look fine and still be wrong, like a customer charged twice or a failed payment marked as paid. Keep the set small, show me which tests fail today and why, then stop so I can read them.
```

Once you're happy with them, commit them, and make sure Claude can't "fix" them to pass. One deny rule in `.claude/settings.json` blocks Claude's file tools from editing that folder:

```json
{ "permissions": { "deny": ["Edit(/tests/acceptance/**)"] } }
```

A shell command could still change those files, so before you merge, check that the folder still matches your commit: `git diff main -- tests/acceptance/` should print nothing.

### Let Claude Run the App: `/verify`

Tests check what you thought of. Running the app catches the rest. After a change, type `/verify`: Claude builds and starts your project, goes through the part that changed, and shows you what happened, instead of trusting tests and type checks. It needs no setup for most projects. When it has to work out how to launch yours, it saves the steps as a skill at `.claude/skills/verify/SKILL.md`, so the next run, and any other agent in the repo, follows the same recipe.

---

## Lesson 6: Debugging Common Scenarios

### Scenario 1: Null/Undefined Errors

```text
TypeError: Cannot read properties of undefined (reading 'x')
```

You'll meet this one constantly. Debug it with Claude Code:

```text
I'm getting "Cannot read properties of undefined (reading 'name')" in the getUser function.
Help me:
1. Find where the undefined value comes from
2. Add proper null checking
3. Handle the case gracefully
```

---

### Scenario 2: Async/Await Issues

```text
Promise rejection: Database query failed
UnhandledPromiseRejectionWarning
```

These are sneaky because the error often shows up far from the actual problem. Try:

```text
I have an unhandled promise rejection in the database query.
Show me:
1. Where the promise is rejected
2. Why it's not being caught
3. How to add proper error handling with try/catch
```

---

### Scenario 3: Logic Errors

Code runs fine, results are wrong. The worst kind - no error message to point the way.

```text
The shopping cart total is calculating incorrectly.
It should be $25 but shows $30.

Help me debug the calculateTotal function:
1. Add logging to show each step
2. Trace through with example data
3. Find where the calculation goes wrong
```

---

### Scenario 4: Performance Issues

Code works, but it drags.

```text
The user dashboard takes 5 seconds to load.

Help me:
1. Find which database queries are slow
2. Check for N+1 query problems
3. Add logging to measure each step
4. Suggest optimizations
```

Claude Code might come back with something like:

```text
Performance Analysis:

Found issues:
1. N+1 query (where loading a list of N items triggers N additional database queries instead of fetching everything in one query): Loading user's posts one at a time (100 queries!)
   Fix: Use JOIN to load in 1 query

2. Missing database index on user_id
   Fix: Add index for faster lookups

3. Loading all posts instead of paginating
   Fix: Add pagination (limit 20 per page)

Estimated improvement: 5s → 0.5s
```

**Pro tip: the build-error-resolver pattern.** When your build breaks with something cryptic, try this:

```text
My build is failing with this error: [paste error]

Don't just fix the immediate error. Instead:
1. Explain what the error means
2. Find the root cause (not just the symptom)
3. Fix it
4. Check if the same pattern exists elsewhere in the codebase
5. Fix those too if they'd cause the same problem
```

Fixes the whole class of bug, not just the one instance you happened to trip over.

---

## Lesson 7: Test Coverage and Quality

### Checking Test Coverage

```text
Run tests with coverage report
```

Claude Code runs:
```bash
npm test -- --coverage
```

And shows coverage:
```text
File             | % Stmts | % Branch | % Funcs | % Lines |
-----------------|---------|----------|---------|---------|
userService.js   |   85.71 |    75.00 |   100.0 |   85.71 |
authService.js   |   60.00 |    50.00 |    66.67|   60.00 |
```

---

### Improving Coverage

```text
The authService.js only has 60% coverage.
Write additional tests to cover:
- The error handling branches
- The password reset function
- Edge cases in token generation
```

---

### Testing Standards with Rules

You can codify your testing standards so Claude Code enforces them for you. Create a testing rule file:

**Example (.claude/rules/testing.md):**
```markdown
---
paths: ["**/*.test.*", "**/*.spec.*"]
---

## Testing Rules

- Every test file must have at least one describe block
- Test names must clearly state the expected behavior
- Always test: happy path, error cases, edge cases, boundary values
- Mock all external services (APIs, databases, email)
- Never use real credentials or external services in tests
- Tests must be independent -- no shared mutable state between tests
- Clean up any test data in afterEach/afterAll hooks
```

Now whenever Claude Code writes or edits a test, it follows these rules automatically for every matching file. No more test quality that drifts from one corner of the codebase to another.

---

### Mocking External Dependencies

You don't want your tests actually firing emails or hammering a third-party API. That's what mocking is for.

```text
Create tests for the sendEmail function, but mock the actual email sending.
The tests should verify the function is called with correct parameters
without actually sending emails.
```

Claude Code creates:

```javascript
jest.mock('../services/emailProvider');
const { sendEmail } = require('../services/emailService');
const emailProvider = require('../services/emailProvider');

test('sends welcome email with correct content', async () => {
  const user = {
    email: 'test@example.com',
    name: 'Test User'
  };

  await sendEmail.welcome(user);

  expect(emailProvider.send).toHaveBeenCalledWith({
    to: 'test@example.com',
    subject: 'Welcome!',
    body: expect.stringContaining('Test User')
  });
});
```

---

## Hands-On Practice

### Exercise 1: Debug a Broken Function

**Task:** Find and fix bugs

```text
Create a broken calculateShipping function that has 3 bugs:
1. Doesn't handle zero weight
2. Calculates wrong total for international shipping
3. Returns string instead of number

Then help me debug it step by step.
```

---

### Exercise 2: Write Tests for Existing Code

**Task:** Add test coverage

```text
I have an existing authentication module with no tests.
Create comprehensive unit tests for:
- login function
- register function
- validateToken function
- changePassword function

Aim for 100% coverage.
```

---

### Exercise 3: TDD New Feature

**Task:** Build feature test-first

```text
Using TDD, create a shopping cart module.

Step 1: Write tests for addItem, removeItem, getTotal, applyDiscount
Step 2: Implement minimal code to pass tests
Step 3: Refactor for better code quality
```

---

### Exercise 4: Debug Performance Issue

**Task:** Find and fix slow code

```text
Create a slow function that loads user data inefficiently.
Then help me:
1. Measure performance
2. Identify bottlenecks
3. Optimize the code
4. Verify improvement
```

---

## Module 8 Checklist

Before moving to Module 9, make sure you can:

- [ ] Read and understand error messages
- [ ] Use systematic debugging strategies
- [ ] Write unit tests for functions
- [ ] Create integration tests for APIs
- [ ] Practice test-driven development
- [ ] Debug common error scenarios
- [ ] Improve test coverage
- [ ] Use mocking for external dependencies
- [ ] Write acceptance tests before the change, and protect them with a deny rule
- [ ] Run `/verify` to see a change working in the real app

---

## Best Practices

### Debugging

- Read error messages carefully -- the answer is often right there
- Reproduce issues reliably before trying to fix them
- Use logging strategically
- Test your fixes thoroughly
- Document what caused the bug so you don't hit it again
- Add tests to prevent regressions

### Testing

- Write tests for new code as you go, not "later"
- Test edge cases and error paths, not just the happy path
- Keep tests simple and focused on one thing
- Use descriptive test names -- future you will thank you
- Mock external dependencies so tests stay fast and reliable
- Aim for good coverage, but don't obsess over hitting exactly 100%

---

## Common Questions (FAQ)

**Q: How much test coverage is enough?**
Aim for 80%+, but focus on critical paths. 100% coverage doesn't mean zero bugs - it just means every line ran at least once.

**Q: Should I test everything?**
Focus on business logic, edge cases, and error handling. Skip framework code and trivial getters/setters.

**Q: How do I debug intermittent bugs?**
Add heavy logging, work to reproduce it consistently, and check for race conditions. These are genuinely hard - fair warning.

**Q: What's the difference between unit and integration tests?**
Unit tests check functions in isolation. Integration tests check how the pieces work together. You want both.

**Q: Should I write tests for old code that has none?**
Add tests when you modify that code. Don't spend weeks retroactively testing things that already work fine.

---

## Pro Tips

1. **Read errors carefully** -- the answer is often in the message itself
2. **Add tests as you code** -- "later" is where testing goes to die
3. **Use TDD for complex logic** -- it saves time in the long run, even when it feels slower at first
4. **Debug systematically** -- changing things at random is not debugging
5. **Keep tests fast** -- a slow suite is a suite nobody runs
6. **Mock wisely** -- mock I/O and external services, not your business logic
7. **Test behavior, not implementation** -- good tests survive a refactor

---

> **Want to build your own debugging tools?** The Real Projects Pack includes a Bug Finder Assistant and Test Case Generator -- both powered by the techniques you just learned. It comes with the Advanced Modules in the [Complete Bundle](https://payhip.com/b/S8nU1).

Next up: Module 9 -- where you pull everything together and build a complete, real-world project from scratch.

---

<div align="center">

[← Previous Module](module-07-git-operations.md) · [🏠 Home](README.md) · [Next Module →](module-09-real-world-project.md)

</div>
