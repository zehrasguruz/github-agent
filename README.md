# Model Context Protocol (MCP)

MCP is an open, interoperable protocol for connecting AI models with external tools and data. It standardizes how clients (e.g., AI runtimes/IDEs) discover and call capabilities exposed by servers.

## Core ideas
- **Servers** expose capabilities: tools (functions), resources (documents/endpoints), prompts (templates), and metadata.
- **Clients** discover servers via manifests and negotiate a session, then call tools/resources safely with structured requests.
- **Transport** is JSON-RPC 2.0 over standardized channels (e.g., stdio, WebSocket); auth is pluggable.
- **Schema-first**: messages are typed; errors and cancellations are explicit; tool calls return structured results.
- **Safety & UX**: clients can show capability descriptions, rate-limit, and sandbox tool execution.

## Typical flow
1) Client loads a server manifest (name, version, transport, capabilities).
2) Establishes a session (handshake) and requests `tools/list`, `resources/list`, `prompts/list`.
3) User or policy selects a tool/resource; client issues `call_tool` or fetches a resource.
4) Server executes and returns structured JSON result (or error/cancel). Streaming responses are supported.

## Key message shapes (simplified)
- **list tools**: `{"method": "tools/list"}` → returns array of tool definitions `{name, description, input_schema}`.
- **call tool**: `{"method": "tools/call", "params": {"name": "toolName", "arguments": {...}}}`.
- **list resources**: `{"method": "resources/list"}` → `{uri, name, description}`; fetch via `resources/read`.
- **list prompts**: `{"method": "prompts/list"}` → prompt templates with variables; render via `prompts/render`.

## Why it matters
- Reduces one-off integrations between AI clients and tools.
- Encourages safer, auditable, and reusable tool access.
- Works across runtimes (local or remote) with consistent semantics.

## Learn more
- Spec & docs: https://github.com/modelcontextprotocol
- Quickstart examples: https://github.com/modelcontextprotocol/quickstart
