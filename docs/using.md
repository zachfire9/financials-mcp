# Using financials-mcp

How to connect an AI agent or MCP client to this server and use its tools well. If you're an agent asked to set up or use this repo, start here. To change the code, read [AGENTS.md](../AGENTS.md) instead.

financials-mcp is an [MCP](https://modelcontextprotocol.io) server with five read-only tools that run retirement projections through [financials-api](https://github.com/zachfire9/financials-api) and return compact summaries. The plan is sent with every call, and nothing is stored.

## Connect

Pick one way in. Each needs a running financials-api. Values in `<angle brackets>` are placeholders: get them from the owner, and never write them into this repo.

| Where the server runs | Client gets | Needs |
|---|---|---|
| **Deployed on AWS** (any device) | `https://<api-id>.execute-api.<region>.amazonaws.com/mcp` | The bearer token |
| **Local HTTP** (`financials-mcp serve --http`) | `http://127.0.0.1:8787/mcp` | The bearer token, and the server running |
| **Local stdio** (`financials-mcp serve`) | The binary; the client starts it | A built binary and `FINANCIALS_API_URL` |

The deployed server already knows financials-api's URL and access token. Clients only need the MCP URL and the bearer token. For local setups, see [README: Connect an MCP client](../README.md#connect-an-mcp-client).

### Deployed

**Claude Code:**

```powershell
claude mcp add --scope user --transport http financials-aws <mcp-url> --header "Authorization: Bearer <token>"
claude mcp list   # financials-aws ... ✓ Connected
```

Use `--scope user` (stored in your own `~/.claude.json`) or `local`. Never `--scope project`: it writes the token to `.mcp.json` in the repo.

**Claude (web, desktop, mobile):**
1. Go to Settings → Connectors → Add custom connector.
2. Enter the name `financials` and the URL `<mcp-url>`.
3. Choose **No sign-in**.
4. Under **Request headers**, set `Authorization` to `Bearer <token>`.

Request headers for custom connectors are in beta. If the section isn't there, use Claude Code.

**Any other MCP client:**
- **Transport:** Streamable HTTP, in stateless mode. There are no sessions, and each request stands alone.
- **Method and headers:** send `POST <mcp-url>` with:
  - `Authorization: Bearer <token>`
  - `Content-Type: application/json`
  - `Accept: application/json, text/event-stream`
- **Responses:** plain JSON, not a stream.
- **Other methods:** `GET` and `DELETE` get `405`, since there's no stream or session to open or close.

### Check the connection

The server works without `initialize` first, because it's stateless:

```powershell
$body = '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
(Invoke-RestMethod -Method Post <mcp-url> -Headers @{ Authorization = "Bearer <token>"; Accept = "application/json, text/event-stream" } -ContentType "application/json" -Body $body).result.tools.name
```

It should print the five tool names. Without the header, the same request gets `401`.

## Plans

Every tool takes a **plan**: the financials-api `POST /projections` request body. [`tests/fixtures/plan-basic.json`](../tests/fixtures/plan-basic.json) is a small made-up example, and [`plan-household.json`](../tests/fixtures/plan-household.json) is a fuller one, with people, expenses and a mortgage.

A **financials-ui export file** is accepted as that plan too. Pass the file as-is. It is an envelope:

```json
{
  "schemaVersion": 2,
  "exportedAt": "2026-03-01T15:04:05Z",
  "plan": {},
  "ui": {}
}
```

`schemaVersion` must be 2. `plan` is the request body, and it is what gets projected. `exportedAt` and `ui` are ignored. Any other `schemaVersion` is a `plan_shape` error naming that field. [`tests/fixtures/plan-export.json`](../tests/fixtures/plan-export.json) is a made-up export of the basic plan. A bare plan, with no envelope, still works unchanged. The same two shapes work with `financials-mcp project <file>`.

- **Money is integer cents** (`6000000` is $60,000). **Rates are integer basis points** (`700` is 7%). Results come back in whole dollars.
- **Timeline:** `savingYears` and `drawdownYears`, or per person under `people` (each with their own retirement), counting years from now.
- **Items:** accounts with a balance, return, contributions and, optionally, a `withdrawalPriority`.
- **Spending:** an `annualWithdrawalCents` or itemized `expenses`.

The user supplies the plan, usually as a JSON file they attach or paste (a bare plan or a UI export). Use it as given, change it only through [overrides](tools.md#overrides), and don't save it anywhere. A mistake in the plan comes back as an error naming the field at fault. Unknown fields inside `plan` are rejected.

## Choose a tool

| The user asks | Call |
|---|---|
| "Does our money last?" or "What if we retire two years earlier?" (one case) | `run_projection`, with optional overrides |
| "Compare retiring later against spending less" (several cases) | `compare_scenarios`: up to 12 named scenarios, each a list of overrides |
| "How much later would we need to retire?" or "At what spending does it break?" | `sweep`: one input across up to 25 ascending values, with the breakpoints |
| "What's the most we can spend and keep $200k?" | `find_max_spending`: a search, not a guess |
| "Which account should we draw from first?" | `withdrawal_order_options`: up to 13 orders, ranked |

Prefer one batch call (`compare_scenarios`, `sweep`) to many `run_projection` calls. [docs/tools.md](tools.md) has every input, override and result field. [docs/architecture.md](architecture.md#an-example-conversation) has an example conversation.

## Answer well

The server sends these rules to the model when it connects ([`src/guidance.rs`](../src/guidance.rs)). They apply to any agent using it:

- **Every number comes from a tool.** Never estimate, interpolate or do the projection math yourself.
- **Ask what the user is optimizing for** (retiring earliest, spending most, a bigger buffer, leaving money behind), then **present trade-offs**, not one "best" plan. This isn't financial advice.
- **State the assumptions every time:**
  - a fixed return every year, so no downturns and no sequence-of-returns risk
  - no taxes
  - no Social Security or pensions unless the plan includes them
- **On an error, fix the call and retry.** Each error says what to change.

## Limits and errors

| Limit | Value |
|---|---|
| Overrides per call | 20 |
| Scenarios per `compare_scenarios` | 12 |
| Values per `sweep` | 25 |
| Projections per `find_max_spending` | 25, to within $100 |
| Orders per `withdrawal_order_options` | 13 |
| Request body | 1 MiB |
| Time per tool call | 25 seconds |

**HTTP errors** mean the request never reached a tool:

| Status | Meaning | Fix |
|---|---|---|
| `401` | Missing or wrong bearer token | Check the `Authorization` header. A token that was rotated needs updating in the client |
| `403` | `Host` not allowed | Use the exact URL. For local HTTP, the host must be in `MCP_ALLOWED_HOSTS` |
| `404` | Wrong path (deployed) | The path is `/mcp` |
| `413` | Body over 1 MiB | Send a smaller plan |
| `429` | The deployed endpoint's throttling (2 requests a second by default) | Wait a second and retry |

**Tool errors** come back as tool results the model can read. They name the field or override at fault and never quote amounts:

| Kind | Meaning |
|---|---|
| `invalid_json`, `plan_shape`, `invalid_plan` | The plan is malformed or fails a check. The message names the field |
| `override_shape`, `invalid_override`, `scenario_shape`, `sweep_shape`, `constraint_shape` | A tool argument is wrong. The message names it, such as `overrides[1] (shift_retirement): ...` |
| `timed_out` | The call took over 25 seconds. Try fewer values or scenarios at once |
| `api` | financials-api couldn't be reached, failed, or kept throttling (`status 429`) after 4 retries. For throttling, send fewer values at once, or raise financials-api's limits |
| `auth` | financials-api rejected the server's access token. That's the server owner's setting, not the client's |
| `unexpected_response` | financials-api answered with something the server didn't understand |

## Privacy

Plans hold private financial data.
- Use only the details the user gave.
- Don't repeat amounts or names beyond what the answer needs.
- Never commit a real plan, token, or deployed URL to this repo, or to any public place.

The server logs tool names, timings and counts, never plan contents or tokens.
