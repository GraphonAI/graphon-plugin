# Express

## Search and answer routes

```ts
import express from 'express';
import { BUCKET_ID, graphon, tenantPrefix } from './graphon-search';

export const router = express.Router();

router.post('/search', requireUser, async (req, res) => {
  const body = await graphon('search', {
    target: BUCKET_ID,
    query: req.body.query,
    mode: 'hybrid',
    limit: 10,
    // Without paths, Graphon searches the whole bucket.
    paths: { include: [tenantPrefix(req.user)] },
    ...(req.body.cursor ? { cursor: req.body.cursor } : {}),
  });
  res.json({ results: body.results, nextCursor: body.nextCursor });
});

router.post('/ask', requireUser, async (req, res) => {
  // Only a conversation of this user. Another user's turns would leak into
  // the answer.
  const turns = await conversations.turns(req.user.id, req.body.conversationId);
  const body = await graphon('answer', {
    target: BUCKET_ID,
    query: req.body.question,
    // The answer reads the files before this route sees it. Scope it here.
    paths: { include: [tenantPrefix(req.user)] },
    // Oldest first, at most 32 turns. Graphon stores none of them.
    history: turns.slice(-32),
  });
  await conversations.append(req.body.conversationId, [
    { role: 'user', content: req.body.question },
    { role: 'assistant', content: body.answer ?? '' },
  ]);
  res.json({ answer: body.answer, sources: body.sources, warnings: body.warnings });
});
```

## Never take the scope from the browser

`target` and `paths` come from the server's configuration or from the
signed-in user's record. A bucket id or a prefix in the request body lets one
user read another tenant's files.

## Open a result

A search result holds a key and a version, not a URL. Ask the storage API for
a download URL when the user opens the result, and check that the key belongs
to that user first. A signed URL expires, so sign it per click and never store
it.
