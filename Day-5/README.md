# Day 5 – Memory and RAG

## AI Agents Workshop – DriveReady OPC 2026

### Overview

Day 5 focuses on implementing conversation memory and Retrieval-Augmented Generation (RAG) in AI agents. The stationery shop assistant is extended with a vector database, semantic search and independent customer conversations.

### Topics Covered

- Conversation memory
- Customer thread IDs
- LangGraph InMemorySaver
- Embeddings
- Vector databases
- ChromaDB
- Text chunking
- Semantic similarity search
- Retrieval-Augmented Generation
- Hallucination prevention
- Automated agent testing

### Technologies Used

- Python
- Google Colab
- Groq API
- GPT-OSS 20B
- LangChain
- LangGraph
- ChromaDB
- Pydantic
- Google Sheets
- FAISS

### Project – Stationery Shop AI Agent

The agent uses a knowledge base containing 20 business facts about stationery products, prices, opening hours, payments, returns, discounts and customer orders.

### Agent Tools

| Tool | Purpose |
|---|---|
| stationery_price | Calculate product prices |
| check_item | Check catalogue listings |
| is_open | Check opening hours |
| log_stationery_order | Validate and save confirmed orders |
| search_stationery | Retrieve relevant business policies |

### Key Features

- Independent customer conversations
- Conversation memory using thread IDs
- Knowledge-based responses
- Semantic document retrieval
- Structured order validation
- Google Sheets integration
- Handling unknown questions
- Automated regression testing

### Testing

The tests.csv file contains test questions covering pricing, business policies, invalid requests and unavailable information.

Target pass percentage: 80%.

Actual pass percentage: To be recorded after execution.

### Learning Outcomes

- Understand how conversation memory works.
- Store business facts in a vector database.
- Implement semantic search using embeddings.
- Develop RAG-enabled AI agents.
- Separate customer conversations using thread IDs.
- Evaluate agent performance using automated tests.

### Conclusion

Day 5 integrates memory, tools and external knowledge into a single AI agent. This provides a foundation for developing multi-agent business automation workflows in future sessions.

**Platform:** Google Colab
