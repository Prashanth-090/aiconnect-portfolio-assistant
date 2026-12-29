# AI Connect Portfolio Assistant
By Prashanth Bandari — GitHub Prashanth-090 — for TensorPass AI Engineer application.

A portfolio site whose AI assistant runs on each visitor's own ChatGPT/Claude/Gemini account via
[TensorPass AI Connect](https://github.com/tensorpass/aiconnect). The site holds no provider key and pays nothing per answer.

## Why this design
- Grounded system prompt: answers only from verified experience (Wells Fargo production RAG 100K+ docs,
  99.99% uptime; Blinkit +20% accuracy / +15% relevance), says "unknown" otherwise — no hallucinated claims.
- Client-side background search over the same verified facts, so visitors without an AI account still get value.
- Web Components integration: one script tag + `<aiconnect-chat>`, no framework lock-in.

## Run it
1. Get a site key at https://plan.tensorpass.app/sites
2. Replace `tpk_REPLACE_ME` in index.html
3. Serve: `python3 -m http.server 8000` → http://localhost:8000
