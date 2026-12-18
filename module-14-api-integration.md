<div align="center">

![Module 14](https://img.shields.io/badge/Module_14-a8502f?style=for-the-badge&labelColor=221c17)
![Time](https://img.shields.io/badge/⏱_45_min-3b3029?style=for-the-badge&labelColor=221c17)
![Difficulty](https://img.shields.io/badge/Advanced-a8502f?style=for-the-badge&labelColor=221c17)

# API Integration and Web Tasks

**Master working with external APIs and web resources**

[← Previous](module-13-languages-and-frameworks.md) · [🏠 Home](README.md) · [Next →](module-15-production-deployment.md)

</div>

---

## What You'll Learn

This module is about connecting your projects to the outside world. Use Claude Code's WebSearch and WebFetch tools to pull in documentation, then build real API integrations - auth, rate limiting, error handling, and production-ready client wrappers.

---

## Lesson 1: Using WebSearch for Development

### Finding Documentation

Point Claude Code at the web to find official docs for just about anything:

```text
Search for the latest Stripe API documentation
```

```text
Find the React official docs for hooks
```

```text
Search for Node.js Express middleware best practices
```

---

### Finding Solutions

Same move when you're stuck on a specific problem:

```text
Search for how to fix "CORS error in Express API"
```

```text
Find solutions for "JWT token expiration handling"
```

```text
Search for "preventing SQL injection in Node.js"
```

---

### Researching Libraries

```text
Search for the best npm packages for:
- Sending emails
- Generating PDFs
- Processing images
- Background job queues
```

---

## Lesson 2: Using WebFetch for API Documentation

### Fetching and Understanding Docs

WebFetch goes a step further - it actually pulls down a page and lets Claude Code reason about the contents. Incredibly useful for API docs.

```text
Fetch the documentation from https://docs.stripe.com/api/customers/create
and create a TypeScript function to create a customer
```

```text
Fetch https://api.github.com docs
and show me how to list repositories for a user
```

---

### Generating Code from Docs

Here's where it gets interesting. Have Claude Code read the docs and produce a full implementation in one shot:

```text
Fetch the SendGrid API documentation
and create a complete email service class with:
- Send email method
- Send template email method
- Proper error handling
- TypeScript types
```

---

## Lesson 3: Integrating REST APIs

### Simple API Integration

**Example: Weather API**

```text
Create a weather service that integrates with OpenWeatherMap API:
- Accept city name as input
- Call the weather API
- Parse and return temperature, conditions, humidity
- Handle API errors
- Cache results for 10 minutes
- Include TypeScript types
```

Claude Code will produce something like this:

```typescript
//weather.service.ts
import axios from 'axios';

interface WeatherData {
  temperature: number;
  conditions: string;
  humidity: number;
  city: string;
}

class WeatherService {
  private apiKey: string;
  private cache: Map<string, { data: WeatherData; expiry: number }>;

  constructor(apiKey: string) {
    this.apiKey = apiKey;
    this.cache = new Map();
  }

  async getWeather(city: string): Promise<WeatherData> {
    // Check cache first
    const cached = this.cache.get(city);
    if (cached && cached.expiry > Date.now()) {
      return cached.data;
    }

    try {
      const response = await axios.get(
        'https://api.openweathermap.org/data/2.5/weather',
        {
          params: {
            q: city,
            appid: this.apiKey,
            units: 'metric'
          }
        }
      );

      const data: WeatherData = {
        temperature: response.data.main.temp,
        conditions: response.data.weather[0].description,
        humidity: response.data.main.humidity,
        city: response.data.name
      };

      // Cache for 10 minutes
      this.cache.set(city, {
        data,
        expiry: Date.now() + 10 * 60 * 1000
      });

      return data;
    } catch (error) {
      if (axios.isAxiosError(error)) {
        if (error.response?.status === 404) {
          throw new Error(`City "${city}" not found`);
        }
        throw new Error(`Weather API error: ${error.message}`);
      }
      throw error;
    }
  }
}

export default WeatherService;
```

---

### Complex API Integration

```text
Create a GitHub API client with:
- OAuth authentication
- Methods for:
  * List user repositories
  * Get repository details
  * Create issue
  * List and create pull requests
- Pagination support
- Rate limit handling
- Comprehensive error handling
- Full TypeScript types
```

---

## Lesson 4: Authentication Methods

Authentication sounds simple until you're three hours deep in token-refresh logic. The good news: Claude Code handles the boilerplate well, so you can spend your attention on the parts that actually matter.

### API Key Authentication

The simplest approach - a key in a header:

```text
Create a SendGrid email client that:
- Uses API key from environment variable
- Has method to send email
- Has method to send with template
- Validates email addresses
- Handles SendGrid errors properly
```

---

### OAuth 2.0 Integration

OAuth is more involved. Multiple steps, and getting one wrong means silent failures that are a pain to debug.

```text
Implement GitHub OAuth flow:
1. Generate authorization URL
2. Handle callback with auth code
3. Exchange code for access token
4. Store token securely
5. Use token for API requests
6. Handle token refresh
```

Claude Code generates the complete OAuth flow with security best practices baked in.

---

### JWT Token Management

JWTs are everywhere in modern APIs. The tricky part isn't using them - it's managing their lifecycle properly.

```text
Create an API client for our internal service that:
- Logs in to get JWT token
- Stores token securely (not in plain text)
- Includes token in all authenticated requests
- Handles token expiration
- Refreshes token automatically
- Logs out and clears tokens
```

---

## Lesson 5: Rate Limiting

### Implementing Client-Side Rate Limiting

This matters more than it sounds. Hit a rate limit in production and the whole integration falls over. Build the limiter up front.

```text
Create a rate limiter class that:
- Limits API calls to X per second
- Queues requests when limit is reached
- Processes queue automatically
- Has exponential backoff for retries
- Respects API rate limit headers
- Logs when hitting limits
```

Here's what a solid implementation looks like:

```typescript
class APIRateLimiter {
  private queue: Array<() => Promise<any>> = [];
  private processing = false;
  private requestsPerSecond: number;
  private lastRequestTime: number = 0;

  constructor(requestsPerSecond: number) {
    this.requestsPerSecond = requestsPerSecond;
  }

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push(async () => {
        try {
          const result = await fn();
          resolve(result);
        } catch (error) {
          reject(error);
        }
      });

      if (!this.processing) {
        this.processQueue();
      }
    });
  }

  private async processQueue() {
    this.processing = true;

    while (this.queue.length > 0) {
      const now = Date.now();
      const timeSinceLastRequest = now - this.lastRequestTime;
      const minInterval = 1000 / this.requestsPerSecond;

      if (timeSinceLastRequest < minInterval) {
        await this.sleep(minInterval - timeSinceLastRequest);
      }

      const request = this.queue.shift();
      if (request) {
        this.lastRequestTime = Date.now();
        await request();
      }
    }

    this.processing = false;
  }

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

---

## Lesson 6: Error Handling

### Robust API Error Handling

Fair warning: skip error handling on API calls and you'll regret it the first time a third-party service goes down. And they all go down eventually.

```text
Create comprehensive error handling for API calls that:
- Distinguishes between error types:
  * Network errors (no connection)
  * 4xx client errors (bad request, unauthorized, etc.)
  * 5xx server errors (temporary issues)
  * Timeout errors
- Retries appropriate errors (5xx, timeouts)
- Doesn't retry client errors (4xx)
- Uses exponential backoff for retries
- Logs all errors with context
- Returns user-friendly error messages
```

---

### Retry Logic with Exponential Backoff

The key insight: retry server errors and network failures, never retry client errors. A 400 Bad Request won't magically start working on the second try.

```typescript
async function fetchWithRetry<T>(
  url: string,
  options: RequestInit = {},
  maxRetries: number = 3
): Promise<T> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);

      // Don't retry client errors
      if (response.status >= 400 && response.status < 500) {
        const error = await response.text();
        throw new Error(`Client error ${response.status}: ${error}`);
      }

      // Retry server errors
      if (response.status >= 500) {
        if (attempt === maxRetries - 1) {
          throw new Error(`Server error ${response.status} after ${maxRetries} attempts`);
        }
        // Wait before retrying (exponential backoff)
        await sleep(Math.pow(2, attempt) * 1000);
        continue;
      }

      // Success
      return await response.json();

    } catch (error) {
      if (attempt === maxRetries - 1) {
        throw error;
      }
      // Network error - retry with backoff
      await sleep(Math.pow(2, attempt) * 1000);
    }
  }

  throw new Error('Max retries exceeded');
}

