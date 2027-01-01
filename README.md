![Umang Singh · Aerospace Engineering and AI/ML](./orbit.svg)

I’m a **B.Tech Aerospace Engineering** student at **KIIT University**, Bhubaneswar. I’m currently studying [**Artificial Intelligence and Machine Learning**](https://www.masaischool.com/iit-patna/ai-ml) through **Masai** and **Vishlesan i-Hub, IIT Patna**.

I build tools that help people check evidence and make decisions. My work spans **machine learning, information retrieval and full-stack development**, from comparing classifiers to deploying the web apps that use them.

[**LinkedIn ↗**](https://www.linkedin.com/in/umang-singh-746a50431/) &nbsp; · &nbsp; [AETHER AI](#aether-ai) &nbsp; · &nbsp; [Swiggy Care Copilot](#swiggy-care-copilot) &nbsp; · &nbsp; [AdversaryForge](#adversaryforge) &nbsp; · &nbsp; [Skills](#skills) &nbsp; · &nbsp; [All repositories](https://github.com/umangsingh0907-ui?tab=repositories)

## AETHER AI

**Deep research and decision analysis** &nbsp; · &nbsp; Solo project for Quackathon &nbsp; · &nbsp; UGP3ICE

I built AETHER to answer a question I kept running into during research. **Which conclusions come from the sources, and which depend on my assumptions?**

[![Animated AETHER preview. Lowering an assumed rate from 80% to 40% changes the projected drop in fuel use from 12% to 6%.](./aether.svg)](https://aether-ai-quackathon.onrender.com/)

**[Try the live demo ↗](https://aether-ai-quackathon.onrender.com/)** &nbsp; · &nbsp; [Source code](https://github.com/umangsingh0907-ui/AETHER-AI) &nbsp; · &nbsp; [Narrated tour · 3:10](https://github.com/umangsingh0907-ui/AETHER-AI/raw/refs/heads/main/docs/aether-feature-tour.mp4) &nbsp; · &nbsp; [All features](https://github.com/umangsingh0907-ui/AETHER-AI#feature-guide)

`JavaScript` `Node.js` `SQLite` `Python` `FLAN-T5` `Produck MCP` `Docker` `Render`

| Research question | What I built |
| --- | --- |
| Where did this answer come from? | A **Produck MCP** integration for Exa, Tavily, OpenAlex and Wikipedia. AETHER ranks passages, links claims to numbered citations and keeps the sources available for follow-ups. |
| Did the claim change? | **Claim Mutation Tracker** highlights differences in figures, units, dates and certainty. **Evidence Radar** groups related passages from saved research. |
| What could change my mind? | **Challenge Mode** looks for counterevidence. A **decision stress test** removes one publisher at a time and recalculates the weighted recommendation. |
| How sensitive is the result? | **Butterfly Effect Engine** models a chain of editable assumptions. **What-If Lab** charts break-even costs and tests changes in usage. |

<details>
<summary><strong>More features and how to try the animation yourself</strong></summary>

Open **Explore a cited report → Simulate → Run scenario**. Move the final rate from 80% to 40%. The sources stay fixed while the projected drop in fuel use halves. This is an illustrative calculation using saved evidence and requires no key.

- **Research tools** include local step-by-step reasoning, comparisons, source timelines, freshness checks, publisher grouping and evidence balance.
- **Personalization** includes passage feedback, reranking, opportunity discovery, deadline checks and a preparation plan.
- **Saved research** supports report comparisons, cited exports and PDF printing. The server also handles per-browser quotas, caching and connection recovery.

[Technical guide](https://github.com/umangsingh0907-ui/AETHER-AI/blob/main/docs/technical-guide.md) · [Research checks](https://github.com/umangsingh0907-ui/AETHER-AI/blob/main/research-checks.mjs)

</details>

## Swiggy Care Copilot

**Food delivery support simulator** &nbsp; · &nbsp; Two connected repositories &nbsp; · &nbsp; Synthetic data

*“My order arrived, but the drinks are missing.”* I built the ordering app and the models that route the complaint, retrieve the relevant policy and flag refund risk for human review.

[![Swiggy Care Copilot animated preview of the menu, tracking, support chat, sign-in and registration screens](./care.svg)](https://swiggy-care-copilot-live-1.onrender.com/)

**[Try the simulator ↗](https://swiggy-care-copilot-live-1.onrender.com/)** &nbsp; · &nbsp; [Web app repository](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live) &nbsp; · &nbsp; [ML repository](https://github.com/umangsingh0907-ui/swiggy-care-copilot)

### [01 · Web app and order tracking](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live)

`FastAPI` `PostgreSQL` `Neon` `ONNX Runtime` `JavaScript` `Render`

I connected the menu, order tracker and support chat to a FastAPI backend. In [PostgreSQL on Neon](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live#database-design), I separated 4,000 sample orders from new demo orders, indexed order history by owner and time, and stored chat history in JSONB.

### [02 · Machine learning and evaluation](https://github.com/umangsingh0907-ui/swiggy-care-copilot)

`Python` `scikit-learn` `TF-IDF` `Logistic regression` `MiniLM` `XGBoost`

I evaluated ticket routing, refund risk and policy retrieval using a synthetic dataset with **900 tickets, 4,000 orders and 12 policies**.

| Task | Reported result | Evaluation |
| --- | --- | --- |
| Route tickets to six queues | **0.9500 macro-F1** · TF-IDF + logistic regression | [Classifier comparison](https://github.com/umangsingh0907-ui/swiggy-care-copilot/blob/main/docs/text_report.md) |
| Flag refund risk for review | **0.7728 ROC AUC** · XGBoost | [Model comparison](https://github.com/umangsingh0907-ui/swiggy-care-copilot/blob/main/docs/modelling_report.md) |
| Retrieve the relevant policy | **10 of 12** queries returned the right policy first | [Retrieval tests](https://github.com/umangsingh0907-ui/swiggy-care-copilot/blob/main/docs/rag_report.md) |

**Why I chose the simpler classifier.** MiniLM with an MLP scored 0.9779 macro-F1. I deployed TF-IDF with logistic regression because it avoids computing sentence embeddings for each ticket. I used the test set during model selection, so these results may be optimistic.

<details>
<summary><strong>Open the simulator and view both screenshot sets</strong></summary>

Render may take a minute to wake up. Choose **New here? Create account** and use fictional details with a unique demo password.

![Sign in and registration](./demo.svg)

![Menu, order tracking and support chat](./inside.svg)

</details>

## AdversaryForge

I contributed to a team project that helps competitive programming authors test their problems. AdversaryForge compares C++ and Python solutions, generates inputs within the problem constraints and shrinks failing cases so the author can reproduce a bug.

[**Explore the project**](https://github.com/sushimwork/adversaryforge) &nbsp; · &nbsp; [My contributions](https://github.com/sushimwork/adversaryforge/commits?author=umangsingh0907-ui)

## Skills

| Area | Tools and techniques |
| --- | --- |
| Languages and web | Python · JavaScript · C · SQL · HTML · CSS |
| Machine learning | scikit-learn · XGBoost · MiniLM · FLAN-T5 · ONNX Runtime |
| Search and evaluation | TF-IDF · Semantic retrieval · Passage ranking · Macro-F1 · ROC AUC |
| Backend and data | Node.js · FastAPI · PostgreSQL · SQLite · Neon · REST APIs · MCP |
| Delivery and testing | Docker · Render · GitHub · Regression tests · Differential testing |

<details>
<summary>GitHub activity · 47 project commits · 1–29 December 2026</summary>

| [Care Copilot · Models](https://github.com/umangsingh0907-ui/swiggy-care-copilot/commits?author=umangsingh0907-ui) | [Care Copilot · Web app](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live/commits?author=umangsingh0907-ui) | [AdversaryForge](https://github.com/sushimwork/adversaryforge/commits?author=umangsingh0907-ui) |
| :---: | :---: | :---: |
| **31** | **13** | **3** |

</details>
