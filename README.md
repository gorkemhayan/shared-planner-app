![Shared Planner](images/cover.jpg)

# Shared Planner App

A phone app for tasks, money and messages. Two people have used it every day since November 2026.

> The code is private because the app holds personal data. This page explains how it works and what I learned building it.
> The image shows the interface redrawn in English with made-up data.

## The problem

Two people needed one place for tasks, spending and messages, with reminders that reach the right person even when the app is closed.

## What it does

- **Tasks:** shared or personal, with subtasks and repeats (every few days, weekly, monthly)
- **Reminders:** a push notification shortly before a task starts, and another one if it was missed
- **Money:** income and expenses by month, debts, subscriptions and a savings goal, with a reminder before something is due
- **Messages and notes:** kept in the same app as the tasks
- **AI chat:** answers simple messages and passes important ones to a person

## How it works

```
phone (installed web app)
      │  HTTPS
      ▼
Cloudflare Worker ──► Durable Object with SQLite (one place for all data)
      │
      ├─► job every minute ──► finds due and missed tasks ──► push notification
      └─► AI chat ──► urgent? ──► yes: fixed reply + notification to a person
                         └─────► no: Claude, then Workers AI models if it fails
```

- **One database, one writer.** All data goes through a single Durable Object, so two phones can't overwrite each other halfway through a change.
- **Reminders run on the server.** They arrive even when the app is closed.
- **Time zones are stored per task.** A reminder set in one country still arrives at the right time in another.
- **Push is written from scratch.** The Worker encrypts and signs each Web Push message with the Web Crypto API, without a library.

## Safety

- Passwords are stored as salted hashes, and login attempts are limited
- The session cookie can't be read by page scripts
- Urgent messages never wait for the AI. A keyword check catches them first and notifies a person

## What can go wrong, and how the app handles it

- **One reminder fails.** Routine, debt, subscription and monthly reminders run separately, so an error in one doesn't block the rest.
- **An AI model doesn't answer.** The chat tries the next model.
- **The AI chat repeats itself.** Keyword rules send a fixed text before the model is called, so a new question can get an old answer. **Not fixed yet.** The likely fix is to keep the rules for urgent messages only and let the model answer the rest.

## Known limits

- Made for two people. There is no sign-up or admin page.
- No automated tests yet. I find problems through daily use.
- It needs an internet connection.

## Built with

JavaScript, Cloudflare Workers, Durable Objects, SQLite, Web Push, Claude API, Workers AI
