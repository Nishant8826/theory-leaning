# 🤖 The RAG Architecture

> **Season 04 — Episode 02** | *This episode breaks down the complete two-phase RAG Architecture using a 750+ page Software Engineering textbook example—covering the offline Indexing Phase (ingestion, extraction, chunking, embeddings, and vector databases) and the live Querying Phase (query embedding, similarity search, semantic search, cosine similarity, and grounded LLM generation).*

---

## 📌 In This Episode

```text
01 The Two-Phase RAG Architecture (The 750+ Page Book Problem)
02 Phase 1: The Indexing Phase (Offline Preparation)
03 Document Ingestion, Extraction & Chunking
04 Embedding Models, Vector Embeddings & Vector Databases
05 Phase 2: The Querying Phase (Live Runtime Retrieval)
06 Similarity Search, Semantic Search & Cosine Similarity
07 Complete End-to-End RAG Pipeline
```

---

## 🏗️ 01. The Two-Phase RAG Architecture

To build a system that answers questions accurately from a massive source—such as **Software Engineering (9th Edition) by Ian Sommerville** (750+ pages)—RAG splits the work into two distinct phases:

```mermaid
flowchart TB
    subgraph P1 ["📦 PHASE 1: INDEXING PHASE (Offline Preparation)"]
        direction LR
        D["📄 Source Docs\n(750+ Page PDF)"] --> E["🧹 Extract & Clean\n(~3.75 Lakh Words)"]
        E --> C["✂️ Chunking\n(Self-Contained Pieces)"]
        C --> EM1["🧬 Embedding Model\n(Vectors)"]
        EM1 --> VDB[("🗄️ Vector Database\n(Stored Knowledge)")]
    end

    subgraph P2 ["⚡ PHASE 2: QUERYING PHASE (Live Runtime)"]
        direction LR
        Q["❓ User Query"] --> EM2["🧬 Embedding Model\n(Query Vector)"]
        EM2 --> SS["🔍 Similarity Search"]
        SS --> RC["📑 Retrieved Chunks"]
        RC --> LLM["🤖 LLM\n(Query + Context)"]
        LLM --> ANS["✅ Grounded Response"]
    end

    VDB -. "Matches stored vectors\nin real time" .-> SS
```

| Dimension | Phase 1: Indexing Phase | Phase 2: Querying Phase (Retrieval Phase) |
| :--- | :--- | :--- |
| **When It Runs** | **Offline** (ahead of time, before any user asks a question) | **Live / Real Time** (whenever a user submits a query) |
| **Core Purpose** | Load, clean, chunk, embed, and store documents into a searchable index | Embed the user's question, find matching chunks, and generate an answer |
| **Input $\rightarrow$ Output** | Raw documents (PDF, audio, video) $\rightarrow$ Stored vector embeddings | User query $\rightarrow$ Retrieved chunks + Grounded LLM answer |

---

## 📦 02. Phase 1: The Indexing Phase (Step-by-Step)

The **Indexing Phase** turns raw, unstructured files into an organized, searchable vector store before a single user query arrives.

### Step 1 & 2: Document Ingestion and Text Extraction

Any source material you want your RAG system to know—whether **PDF, video, or audio**—must be converted into **text** first.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                     THE SCALE PROBLEM: 750+ PAGE TEXTBOOK                        │
├──────────────────────────────────────────────────────────────────────────────────┤
│  • Book: Software Engineering (9th Edition) by Ian Sommerville                   │
│  • Length: 750+ pages                                                            │
│  • Density: ~500 words per page                                                  │
│  • Total Extracted Text: ~3,75,000 (3.75 lakh) words                             │
│                                                                                  │
│  ⚠️ You cannot dump 3.75 lakh words into every prompt!                           │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Step 3: Chunking

**Chunking** is the strategy of breaking large extracted documents into **smaller, self-contained pieces (chunks)** before turning them into embeddings and storing them in a database.

* **Why Chunking Matters:**
  1. Helps the search system pinpoint the **exact information** needed rather than returning an entire 750-page book.
  2. Keeps retrieved context compact so it fits comfortably inside the **LLM's context window**.

---

## 🧬 03. Embedding Models, Vector Embeddings & Vector Databases

Once text is split into chunks, each chunk is converted into numbers so machines can compare meaning.

### Embedding Models vs. LLMs

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                 EMBEDDING MODELS ARE NOT THE SAME AS LLMs                        │
├──────────────────────────────────┬───────────────────────────────────────────────┤
│ Embedding Models                 │ Large Language Models (LLMs)                  │
├──────────────────────────────────┼───────────────────────────────────────────────┤
│ • Convert text, images, audio,   │ • Generate human-like text responses from     │
│   or video into numerical arrays │   a prompt and retrieved context.             │
│ • Output example:                │ • Output example:                             │
│   [0.244, -0.81, ..., 0.013]     │   "The stages of risk management are..."      │
└──────────────────────────────────┴───────────────────────────────────────────────┘
```

* **Vector Embedding:** A list of numbers (a vector) that captures the **conceptual meaning** of a chunk (text, image, audio, or video) so a system can match ideas rather than exact words.
* **Vector Database:** A specialized database engineered to store vector embeddings (along with chunk text and metadata) and perform **fast, efficient similarity searches** across millions of vectors.

> [!NOTE]
> **Why a Vector Database instead of a traditional database?**  
> Each database type is built for different data. Traditional databases excel at exact lookups (`WHERE id = 10`), whereas a **Vector Database** is specifically designed to compare lists of numbers (vectors) and find the closest matches in meaning at high speed.

---

## ⚡ 04. Phase 2: The Querying Phase (Live Runtime)

The **Querying Phase** (also called the **Retrieval Phase** or **Query Pipeline**) runs in real time whenever a user asks a question—for example:

> *"What is the process of risk management? What are its stages?"*

```mermaid
flowchart LR
    Q["❓ User Query\n('What is risk management?')"] --> EM["🧬 Embedding Model"]
    EM --> QE["📐 Query Embedding\n[0.244, -0.81, ..., 0.013]"]
    QE --> VDB[("🗄️ Vector DB\n(Similarity Search)")]
    VDB --> RC["📑 Retrieved Chunks\n(Top matching book passages)"]
    RC --> LLM["🤖 LLM\n(Query + Retrieved Chunks)"]
    LLM --> RES["💬 Grounded Response"]
