# FastAPI

## The client

```python
# graphon_search.py. Only the key is a secret.
import os
import httpx

WORKSPACE_ID = "<workspace id>"
BASE = f"https://api.graphon.ai/v1/workspaces/{WORKSPACE_ID}"
BUCKET_ID = os.environ["GRAPHON_BUCKET_ID"]


def path_text(text: str) -> str:
    """Text from your own data for a paths entry. An entry reads a backslash
    as an escape and * as a prefix mark, so each one gets a backslash."""
    return text.replace("\\", "\\\\").replace("*", "\\*")


def tenant_prefix(user) -> str:
    """The paths entry of the user's tenant folder. Build it from the user,
    never the request."""
    return f"orgs/{path_text(user.org_id)}/"

client = httpx.AsyncClient(
    base_url=BASE,
    headers={"authorization": f"Bearer {os.environ['GRAPHON_API_KEY']}"},
    timeout=140.0,
)


async def call(route: str, body: dict) -> dict:
    response = await client.post(f"/{route}", json=body)
    response.raise_for_status()
    return response.json()
```

The answer route usually takes seconds. It returns an answer or an error
within about 2 minutes, so the HTTP timeout must be longer than the default.

## Search and answer endpoints

```python
from fastapi import APIRouter, Depends

from .auth import current_user
from .graphon_search import BUCKET_ID, call, tenant_prefix

router = APIRouter()


@router.post("/search")
async def search(query: str, cursor: str | None = None, user=Depends(current_user)):
    body = await call(
        "search",
        {
            "target": BUCKET_ID,
            "query": query,
            "mode": "hybrid",
            "limit": 10,
            # Without paths, Graphon searches the whole bucket.
            "paths": {"include": [tenant_prefix(user)]},
        }
        | ({"cursor": cursor} if cursor else {}),
    )
    return {"results": body["results"], "nextCursor": body["nextCursor"]}


@router.post("/ask")
async def ask(question: str, history: list[dict], user=Depends(current_user)):
    body = await call(
        "answer",
        {
            "target": BUCKET_ID,
            "query": question,
            # Oldest first, at most 32 turns. Graphon stores none of them.
            "history": history[-32:],
            # The answer reads the files before this route sees it. Scope it here.
            "paths": {"include": [tenant_prefix(user)]},
        },
    )
    return {
        "answer": body["answer"],
        "sources": [s for s in body["sources"] if s["cited"]],
        "warnings": body["warnings"],
    }
```

## Research

```python
@router.post("/research")
async def start_research(question: str, user=Depends(current_user)):
    body = await call(
        "research",
        {"target": BUCKET_ID, "query": question, "paths": {"include": [tenant_prefix(user)]}},
    )
    run_id = body["research"]["id"]
    # The key reads every run in the workspace. Keep each run's owner.
    await save_run_owner(run_id, user.id)
    return {"researchId": run_id}
```

Then read `GET /research/<id>/events` as a server-sent event stream and send
each progress event to the browser. Read `GET /research/<id>` when a browser
rejoins. The run stays readable until its `expiresAt`. Read that field; do
not assume a number. Before you stream or read a run, check that it belongs
to the signed-in user.

## Warnings are not errors

`answer` can return `null` with the warning `index_empty` or `index_failed`.
Show the warning. Do not raise an HTTP error, and do not show an empty answer.
