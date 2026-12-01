# mcp-agent-java

> **AI Agent backed by an MCP (Model Context Protocol) server — Java edition.**  
> Built with Spring AI and LangChain4j. Demonstrates the full agent loop: tool discovery → reasoning → invocation → synthesis.

[![Java](https://img.shields.io/badge/Java-17+-orange)](https://openjdk.org/)
[![Spring AI](https://img.shields.io/badge/Spring%20AI-1.x-green)](https://spring.io/projects/spring-ai)
[![MCP](https://img.shields.io/badge/MCP-2025--03--26-blue)](https://modelcontextprotocol.io/)

---

## Why MCP Agent — Java?

I wanted a concrete Java example that connects an agent to an operational MCP server rather than a toy tool.

[Spring AI](https://spring.io/projects/spring-ai) and [LangChain4j](https://docs.langchain4j.dev/) already support tool calling and MCP integrations. This repository is not another agent framework. It's a practical reference for how those frameworks can connect to the same Lazarus MCP server in a Java environment.

| Approach | Why choose it |
| --- | --- |
| Spring AI | Natural fit for existing Spring Boot services and dependency injection. |
| LangChain4j | An alternative Java abstraction for composing agents and tools. |
| Direct SDK or REST calls | Prefer for fixed, predictable operations without agent reasoning. |

**When I'd use it:** learning or prototyping Java-based operational agents; use the frameworks directly in a new production application.

---

## What is MCP?

The **Model Context Protocol** (MCP) is an open standard that lets AI models discover and call tools exposed by external servers — databases, APIs, file systems, internal services — in a structured, typed, and secure way.

Think of it as **USB-C for AI tools**: instead of hard-coding tool schemas into every agent, the agent connects to an MCP server and asks: *"what can you do?"* The server responds with a manifest of callable tools, and the agent starts using them.

```
  ┌────────────────────┐       MCP Protocol        ┌──────────────────────┐
  │     AI Agent       │ ◄───────────────────────► │    MCP Server        │
  │  (LLM + loop)      │   list_tools()            │  (your services)     │
  │                    │   call_tool(name, args)   │                      │
  │  - Spring AI       │                           │  - lazarus-mcp       │
  │  - LangChain4j     │                           │  - your DB           │
  │  - Anthropic Claude│                           │  - your internal API │
  └────────────────────┘                           └──────────────────────┘
```

---

## The Agent Loop

All agents follow the same fundamental loop:

```
1. Receive user query
2. Send query + available tools to the LLM
3. LLM returns: answer (done) OR tool_call(name, args)
4. If tool_call → execute tool → append result to context
5. Go to step 2
```

MCP standardizes steps 3-4: the agent doesn't know tool schemas ahead of time — it discovers them at runtime from the MCP server.

---

## Option A: Spring AI (Recommended for Spring Boot apps)

Spring AI has first-class MCP support. It wires MCP tool servers as `FunctionCallback` beans, making them available to any `ChatClient` automatically.

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-anthropic-spring-boot-starter</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-mcp-client-spring-boot-starter</artifactId>
</dependency>
```

### Configuration

```yaml
spring:
  ai:
    anthropic:
      api-key: ${ANTHROPIC_API_KEY}
      chat:
        options:
          model: claude-sonnet-4-5
    mcp:
      client:
        connections:
          lazarus-mcp:
            transport: HTTP
            url: http://localhost:8081
```

### Agent Controller

```java
@RestController
public class AgentController {

    private final ChatClient chatClient;

    // Spring AI auto-registers MCP tools from all configured servers
    public AgentController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @PostMapping("/ask")
    public String ask(@RequestBody String question) {
        return chatClient.prompt()
            .user(question)
            .call()
            .content();   // Spring AI handles the full tool-call loop
    }
}
```

---

## Option B: LangChain4j (More control over the agent loop)

LangChain4j supports MCP via its `McpToolProvider`, connecting to stdio or HTTP MCP servers.

### Dependencies

```xml
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-mcp</artifactId>
  <version>0.36.0</version>
</dependency>
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-anthropic</artifactId>
  <version>0.36.0</version>
</dependency>
```

### Agent Setup

```java
// Connect to MCP server
McpClient mcpClient = new HttpMcpTransport.Builder()
    .sseUrl("http://localhost:8081/sse")
    .build();

McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClient(mcpClient)
    .build();

// Declare the AI service interface
interface LazarusAgent {
    @SystemMessage("You are a failure analysis assistant. Use tools to inspect and resolve healing events.")
    String analyze(String query);
}

// Build the agent
LazarusAgent agent = AiServices.builder(LazarusAgent.class)
    .chatLanguageModel(AnthropicChatModel.withApiKey(apiKey))
    .toolProvider(toolProvider)
    .build();

// Use it
String result = agent.analyze("Show me all PENDING events from the last hour");
```

---

## Architecture

```
  ┌───────────────────────────────────────────────────────┐
  │                  Java Agent (Spring Boot)              │
  │                                                        │
  │  REST /ask endpoint                                    │
  │        │                                               │
  │        ▼                                               │
  │  ┌─────────────┐    discovers tools    ┌────────────┐  │
  │  │ ChatClient  │ ◄──────────────────► │ MCP Client │  │
  │  │ (Anthropic) │                      │            │  │
  │  └──────┬──────┘    calls tool        └─────┬──────┘  │
  │         │           results                  │         │
  │         └───────────────────────────────────┘         │
  └────────────────────────────┬──────────────────────────┘
                               │ HTTP / SSE
                               ▼
                   ┌───────────────────────┐
                   │  lazarus-mcp          │
                   │  (MCP Server)         │
                   │  - list_events()      │
                   │  - retry_event(id)    │
                   │  - failure_summary()  │
                   └───────────┬───────────┘
                               │ JDBC / JPA
                               ▼
                   ┌───────────────────────┐
                   │   Lazarus DB           │
                   │   (lazarus_events)     │
                   └───────────────────────┘
```

---

## Choosing Spring AI vs LangChain4j

| Consideration | Spring AI | LangChain4j |
|---|---|---|
| **Integration** | Seamless with Spring Boot | Works standalone or with Spring |
| **MCP support** | Auto-wired via starters | Manual `McpToolProvider` setup |
| **Agent loop** | Fully managed | Full control |
| **Streaming** | Spring WebFlux + SSE | Built-in streaming support |
| **Best for** | Standard Spring Boot services | Complex workflows, custom agent logic |

---

## Example Queries

Once running, post to `/ask` with natural language:

```bash
curl -X POST http://localhost:8080/ask \
  -H "Content-Type: text/plain" \
  -d "How many events failed in the last hour and which methods are most affected?"

curl -X POST http://localhost:8080/ask \
  -H "Content-Type: text/plain" \
  -d "Retry all pending ORDER events that failed with TransientDataException"
```

---

## Related Projects

- **[lazarus-lib](https://github.com/byte-by-k/lazarus-lib)** — The Spring library that captures failures into the Lazarus DB
- **[lazarus-mcp](https://github.com/byte-by-k/lazarus-mcp)** — The MCP server this agent talks to
- **[mcp-agent-python](https://github.com/byte-by-k/mcp-agent-python)** — The same agent pattern in Python

---

## License

MIT © Kamlesh
