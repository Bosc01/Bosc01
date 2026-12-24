## Harekas Bindra

CS and Linguistics at UT Austin. I build backend systems, retrieval pipelines, and LLM agents, and I measure whether they work.

[LinkedIn](https://www.linkedin.com/in/harekas) · [harekas@utexas.edu](mailto:harekas@utexas.edu)

**Now:** Engineering at [BetterCampus](https://bettercampus.com), a browser extension used by 2M+ students. 70+ pull requests across the planner, notifications, calendar sync, Stripe webhooks, and CI.

**Before:** SWE intern at IBM (HashiCorp), Summer 2026. Earlier internships at Genpact, Realproton, and Credence Management Solutions.

### Systems

- **[limit-order-book](https://github.com/Bosc01/limit-order-book)**: C++20 matching engine. 68.9M ops/s on one thread, zero heap allocations in the measured region.
- **[vecstore](https://github.com/Bosc01/vecstore)**: HNSW written from scratch in NumPy. 0.601 recall@10 against 0.563 for FAISS HNSW, though FAISS is about 15x faster.

### Machine learning and retrieval

- **[pawmatch](https://github.com/Bosc01/pawmatch)**: Lost-dog matching from a photo. Fine-tuning DINOv2 raised rank-1 from 81.09% to 93.84% on 277 unseen dogs.
- **[medical-case-retrieval-agent](https://github.com/Bosc01/medical-case-retrieval-agent)**: Two-stage search over 764 PubMed case reports. Reranking raised P@5 from 0.5417 to 0.5917.

### LLM products

- **[stay](https://github.com/Bosc01/stay)**: Triage for dog owners close to a shelter surrender. Live at [trystay.org](https://trystay.org), in a pilot with Austin Pets Alive.
- **[nba-scout-agent](https://github.com/Bosc01/nba-scout-agent)**: Agent that writes cited scouting reports. Zero wrong-player reports in 3 logged eval runs of 8 players.

**Stack:** Python, C++, TypeScript, FastAPI, React, Expo, Supabase, Redis, FAISS, Claude API
