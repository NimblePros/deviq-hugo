---
title: "Model Context Protocol (MCP)"
date: 2026-12-17
description: The Model Context Protocol (MCP) is an open standard that lets AI applications connect to external tools, data sources, and prompts through a common interface.
params:
  image: /terms/images/model-context-protocol.png
weight: 65
---

![Model Context Protocol (MCP)](./images/model-context-protocol.png)

The _Model Context Protocol_ (MCP) is an open protocol that standardizes how AI applications connect to external tools and data. Without a standard, every combination of AI application and external system needs its own custom integration. With MCP, a system exposes its capabilities once through an _MCP server_, and any _MCP client_ built into an AI application can use them.

MCP was introduced by Anthropic in November 2024 and was donated to the Agentic AI Foundation (AAIF), a directed fund under the Linux Foundation, in December 2025. It is developed in the open, with a public specification and implementations in many languages. This term is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [The Problem MCP Solves](#the-problem-mcp-solves)
- [Architecture](#architecture)
- [What a Server Provides](#what-a-server-provides)
- [Transports](#transports)
- [Example: A Tool Call](#example-a-tool-call)
- [Design Considerations](#design-considerations)
- [See Also](#see-also)
- [References](#references)

## The Problem MCP Solves

A [large language model](/terms/large-language-model/) can only produce text. To be useful in real work, an AI application needs to read files, query databases, call APIs, and take actions on the model's behalf. Before MCP, each AI application implemented these integrations in its own way, so N applications and M systems meant up to N x M integrations.

MCP replaces that with a shared contract. Each application implements the client side once, each system implements the server side once, and they interoperate. It plays a role similar to the one the Language Server Protocol plays for code editors and programming languages.

## Architecture

MCP defines three roles:

- **Host.** The AI application the user interacts with, such as a chat assistant or an IDE agent.
- **Client.** A component inside the host that maintains a connection to one MCP server.
- **Server.** A program that exposes tools, data, or prompts to clients.

```mermaid
flowchart LR
    subgraph Host["Host (AI application)"]
        M["LLM"]
        C1["MCP client A"]
        C2["MCP client B"]
        M --- C1
        M --- C2
    end
    C1 <-->|"JSON-RPC"| S1["MCP server:<br/>issue tracker"]
    C2 <-->|"JSON-RPC"| S2["MCP server:<br/>file system"]
    S1 --> R1[("Issue tracker<br/>API")]
    S2 --> R2[("Local files")]
```

Each client has a one-to-one connection with a server. The host coordinates the clients and decides what the model is allowed to see and do. Messages use JSON-RPC 2.0.

## What a Server Provides

The specification defines three main kinds of server features:

- **Tools.** Functions the model can ask the host to invoke, such as "create an issue" or "run a query". Tools can have side effects.
- **Resources.** Data the application can read and add to the model's [context](/terms/context-window/), such as file contents or database records.
- **Prompts.** Reusable, parameterized prompt templates that a user can select.

Clients can also offer capabilities back to servers, such as asking the host's model to generate a completion on the server's behalf, or asking the user for additional input.

## Transports

MCP separates the message format from how messages travel. As of this writing, the specification defines two standard transports, stdio and Streamable HTTP (which replaced the original HTTP+SSE transport):

- **stdio.** The client launches the server as a local subprocess and exchanges messages over standard input and output. This suits local tools.
- **Streamable HTTP.** The server runs as an independent service that clients reach over HTTP, which suits remote and shared servers and allows standard web authentication.

## Example: A Tool Call

When a model decides to use a tool, the client sends a `tools/call` request to the server. This simplified exchange shows the shape of the messages:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "search_issues",
    "arguments": { "query": "label:bug state:open", "limit": 5 }
  }
}
```

The server responds with content that the host feeds back into the model's context:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "content": [
      { "type": "text", "text": "Found 3 open issues labeled bug: #12, #48, #51" }
    ],
    "isError": false
  }
}
```

Before a tool is ever called, the client asks the server for its tool list (`tools/list`). Each tool comes with a name, a description, and a JSON Schema describing its inputs, which is how the model knows what is available and how to call it.

## Design Considerations

MCP makes integration easy, which creates its own responsibilities:

- **Context cost.** Every tool's name, description, and schema consumes space in the model's [context window](/terms/context-window/). Connecting many servers with many tools can crowd out the actual task. Loading tool details only when they are needed applies [Progressive Disclosure](/principles/progressive-disclosure/) to this problem.
- **Security.** A tool that can change data is a capability the model can exercise, sometimes in response to untrusted text it has read. Grant servers the least privilege they need, keep a human in the loop for consequential actions, and treat third-party servers as code you are choosing to run.
- **Tool design.** Small, well-named tools with clear descriptions are easier for a model to choose correctly than a large number of overlapping ones.

## See Also

- [Large Language Model (LLM)](/terms/large-language-model/)
- [Context Window](/terms/context-window/)
- [Context Compaction](/terms/context-compaction/)
- [Progressive Disclosure](/principles/progressive-disclosure/)
- [AI overview](/ai/)

## References

- [Model Context Protocol documentation](https://modelcontextprotocol.io/)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification)
- [Model Context Protocol on GitHub](https://github.com/modelcontextprotocol)
- Anthropic. [Donating the Model Context Protocol and establishing the Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation). 2025.
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
