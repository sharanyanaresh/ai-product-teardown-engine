# Best-Parts Map — Zomato Restaurant Recommendations

| Layer | Best LLM for This Layer | What to Extract (key paragraph / idea) |
|------|-------------------------|----------------------------------------|
| Layer 1: Data Foundation | Claude (LLM 3) | Emphasis on feature freshness and real-time availability as the true bottleneck; framing that recommendation quality is more constrained by data quality than model sophistication. |
| Layer 2: Statistics & Analysis | Claude (LLM 3) | Use of geo-clustered experiments, novelty bias, and causal inference to handle interference in marketplace A/B tests. |
| Layer 3: ML Models | ChatGPT Thinking (LLM 2) | Clear multi-stage retrieval → ranking → re-ranking pipeline with explicit latency budgets and multi-objective optimization (personalization vs ETA vs sponsored listings). |
| Layer 4: LLM / Generative AI | Claude (LLM 3) | Precise positioning of LLMs as augmentative (semantic search, review summarization, menu parsing) with strong emphasis on hallucination risk and grounding. |
| Layer 5: Deployment & Infra | Claude (LLM 3) | P99 latency framing across the entire serving path (feature lookup + inference + business rules) and use of canary/shadow deployments. |
| Layer 6: System Design & Scale | ChatGPT Thinking (LLM 2) | Geo-sharding and spatio-temporal constraints (validity windows + delivery radius) as the core scaling challenge. |
| Overall Analysis / Hardest Problem | Claude (LLM 3) | Cold-start and sparsity across users and restaurants as the central unsolved tension, articulated in product-specific terms. |
| Writing Style / Structure | Claude (LLM 3) | Clean layering, strong honesty checks, and explicit tradeoffs without overconfidence or hallucination. |