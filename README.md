# Chinmay Aswale

I'm a final year computer engineering student in Pune, and I build AI systems. Mostly that means RAG, agents, constrained decoding and LLM evaluation. I graduate in August 2027 and I'm looking for AI engineer roles.

A model's output is a guess until something checks it. A lot of my work is the checking: citations you can open, tests that can reject an idea, a person in the loop when confidence is low.

[LinkedIn](https://www.linkedin.com/in/chinmay-aswale333) · [Email](mailto:poly.chinmay@gmail.com) · [ORCID](https://orcid.org/0009-0007-3912-4632)

## Projects

### [CHAINRING](https://github.com/poly-chinmay/chainring)

`Python, FastAPI`

Finds groups of accounts that may be running crypto pump and dumps, and hands them to an analyst to review. On simulated markets with uneven event turnout, the standard statistical test reaches 0.28 precision. Ours reaches 0.995, and pays for it in recall, which drops to 0.31. We also expected message data to help. It didn't in any of 45 runs, and the repo says so. This is my capstone, and I lead the technical side of a 10 person team.

### [Ghost.ai](https://github.com/poly-chinmay/antigravity-video)

`Rust, Tauri, React`

A desktop video editor you can instruct in plain English. The LLM proposes an edit plan and never touches the timeline itself. Rust code validates the plan, simulates it on a copy, then runs it or rolls back.

### [tsjacket](https://github.com/poly-chinmay/tsjacket)

`Python, PyTorch`

Constrained decoding for LLMs. The idea is to compile a JSON Schema into rules about which tokens are allowed next, and to score how hard the model pushed against them. Early version, and I'm still working on the sampling loop.

### [Order book engine](https://github.com/poly-chinmay/order-book-engine)

`C++17`

A limit order book with strict price-time priority. The same input always gives the same trade log, and a fuzzer checks seven invariants after every event.

### [Support triage agent](https://github.com/poly-chinmay/employwise-support-agent)

`JavaScript`

Sorts HR support tickets with plain rules, no LLM. Payroll problems and anything under 0.75 confidence go to a person.

## Not on GitHub yet

- **Annual Report Forensics**, a RAG system over Indian company filings. It combines BM25 and vector search with reranking, cites the page behind each answer, and is scored with Ragas.
- **Two fine tuned 7B models.** Mistral on 14,500 Indian court judgments (ROUGE-L 0.41 to 0.63), and Llama 2 on 8,200 supply chain questions (accuracy 61% to 84%), quantised and served on AWS Lambda.
- **Five Qwen agents** running locally on Ollama that review each other's calls before one of them decides.

## Experience

| Role | When | What I did |
|---|---|---|
| Contract software developer | Since Oct 2026 | Rebuilt the backend of a fire safety monitoring platform in Go, PostgreSQL and MQTT, taking fault reports from ESP32 devices |
| AI Training Intern, Deccan AI | Dec 2025 to Apr 2026 | Red teamed LLMs on coding tasks and wrote corrected answers used as training data |
| Business Head, Ceres Canopus | Dec 2023 to Mar 2026 | Signed 7 clients, and built an XGBoost model on factory records that ran for 6 months |

The factory model hit a ceiling because workers were logging the wrong breakdown reasons. More tuning wouldn't have fixed that. Better data entry would.

## Tools

Python, Go, SQL, C++ and Rust. PyTorch, LangChain, FastAPI, PostgreSQL with pgvector, Redis. Docker, GitLab CI, GitHub Actions, AWS Lambda and Azure.

Codeforces 1430 (Specialist). Also a certified barista.
