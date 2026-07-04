<div align="center">

# mpep.io

**The USPTO Manual of Patent Examining Procedure as structured, citable data — built for LLMs and agents.**

[Website](https://mpep.io) · [API Docs](https://api.mpep.io/docs) · [Get a free API key](https://mpep.io/keys)

</div>

---

The [MPEP](https://www.uspto.gov/web/offices/pac/mpep/) is the ~3,000-page manual that governs how U.S. patent applications are examined. It's authoritative, it's dense, and — as a wall of HTML — it's nearly impossible for an agent to cite reliably.

**mpep.io turns it into an API.** Every one of the 736 sections, the statutes and regulations it rests on (35 U.S.C., 37 CFR), and 1,728 cited cases with AI-extracted holdings and full opinions — all pinned to a single hash-verified revision (Ninth Edition, R-01.2024) so what you cite today resolves the same way tomorrow.

Ask a question, resolve a citation, walk the reverse-citation graph, or pull the full text of a section or opinion — over REST or a hosted MCP server, grounded and quotable.

## Start here

```bash
pip install mpep          # or: npm install @mpep/client
```

```python
from mpep import Client
mpep = Client()  # reads MPEP_API_KEY

mpep.search("motivation to combine")
mpep.resolve_citation("35 U.S.C. 103")   # → full statute text
mpep.resolve_citation("KSR")             # → the holding
mpep.what_cites("KSR")                   # → every section that relies on it
```

Or wire the MPEP straight into your agent as an MCP server:

```bash
claude mcp add mpep --transport http https://api.mpep.io/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

**[Grab a free key →](https://mpep.io/keys)** — email-verified, no card, ready in a minute.

## Repositories

| Repo | What it is |
| --- | --- |
| **[mpep](https://github.com/mpep-io/mpep)** | Client kit — zero-dependency Python & TypeScript SDKs, MCP configs for every major client, function-calling tool schemas, the OpenAPI spec, and runnable examples. MIT. |

## What's open, what's not

The client code in these repos is **MIT-licensed** — copy it, fork it, ship it. The mpep.io **API and its structured corpus** are a hosted service governed separately ([terms](https://mpep.io/terms)). The free tier is generous and self-serve; metered and internal tiers are available for production workloads.

---

<div align="center">
<sub>mpep.io is independent and not affiliated with or endorsed by the USPTO. Built by <a href="https://patentreply.ai">Patent Agentic LLC</a>.</sub>
</div>
