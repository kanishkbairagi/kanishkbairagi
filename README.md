Hi, I'm Kanishk Bairagi 👋

I am a **Software Developer** at Jawam Infotech and a **Computer Science graduate (B.Tech CSE)** preparing for **MS in Computer Science** studies. While my [Portfolio](https://kanishk-bairagi-portfolio.vercel.app/) showcases live demos and my background, this GitHub focuses on **how my systems are designed under the hood**: invariants, retrieval math, graph algorithms, and security boundaries.

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-10b981?style=flat-square&logo=vercel&logoColor=white)](https://kanishk-bairagi-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kanishk-bairagi-bb20a641a/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kanishk.bairagi00@gmail.com)

---

### Areas of Technical & Graduate Interest

- **Algorithms & Runtime Verification** — Designing deterministic state machines that prove and visualize asymptotic bounds (`AVL`, `Dijkstra`, `Tries`, amortized buffer growth).
- **Information Retrieval & Knowledge Graphs** — Probabilistic ranking (`Okapi BM25`), inverted indexing, prefix tries, and force-directed graph layouts at 60 FPS.
- **Graph Theory & Optimization** — Cycle prevention (`3-Color DFS`), topological stratification (`Kahn's Algorithm`), and dependency bottleneck scheduling (`CPM DP`).
- **Applied Cryptography & Backend Systems** — Zero-knowledge browser trust boundaries (`W3C Web Crypto AES-256-GCM`, `PBKDF2-SHA256`), connection pooling, and distributed rate limiting (`Redis`).

---

### Engineering Map Across My Repositories

```mermaid
flowchart LR
    CS["Core CS Foundations"] --> ALG["Algorithms & Invariants"]
    CS --> IR["Information Retrieval"]
    CS --> GR["Graph Optimization"]
    CS --> SEC["Zero-Knowledge Security"]

    ALG --> R1["data-structure-visualizerr (166+ Users)"]
    IR --> R2["notation-app (Sub-1.2ms BM25)"]
    GR --> R3["visual-habit-graph (DAG + CPM DP)"]
    SEC --> R4["affective-vault (AES-256-GCM + Redis)"]
```

---

### Design Decisions & Algorithmic Guarantees

Instead of listing feature bullets, here are the **core CS problems and engineering trade-offs** implemented in my pinned repositories:

| Repository | Problem Solved | Design Choice & Complexity Guarantee | Live / Code |
| :--- | :--- | :--- | :--- |
| **Algorithmic State Engine** | Making pointer/rotation invariants observable without blocking UI frames | Decoupled async step queue enforcing AVL height bound `h <= 1.44 log2(N + 2)` across LL/RR/LR/RL rotations, Priority Queue Dijkstra relaxation, `O(L)` Trie traversal, and amortized `O(1)` buffer doubling (`C -> 2C`) — validated by **166+ students across 9 countries**. | [App](https://data-structure-visualizerr.vercel.app) · [Repo](https://github.com/kanishkbairagi/data-structure-visualizerr) |
| **Notation (IR Engine)** | Sub-millisecond semantic search + real-time graph layout without a backend search cluster | In-memory **Okapi BM25** (`k1 = 1.2, b = 0.75`) backed by inverted postings + Prefix Trie (**< 1.2ms** queries), paired with a 60 FPS HTML5 Canvas Euler physics loop, <code>O(&#124;V&#124; + &#124;E&#124;)</code> BFS shortest path, and AST Markdown links — used by **115+ users across 8 countries**. | [App](https://notation-app-six.vercel.app/) · [Repo](https://github.com/kanishkbairagi/notation-app) |
| **Visual Habit Graph** | Preventing circular dependency deadlocks in user-defined workflows | Formalized routines as **DAGs**: rejects back-edges via 3-Color DFS in <code>O(&#124;V&#124; + &#124;E&#124;)</code>, resolves unlock layers via Kahn's topological sort, and locates zero-slack bottlenecks via Critical Path Method (CPM) DP. | [App](https://visual-habit-graph.vercel.app/) · [Repo](https://github.com/kanishkbairagi/visual-habit-graph) |
| **Affective Vault** | Storing sensitive behavioral telemetry without trusting the server with plaintext | Client-side **AES-256-GCM** encryption using W3C Web Crypto (`PBKDF2-SHA256`, 100k rounds, 128-bit salt), Russell's 2D Circumplex vectors (`x, y in [-1.0, 1.0]`), pooled PostgreSQL (`pg-pool`), and Redis sliding-window rate limiting. | [App](https://emoji-based-mood-diary-with-color-a.vercel.app/) · [Repo](https://github.com/kanishkbairagi/emoji-based-mood-diary-with-color-adaptive-themes) |

---

### Currently Exploring

- **Performance & Bundle Engineering:** Route-level code splitting, caching strategies, and Core Web Vitals optimization in production React/Node systems.
- **Systems Benchmarking:** Evaluating latency, failure modes, and throughput across full-stack API architectures.
