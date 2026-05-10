# Lab Summary

MCP (Model Context Protocol) provides a standardized, reusable abstraction layer
for connecting agents to external systems — the same MCP server works across
LangChain, LlamaIndex, or any other framework without rewriting integration code.
Direct API integration gives more control and better raw performance, and is the
right choice for a single, performance-critical integration where you own the full
stack. The trade-off is maintenance cost: every new system requires custom code,
custom error handling, and framework-specific wiring, while MCP handles all of
that once at the server level. For multi-system agents or teams building across
frameworks, MCP wins on maintainability; for focused, single-purpose tools, direct
API calls are simpler and faster.