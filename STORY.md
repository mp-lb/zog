# Zog 🐸

## Why it exists

In my projects, Zod schemas are the source of truth for data, and MongoDB is a natural home for it: records are already documents. But using the MongoDB driver directly from Zod-first code is almost right, and the same rough edges come back in every collection. Domain records use `id` while MongoDB uses `_id`, a missing `_id` quietly becomes an ObjectId, stored data needs parsing on every read, and old documents need cleaning up somewhere.

I didn't want an ORM, with its entity classes, decorators and second schema language. Zog is the small layer I kept rewriting, made reusable: it makes the storage boundary hard to get wrong, then gets out of the way.

## What it does

- Parses every write and every read through your Zod schema
- Maps your `id` to MongoDB's `_id` and back, so ids stay strings
- Normalizes legacy documents in one predictable place
- Keeps index declarations next to the model, with ensure, diff and sync
- Leaves the raw MongoDB collection in reach for everything else

## Where it's at

Published on npm as `@mp-lb/zog`, with docs at zog.mp-lb.dev. The longer reasoning, including how it compares with Mongoose, MikroORM and Prisma, is in the repo's `docs/why-zog.md`.
