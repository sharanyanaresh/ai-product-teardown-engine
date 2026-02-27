# LLM Comparison — Product Teardown: Zomato Restaurant Recommendations

## Models Used
| # | LLM Name | Mode (Fast/Standard/Thinking) | Response Time (approx) |
|---|----------|-------------------------------|------------------------|
| 1 | ChatGPT | Standard | Medium |
| 2 | ChatGPT | Thinking | Slow |
| 3 | Claude | Standard | Medium |

---

## Layer-by-Layer Comparison

### Layer 1: Data Foundation
| Criteria | LLM 1 | LLM 2 | LLM 3 | Best? |
|--------|-------|-------|-------|-------|
| Specificity (1–5) | 4 | 4 | 5 | LLM 3 |
| Named real tech? | Y | Y | Y | LLM 3 |
| Real engineering challenge identified? | Y | Y | Y | LLM 3 |
| Notes | Solid but generic pipelines | Good feature-store framing | Strong freshness + latency framing | |

### Layer 2: Statistics & Analysis
| Criteria | LLM 1 | LLM 2 | LLM 3 | Best? |
|--------|-------|-------|-------|-------|
| Specificity (1–5) | 3 | 4 | 5 | LLM 3 |
| Named real tech? | Y | Y | Y | LLM 3 |
| Real engineering challenge identified? | Y | Y | Y | LLM 3 |
| Notes | Correct but shallow | Good marketplace interference insight | Best causal + novelty bias discussion | |

### Layer 3: Machine Learning Models
| Criteria | LLM 1 | LLM 2 | LLM 3 | Best? |
|--------|-------|-------|-------|-------|
| Specificity (1–5) | 4 | 5 | 5 | LLM 2 / 3 |
| Named model family? | Y | Y | Y | |
| Named real tech? | Y | Y | Y | |
| Real engineering challenge identified? | Y | Y | Y | |
| Notes | Strong multi-stage pipeline | Excellent multi-objective framing | Best cold-start explanation | |

### Layer 4: LLM / Generative AI
| Criteria | LLM 1 | LLM 2 | LLM 3 | Best? |
|--------|-------|-------|-------|-------|
| Specificity (1–5) | 4 | 4 | 5 | LLM 3 |
| Honest if minimal? | Y | Y | Y | |
| Notes | Correct positioning | Good RAG explanation | Best grounding & hallucination risks | |

### Layer 5: Deployment & Infrastructure
| Criteria | LLM 1 | LLM 2 | LLM 3 | Best? |
|--------|-------|-------|-------|-------|
| Specificity (1–5) | 4 | 4 | 5 | LLM 3 |
| Named real tech? | Y | Y | Y | |
| Notes | Standard MLOps stack | Latency-aware | Best p99 + rollout strategy | |

### Layer 6: System Design & Scale
| Criteria | LLM 1 | LLM 2 | LLM 3 | Best? |
|--------|-------|-------|-------|-------|
| Specificity (1–5) | 4 | 5 | 5 | LLM 2 / 3 |
| Named real tech? | Y | Y | Y | |
| Notes | Conventional but solid | Strong geo-sharding insight | Best fallback + heterogeneity framing | |

---

## Overall Verdict

| Dimension | Winner (LLM #) | Why (1 sentence) |
|--------|----------------|------------------|
| Most technically specific | 3 | Claude consistently tied architecture to real failure modes and constraints |
| Best real technology naming | 3 | Named plausible, non-hallucinated tools across all layers |
| Least hallucination | 3 | Avoided speculative or overly confident claims |
| Best “hardest problem” insight | 3 | Clearly articulated cold-start + sparsity as the core tension |
| Best structured output | 3 | Clean, layered, and highly scannable |
| Fastest useful response | 1 | ChatGPT standard delivered solid depth quickly |

---

## Key Observation
One thing I noticed about how different LLMs handle the same prompt:
ChatGPT (Thinking) excels at architectural reasoning and tradeoffs but can be verbose. Claude is strongest at grounding abstractions in concrete system constraints and failure modes. Standard ChatGPT is fastest but slightly more generic, especially in softer layers like statistics and experimentation.