function sleep(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

---

## Lesson 7: Building Complete API Wrappers

### Production-Ready API Client

This is where it all comes together. A real API wrapper needs every piece - auth, retries, rate limiting, types, tests. Getting the infrastructure right up front saves enormous pain later.

```text
Build a complete Stripe API wrapper with:

Core Features:
- Customer management (create, get, update, delete)
- Payment processing
- Subscription handling
- Webhook verification

Infrastructure:
- TypeScript types for all endpoints
- Proper error handling with custom error classes
- Retry logic for transient failures
- Rate limiting
- Request/response logging
- Idempotency keys for safe retries
- Comprehensive tests with mocked responses

Security:
- API key from environment
- Input validation
- Webhook signature verification
```

---

## Lesson 8: Claude + Other Models

### The Right Model for the Right Call

Every API in this module so far has been a *service* - weather, GitHub, Stripe. But models are APIs too, and some of the most useful ones aren't trying to be Claude at all.

Here's the idea. Claude is great at reasoning and writing code. But plenty of decisions in a system are small and bounded: "is this command safe?", "is this ticket a bug or a feature?", "does this question even need the big model?" For those you want an answer that's **fast, cheap, and shaped exactly the same every time** - not a paragraph you have to parse.

That's a job for a **decision model**. A new example is **Jev** from TypeSafe AI (early access since September 2026): instead of writing text, it takes the situation plus a list of options *you* define, and returns one of your options with a probability. It can't write code, and it can't explain itself - that's not its seat. It just makes the call.

### Three Seats for Another Model

Any model with an HTTP API can sit beside Claude Code in one of three places:

| Seat | When it runs | Example |
|------|-------------|---------|
| **A hook** (Module 12) | Automatically, on every event | Classify every shell command as safe / review / block before it runs |
| **An MCP tool** (Module 11) | When Claude decides to call it | Give Claude a `classify_issue` tool that returns consistent labels |
| **Your app's code** | At runtime in your product | Route customer messages so only the hard ones reach Claude |

The rule that ties it together: **don't swap the brain, add specialists.** Claude stays the engineer. Other models take the narrow, repetitive calls it's overqualified for.

A quick taste - here's what asking a decision model a question looks like. Notice you define every allowed answer up front:

```json
{
  "model": "jev-latest",
  "state": { "command": "git push origin main" },
  "questions": {
    "risk": {
      "type": "choice",
      "instructions": "How risky is this shell command?",
      "criteria": {
        "safe": "Read-only or routine",
        "review": "Changes state or is hard to undo",
        "block": "Destructive or exfiltrating"
      }
    }
  }
}
```

The answer comes back as one of `safe`, `review`, or `block` - never a sentence.

> **Go deeper:** Advanced Module 28 builds all three seats for real: a tested safety gate that runs inside a Claude Code hook (and never grants more permission than you'd give it), a decision model wrapped as an MCP server, a router in front of Claude, model lockdown with managed settings, and how to measure a gate with a proper eval instead of trusting it. It's in the [Complete Bundle](https://payhip.com/b/S8nU1).

---

## Hands-On Practice

### Exercise 1: Weather CLI App

Build a weather command-line tool:

```text
Create a CLI weather app that:
1. Takes city name as argument
2. Calls OpenWeatherMap API
3. Displays current weather nicely
4. Shows 5-day forecast
5. Caches responses
6. Handles errors gracefully
7. Has colorful output

Example usage:
node weather.js "San Francisco"
```

---

### Exercise 2: GitHub CLI Tool

Build a GitHub client:

```text
Create a GitHub CLI tool that:
- Authenticates with personal access token
- Lists your repositories
- Shows open issues for a repo
- Creates new issues
- Lists pull requests
- Creates pull requests
- All with proper error handling and nice formatting
```

---

### Exercise 3: Multi-API Dashboard

A step up - you're combining several APIs into one service, and each can fail on its own. That's the real challenge.

```text
Build a daily digest service that fetches:
- Weather from OpenWeatherMap
- Top news from NewsAPI
- Stock prices from Alpha Vantage
- Your GitHub activity from GitHub API

Combines all into a daily brief
Handles failure of individual APIs gracefully
Caches each appropriately
Sends as email or displays in terminal
```

---

## Module 14 Checklist

Before moving to Module 15, make sure you can:

- [ ] Use WebSearch to find documentation
- [ ] Use WebFetch to get API docs
- [ ] Integrate REST APIs
- [ ] Handle different authentication methods
- [ ] Implement rate limiting
- [ ] Handle API errors with retry logic
- [ ] Build complete API wrappers
- [ ] Test API integrations properly
- [ ] Know when a decision model beats Claude for a call, and the three seats it can take

---

## Best Practices

**API Integration:**
- Use environment variables for API keys
- Implement proper error handling
- Add retry logic for transient failures
- Cache when appropriate
- Respect rate limits
- Log API interactions
- Validate all inputs
- Use TypeScript for type safety
- Encode API patterns in a CLAUDE.md or rules file so Claude Code generates consistent client code

**Security:**
- Never commit API keys
- Use HTTPS only
- Validate API responses
- Sanitize before using data
- Handle tokens securely

**Testing:**
- Mock API responses in tests
- Test error scenarios
- Test rate limiting
- Test authentication flows

---

## Common Mistakes to Avoid

- Hardcoding API keys -- use environment variables, always
- Skipping error handling (it will bite you)
- Ignoring rate limits until you get blocked
- Not using TypeScript types for API responses
- Exposing sensitive data in logs
- Not caching expensive requests
- Blindly trusting API responses without validation

---

## Pro Tip: API Integration Rules

Building multiple API integrations? Create a rules file to keep them consistent:

Save it as `.claude/rules/api-integration.md`. The frontmatter has to be the very first thing in the file:

```markdown
---
paths: ["src/services/**/*.ts", "src/api/**/*.ts"]
---

- All API clients use axios with interceptors
- Environment variables for all API keys (never hardcoded)
- Retry with exponential backoff on 5xx errors
- Cache GET responses with configurable TTL
- TypeScript interfaces for all request/response types
```

Once it's in place, every API integration Claude Code builds follows the same patterns automatically.

---

Next up: Module 15 -- deploying your applications to production. You've built the thing; now it's time to ship it.

---

> **Build it for real.** The Real Projects Pack includes an API Client Builder that auto-generates type-safe clients from OpenAPI specs -- a hands-on way to apply everything from this module. It comes with the Advanced Modules in the [Complete Bundle](https://payhip.com/b/S8nU1).

*Module 14 Complete*

---

<div align="center">

[← Previous Module](module-13-languages-and-frameworks.md) · [🏠 Home](README.md) · [Next Module →](module-15-production-deployment.md)

</div>
