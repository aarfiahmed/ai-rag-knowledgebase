# 📚 Java RAG — Company Knowledge Base Q&A

A Retrieval-Augmented Generation (RAG) system built with Java that lets employees ask natural language questions and get grounded answers from internal documents (HR policies, technical docs, product manuals).

---

## 🧠 What is RAG?

RAG combines the power of a **vector search engine** with a **large language model (LLM)**. Instead of relying solely on the LLM's training data, the system retrieves relevant passages from your own documents and injects them into the prompt — so answers are always grounded in your actual content.

```
User Question → Embed → Search Vector DB → Retrieve Chunks → Prompt LLM → Answer
```

---

## 🏗️ Project Structure

```
ai-rag-knowledgebase/
│
├── src/
│   └── main/
│       └── java/
│           └── com/rag/
│               ├── ingestion/
│               │   ├── DocumentLoader.java       # Reads PDF, DOCX, TXT files
│               │   ├── DocumentChunker.java      # Splits text into passages
│               │   └── EmbeddingService.java     # Converts text to vectors
│               │
│               ├── store/
│               │   └── VectorStoreService.java   # Read/write to vector DB
│               │
│               ├── query/
│               │   ├── QueryService.java         # Embeds user query
│               │   ├── RetrieverService.java     # Top-k similarity search
│               │   └── PromptBuilder.java        # Assembles context + query
│               │
│               ├── llm/
│               │   └── LlmClient.java            # Calls Claude / GPT-4 API
│               │
│               └── RagApplication.java           # Entry point
│
├── docs/                                         # Sample documents to ingest
│   ├── hr-policy.pdf
│   └── product-manual.txt
│
├── pom.xml
└── README.md
```

---

## 🔧 Tech Stack

| Layer              | Technology                              |
|--------------------|-----------------------------------------|
| Language           | Java 17+                                |
| RAG Framework      | LangChain4j                             |
| Document Parsing   | Apache Tika, Apache PDFBox              |
| Embedding Model    | OpenAI `text-embedding-3-small`         |
| Vector Store       | Weaviate (or pgvector / in-memory)      |
| LLM               | Anthropic Claude API / OpenAI GPT-4     |
| HTTP Client        | OkHttp3                                 |
| Build Tool         | Maven                                   |

---

## ⚙️ Prerequisites

- Java 17+
- Maven 3.8+
- An OpenAI or Anthropic API key
- A running Weaviate instance (or use in-memory store for local testing)

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/aarfiahmed/ai-rag-knowledgebase.git
cd ai-rag-knowledgebase
```

### 2. Configure environment variables

```bash
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...
export WEAVIATE_HOST=localhost
export WEAVIATE_PORT=8080
```

Or copy `.env.example` to `.env` and fill in the values.

### 3. Start Weaviate (via Docker)

```bash
docker run -d \
  -p 8080:8080 \
  -e AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true \
  cr.weaviate.io/semitechnologies/weaviate:latest
```

### 4. Add your documents

Place your PDF, DOCX, or TXT files in the `docs/` directory.

### 5. Run the ingestion pipeline

```bash
mvn exec:java -Dexec.mainClass="com.rag.ingestion.IngestionRunner"
```

This will:
- Load all documents from `docs/`
- Chunk them into ~500-token passages with 50-token overlap
- Embed each chunk using the embedding model
- Store vectors + metadata in Weaviate

### 6. Ask a question

```bash
mvn exec:java -Dexec.mainClass="com.rag.RagApplication" \
  -Dexec.args="What is our remote work policy?"
```

---

## 🔄 Pipeline Overview

### Ingestion Pipeline (run once / on new documents)

```
Documents (PDF/DOCX/TXT)
       │
       ▼
   Document Loader          ← Apache Tika / PDFBox
       │
       ▼
   Text Chunker             ← ~500 tokens, 50-token overlap (sliding window)
       │
       ▼
   Embedding Model          ← text-embedding-3-small → float[]
       │
       ▼
   Vector Store             ← Weaviate (stores vector + metadata)
```

### Query Pipeline (real-time)

```
User Query (string)
       │
       ▼
   Embed Query              ← same model as ingestion
       │
       ▼
   Retrieve Top-K Chunks    ← cosine similarity search (k=5)
       │
       ▼
   Build Prompt             ← "Answer using context below: {chunks} \n\n {query}"
       │
       ▼
   LLM API Call             ← Claude / GPT-4
       │
       ▼
   Answer + Citations       ← returned to user
```

---

## 📦 Maven Dependencies (pom.xml)

```xml
<!-- LangChain4j core -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <version>0.31.0</version>
</dependency>

<!-- OpenAI embeddings + LLM -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>0.31.0</version>
</dependency>

<!-- Weaviate vector store -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-weaviate</artifactId>
    <version>0.31.0</version>
</dependency>

<!-- Apache Tika for document parsing -->
<dependency>
    <groupId>org.apache.tika</groupId>
    <artifactId>tika-parsers-standard-package</artifactId>
    <version>2.9.2</version>
</dependency>

<!-- OkHttp for direct API calls -->
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp</artifactId>
    <version>4.12.0</version>
</dependency>
```

---

## 💡 Key Concepts Demonstrated

- **Chunking strategy** — sliding window with overlap to preserve context across chunk boundaries
- **Embedding consistency** — the same model is used for both ingestion and query time
- **Metadata storage** — each chunk stores its source file, page number, and position for citation
- **Prompt engineering** — the LLM is instructed to answer *only* from the retrieved context to avoid hallucination
- **Top-k retrieval** — configurable number of retrieved passages (default: 5)

---

## 🧪 Running Tests

```bash
mvn test
```

Unit tests cover chunking logic, prompt construction, and mock LLM responses. Integration tests require a live Weaviate instance.

---

## 📖 Learning Resources

- [LangChain4j Documentation](https://docs.langchain4j.dev)
- [Weaviate Java Client](https://weaviate.io/developers/weaviate/client-libraries/java)
- [Apache Tika](https://tika.apache.org)
- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Anthropic Claude API](https://docs.anthropic.com)

---

## 🗺️ Roadmap

- [ ] Web UI (Spring Boot + Thymeleaf)
- [ ] Multi-tenant support (per-team document collections)
- [ ] Re-ranking with a cross-encoder model
- [ ] Streaming LLM responses
- [ ] Evaluation framework (precision, recall, faithfulness)

---

## 📄 License

MIT License — feel free to use this project as a learning reference.
