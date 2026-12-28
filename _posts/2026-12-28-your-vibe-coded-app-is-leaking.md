---
author: lpsandaruwan
categories: [Posts, AI Assisted coding, Software Engineering]
date: 2026-12-28
img: /assets/images/content/posts/vibe-security/thumbnail.png
tags: [posts, ai, vibe coding, claude code, security]
title: "Your Vibe-Coded App Is Leaking: Six Leaks and How to Plug Them"
dek: "The boring security mistakes AI leaves behind, how to fix each one, and how to make your AI catch them."
redirect_from:
  - /posts/your-vibe-coded-app-is-leaking/
---

I cancelled somebody else's booking with one request. I wasn't logged in, and I wasn't hacking anything. It was my own demo booking API, but your vibe-coded app probably has the same problem.

People got scared by the news that AI broke encryption. For most of us, that's not the thing to worry about. The boring stuff is. AI builds the feature you ask for. It doesn't build the lock unless you ask.

This is the written version of my video. If you'd rather watch it, here it is:

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin: 24px 0;">
  <iframe src="https://www.youtube.com/embed/yazZJIEUXO8" title="Your Vibe-Coded App Is Leaking" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

It builds on [Steroids for Your Vibe Coding](/writing/steroids-for-your-vibe-coding/), but you can follow it on its own. I explain it with Claude, but these leaks happen with any coding agent. The code is in the demo repo, on the [security-demo branch](https://github.com/softiva/demo-booking-api/tree/security-demo).

## The six leaks

| Leak | What goes wrong | The fix |
|---|---|---|
| Secrets in your code | Keys end up in the frontend or in Git | Keys stay on the server |
| No auth | Anyone can call the endpoint | Protect every endpoint |
| Broken access control | A logged-in user reaches other people's data | Check ownership every time |
| Trusting the client | The browser decides the price or the role | The server decides |
| Unvalidated input | Anything goes into the app | Validate everything |
| Open database | The data is reachable from the internet | Only your server talks to it |

## 1. Secrets in your code

You ask the AI to connect a payment API or an AI API, and it pastes the key right into the code. Sometimes into the frontend, where anyone can open the browser tools and copy it. Sometimes the `.env` file goes into Git, and the repo is public. Bots scan public repos for keys all the time.

Keys live on the server, never in the frontend. Put `.env` in `.gitignore`, and commit a `.env.example` with empty values instead. If a key ever leaked, rotate it right away. Deleting the commit is not enough, because copies of it may already be out there.

For a real app in production, use a secret manager, like the one your cloud gives you. You can control and log who reads each key, and rotate it in one place.

## 2. No auth

The endpoint works for anyone, logged in or not. That's exactly how I cancelled that booking.

Every endpoint has to know who is calling. In NestJS, that's a guard on the controller:

```ts
@Controller('bookings')
@UseGuards(AuthGuard)
export class BookingsController {
  // ...
}
```

Flip the default: protect everything, then open only what really has to be public, like the login page. The guard in the demo uses two fixed test tokens. A real app verifies a session or a JWT.

## 3. Broken access control

This one is sneakier. Now we have login. But I'm logged in as me, I change the booking ID in the request to yours, and it still works. Logged in is not the same as allowed.

Check ownership on the server, every time:

```ts
findOne(id: string, userId: string): Booking {
  const booking = this.bookings.get(id);
  // Missing or not yours: same answer, so nobody can find out which ids exist.
  if (!booking || booking.userId !== userId) {
    throw new ForbiddenException();
  }
  return booking;
}
```

401 means we don't know who you are. 403 means we know who you are, but you're not allowed. Some teams return 404 instead, so nobody can guess whether a record exists.

## 4. Trusting the client

The AI hides the admin button in the UI and calls it done. Or the browser sends the price of the order. But anyone can skip your UI and send requests straight to your API with curl or Postman.

Never take the price, the role or "is admin" from the request. Look them up on the server:

```ts
const slotType = dto.slotType ?? 'standard';
const booking: Booking = {
  // ...
  slotType,
  price: PRICES[slotType],
};
```

The UI is just a suggestion. The server is the law. Otherwise someone has a very happy path of their own and pays $1 for everything.

## 5. Unvalidated input

Whatever comes in goes straight to the database: wrong types, huge payloads, extra fields you never expected, or text that turns into a database query.

Validate every input with a DTO, reject fields you didn't define, limit the request size, and always use your ORM or parameterized queries.

```ts
app.useBodyParser('json', { limit: '10kb' });
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
    exceptionFactory: () => new BadRequestException('Invalid request payload'),
  }),
);
```

Keep error messages generic too. "Property price should not exist" tells a guesser which fields you know about. Log the details on the server, and send the client "Invalid request payload".

## 6. An open database

The database is open to the whole internet, or the file storage is public. Or you use something like Supabase or Firebase, and the rules that say who can read which rows are turned off. Then anyone with your public key can read everything.

Only your server should talk to the database. Keep storage private, with short-lived links when someone needs a file. If clients do talk to Supabase or Firebase directly, turn on those rules and write them carefully. And give your app's database user only the access it needs.

Even locally, don't expose the port more than needed:

```yaml
ports:
  - "127.0.0.1:5432:5432"
```

## Make your AI catch them

Fixing these by hand in every project doesn't scale. So take the four pieces from the last post and point them at security.

**Guidelines.** A short security section in `CLAUDE.md` or `AGENTS.md`:

```markdown
## Security
- No secrets in code. Locally they live in .env, which is never committed; in production they come from a secret manager
- Every endpoint needs auth, unless it is listed here as public
- Always check the caller owns the data before reading or changing it (return 403 if not)
- The server decides price, role and permissions; never trust them from the request
- Validate every input with a DTO; reject unknown fields
```

**A skill.** The six leaks as a checklist, in `.claude/skills/security-review/SKILL.md`, so the AI goes through all six when you ask for a security check.

**A sub-agent.** A security reviewer with read-only tools, which looks at your changes with fresh eyes:

```markdown
---
name: security-reviewer
description: Reviews a diff for security problems using the security-review checklist. Use before committing changes to auth, data access or config.
tools: Read, Grep, Glob
---
You are a security reviewer. Read the diff, the project guidelines and the security-review skill.
Report only real problems, ordered by severity, each with file, line and a one-line fix.
Do not edit files.
```

**A hook.** This one isn't a request. A pre-commit hook scans for secrets with [gitleaks](https://github.com/gitleaks/gitleaks), in `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```

Then once on your machine:

```bash
brew install pre-commit
pre-commit install
```

Guidelines and skills are requests the AI can still miss. The hook runs on every commit, unless someone skips it on purpose. Use it for the rules that must never break.

## One honest note

This isn't a full security course. Security is a big field. If your app handles money or personal data, get a proper security review, and read the [OWASP Top 10](https://owasp.org/www-project-top-ten/). But these six leaks are the ones I see again and again in vibe-coded apps.

AI didn't break encryption. It's the boring stuff that gets you.

Watch the video: [Your Vibe-Coded App Is Leaking on YouTube](https://youtu.be/yazZJIEUXO8)

Get the demo code: [softiva/demo-booking-api, security-demo branch](https://github.com/softiva/demo-booking-api/tree/security-demo)
