1. Which of the 6 layers surprised you the most in complexity for Zomato? Why?

Layer 2 — Statistics & Analysis surprised me the most. I initially underestimated how complex experimentation becomes in a two-sided marketplace like Zomato, where ranking changes affect both user behavior and restaurant supply. Issues like interference between users, geo-clustered behavior, novelty effects, and biased exposure make simple A/B testing unreliable. Designing statistically valid experiments under these conditions requires deep causal reasoning, not just standard metrics tracking.

2. What was the single biggest difference you noticed between the LLMs you tested?

The biggest difference was how they handled uncertainty and tradeoffs. Claude was consistently better at grounding explanations in real system constraints and explicitly calling out failure modes (like cold start, sparsity, or latency), rather than just listing technologies. ChatGPT (Thinking) excelled at architectural reasoning but sometimes leaned toward verbosity, while standard ChatGPT was fast but more generic. This made it clear that model quality is less about fluency and more about disciplined reasoning.