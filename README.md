![Umang Singh · Aerospace Engineering and AI/ML](./flight.svg)

I’m a **B.Tech Aerospace Engineering** student at **KIIT University**, Bhubaneswar. I’m currently studying [**Artificial Intelligence and Machine Learning**](https://www.masaischool.com/iit-patna/ai-ml) through **Masai** and **Vishlesan i-Hub, IIT Patna**.

I use Python to explore two questions. How do we choose a model for a real application? And how do we find the cases where our code fails?

[**LinkedIn ↗**](https://www.linkedin.com/in/umang-singh-746a50431/) &nbsp; · &nbsp; [Repositories](https://github.com/umangsingh0907-ui?tab=repositories) &nbsp; · &nbsp; [AdversaryForge](#adversaryforge)

## Swiggy Care Copilot

*“My order arrived, but the drinks are missing.”*

I built a food delivery support simulator that routes messages like this to one of six queues, retrieves the relevant policy and flags orders for human review. It runs on synthetic data.

[![UGP3ICE menu, order tracking and support chat](./inside.svg)](https://swiggy-care-copilot-live-1.onrender.com/)

**[Try the demo ↗](https://swiggy-care-copilot-live-1.onrender.com/)** &nbsp; · &nbsp; [Web app](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live) &nbsp; · &nbsp; [Models and evaluation](https://github.com/umangsingh0907-ui/swiggy-care-copilot)

**Model selection.** MiniLM with an MLP scored 0.978 macro-F1 on the test set. I chose TF-IDF with logistic regression (0.950) for routing because it skips the sentence embedding step. [Compare the classifiers](https://github.com/umangsingh0907-ui/swiggy-care-copilot/blob/main/docs/text_report.md).

**Database design.** I built the [PostgreSQL database on Neon](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live#database-design) and connected it to FastAPI on Render. I separated 4,000 sample orders from new demo orders, indexed order history by owner and time, and stored chat history in JSONB.

<details>
<summary>Opening the demo for the first time</summary>

Render may take a minute to start. Choose **New here? Create account** on the UGP3ICE sign-in page. Use fictional details and a unique demo password.

![UGP3ICE sign-in and registration screens](./demo.svg)

</details>

## AdversaryForge

I contributed to a team project that helps competitive programming authors test their problems. AdversaryForge compares C++ and Python solutions, generates inputs within the problem constraints and shrinks failing cases so the author can reproduce a bug.

[**Explore the project**](https://github.com/sushimwork/adversaryforge) &nbsp; · &nbsp; [My contributions](https://github.com/sushimwork/adversaryforge/commits?author=umangsingh0907-ui)

## Tools I use

`Python` · `scikit-learn` · `XGBoost` · `FastAPI` · `PostgreSQL` · `C` · `HTML`

<details>
<summary>GitHub activity · 47 project commits · 1–29 December 2026</summary>

| [Care Copilot · Models](https://github.com/umangsingh0907-ui/swiggy-care-copilot/commits?author=umangsingh0907-ui) | [Care Copilot · Web app](https://github.com/umangsingh0907-ui/swiggy-care-copilot-live/commits?author=umangsingh0907-ui) | [AdversaryForge](https://github.com/sushimwork/adversaryforge/commits?author=umangsingh0907-ui) |
| :---: | :---: | :---: |
| **31** | **13** | **3** |

</details>