```

1. **Query Embedding:** The user's question is passed through the **same embedding model** to convert it into a query vector.
2. **Similarity Search:** The Vector Database compares the **query embedding** against all **stored chunk embeddings** from the Indexing Phase to find the closest matches in vector space.
3. **Retrieved Documents / Retrieved Chunks:** The top matching text chunks returned by the Vector Database.
4. **Grounded Generation:** Those retrieved chunks are attached to the prompt and passed to the **LLM**, which generates the final answer using the book's actual content.

---

## 🔍 05. Semantic Search & Cosine Similarity

**Semantic Search** finds relevant information based on **meaning and intent** rather than matching exact keywords.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                     KEYWORD MATCHING vs. SEMANTIC SEARCH                         │
├──────────────────────────────────────┬───────────────────────────────────────────┤
│ User Query                           │ What Semantic Search Finds                │
├──────────────────────────────────────┼───────────────────────────────────────────┤
│ "Can I get my money back?"           │ → Refund Policy document                  │
│   (Notice: word "refund" is missing) │   (Understands intent = refund)           │
├──────────────────────────────────────┼───────────────────────────────────────────┤
│ "Is there a holiday on Diwali?"      │ → Holiday Policy document                 │
│   (Matches meaning & intent)         │   (Connects festival query to leave rules)│
└──────────────────────────────────────┴───────────────────────────────────────────┘
```

### How Does Similarity Search Measure Meaning? — Cosine Similarity

To determine how close a **Query Embedding** is to a **Chunk Embedding** in vector space, vector databases use mathematical similarity metrics such as **Cosine Similarity**.

$$\text{Cosine Similarity}(\vec{A}, \vec{B}) = \frac{\vec{A} \cdot \vec{B}}{\|\vec{A}\| \, \|\vec{B}\|}$$

* **Intuition:** Every embedding is a vector pointing in a direction in semantic space. Cosine similarity measures the **angle** between the query vector ($\vec{A}$) and a stored chunk vector ($\vec{B}$):
  * **Small angle (score near `1`)** $\rightarrow$ Very similar meaning (e.g., *"Can I get my money back?"* and *"Refund Policy"*).
  * **Large / orthogonal angle (score near `0`)** $\rightarrow$ Unrelated topics (e.g., *"Can I get my money back?"* and *"Diwali Holiday Policy"*).

> [!TIP]
> **Why Cosine Similarity Works for RAG:**  
> Even if a user phrases a question completely differently from the wording inside your PDF, their semantic vectors still point in nearly the same direction—allowing the Vector Database to retrieve the right chunks reliably.

---

## 📝 Chapter Summary

The **RAG Architecture** solves large-scale document Q&A—like querying a 750+ page *Software Engineering* textbook (~3.75 lakh words)—by dividing the pipeline into two coordinated phases. In the offline **Indexing Phase**, raw files (PDFs, audio, video) are converted into text, cleaned, split into smaller self-contained **chunks**, transformed into numerical **vector embeddings** by an embedding model, and stored inside a **Vector Database**.

In the live **Querying Phase**, a user's question is converted into a **query embedding** and matched against the Vector Database via **Similarity Search**. Powered by **Semantic Search** and techniques like **Cosine Similarity**, the system retrieves the closest chunks by *meaning and intent* rather than exact keywords, passes those **Retrieved Chunks** into the LLM as context, and generates an accurate, grounded response.

---

## 🔥 Key Takeaways

* **Two-Phase Pipeline**: **Indexing Phase** (offline data prep) + **Querying Phase** (live runtime retrieval and generation) together form the RAG pipeline.
* **Text First, Then Chunk**: All source media (PDF, video, audio) must be converted to text and split into smaller chunks so retrieval stays exact and fits within the LLM's context window.
* **Embedding Models $\neq$ LLMs**: Embedding models convert data into meaningful numerical vectors (`[0.244, -0.81, ..., 0.013]`), while LLMs read retrieved context to generate text answers.
* **Vector Database**: Purpose-built storage that performs fast similarity searches across stored embeddings.
* **Semantic Search & Cosine Similarity**: Finds relevant chunks based on meaning and intent (e.g., *"Can I get my money back?"* $\rightarrow$ Refund Policy) by comparing vector proximity in vector space.

---

Previous : [01_Introduction_to_RAG.md](./01_Introduction_to_RAG.md) | Index: [00_index.md](../00_index.md) | Next: —
