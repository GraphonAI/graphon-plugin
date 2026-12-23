# Next.js

## A search route

```ts
// app/api/search/route.ts
import { NextResponse } from 'next/server';
import { BUCKET_ID, graphon, tenantPrefix } from '@/lib/graphon-search';
import { requireUser } from '@/lib/auth';

type Segment = {
  type: 'text' | 'document' | 'image' | 'video' | 'audio';
  key: string;
  versionId: string;
  startPage?: number;
  endPage?: number;
  startChar?: number;
  endChar?: number;
  startSeconds?: number;
  endSeconds?: number;
};
type SearchResponse = {
  results: { key: string; versionId: string | null; score: number; matchedSegments: Segment[] }[];
  nextCursor: string | null;
  warnings: { code: string; message: string }[];
};

export async function POST(request: Request) {
  const user = await requireUser();
  const { query, cursor } = (await request.json()) as { query: string; cursor?: string };
  const body = await graphon<SearchResponse>('search', {
    target: BUCKET_ID,
    query,
    mode: 'hybrid',
    limit: 10,
    // Without paths, Graphon searches the whole bucket.
    paths: { include: [tenantPrefix(user)] },
    ...(cursor ? { cursor } : {}),
  });
  return NextResponse.json({
    results: body.results,
    nextCursor: body.nextCursor,
    warnings: body.warnings,
  });
}
```

## An answer route with citations

```ts
// app/api/ask/route.ts
import { NextResponse } from 'next/server';
import { BUCKET_ID, graphon, tenantPrefix } from '@/lib/graphon-search';
import { requireUser } from '@/lib/auth';

type Segment = {
  type: 'text' | 'document' | 'image' | 'video' | 'audio';
  key: string;
  versionId: string;
  startPage?: number;
  endPage?: number;
  startChar?: number;
  endChar?: number;
  startSeconds?: number;
  endSeconds?: number;
};
type Turn = { role: 'user' | 'assistant'; content: string };
type AnswerResponse = {
  answer: string | null;
  sources: { ref: string; key: string; cited: boolean; segment: Segment | null }[];
  warnings: { code: string; message: string }[];
};

export async function POST(request: Request) {
  const user = await requireUser();
  const { query, history } = (await request.json()) as { query: string; history: Turn[] };
  const body = await graphon<AnswerResponse>('answer', {
    target: BUCKET_ID,
    query,
    // The answer reads the files before this route sees it. Scope it here.
    paths: { include: [tenantPrefix(user)] },
    // Oldest first, at most 32 turns. Graphon stores none of them.
    history: history.slice(-32),
  });
  return NextResponse.json({
    answer: body.answer,
    sources: body.sources.filter((source) => source.cited),
    warnings: body.warnings,
  });
}
```

Render each `[[SRC:0001]]` marker in `answer` as a link to the source whose
`ref` is `SRC:0001`:

```tsx
const CITATION = /\[\[(SRC:\d{4})\]\]/g;

export function Answer({ answer, sources }: { answer: string; sources: Source[] }) {
  const parts = answer.split(CITATION);
  return (
    <p>
      {parts.map((part, index) =>
        index % 2 === 1 ? <Citation key={index} source={byRef(sources, part)} /> : part
      )}
    </p>
  );
}
```

## Stream a run

```ts
// app/api/research/[id]/events/route.ts
export async function GET(_: Request, { params }: { params: { id: string } }) {
  const user = await requireUser();
  // The key reads every run in the workspace. Stream only a run that this
  // user started, from the run ids the app stored when it started each run.
  await requireOwnRun(user, params.id);
  const upstream = await fetch(`${BASE}/research/${params.id}/events`, {
    headers: {
      authorization: `Bearer ${process.env.GRAPHON_API_KEY!}`,
      accept: 'text/event-stream',
      'last-event-id': '1',
    },
  });
  // The stream closes when the run ends. Pass it to the browser as it comes.
  return new Response(upstream.body, {
    headers: { 'content-type': 'text/event-stream', 'cache-control': 'no-store' },
  });
}
```

The browser reads it with `EventSource`. A `run.progress` event carries
`stage` and `label`. Show `label`, and do not branch on `stage`. A
`run.succeeded` event carries the finished run with its answer and sources.
