# FoodHub Responsible AI Chatbot

**In one sentence:** A customer-support chatbot for a food-delivery platform that answers questions from a live order database — and checks both the question and its own answer before it replies.

| | |
|---|---|
| **Type** | Course project — UT Austin Post Graduate Program in Generative AI for Business Applications |
| **Course** | Responsible Generative AI Solutions |
| **Result** | 60 / 60 |
| **Tools** | GPT-4o-mini · LangChain SQL Toolkit · SQLite · SQLAlchemy · pandas · Gradio |
| **Built in** | Visual Studio Code / Google Colab |

## The problem
A chatbot that sounds confident is not the same as one you can trust. FoodHub needed automated customer query resolution that pulls *real* order details, answers accurately and politely, refuses or escalates when it should, and cannot be tricked into unsafe or off-topic answers.

## What I built
- A chatbot using **GPT-4o-mini** with a **LangChain SQL agent** connected to a **SQLite** food-delivery database, so answers use real-time order details instead of made-up ones
- **Session memory**, so the conversation keeps context across questions
- **LLM-based input and output guardrails** — the model self-checks the incoming question and its draft answer before responding, including protection against prompt injection
- **Fallback handling and human escalation** when the bot should not answer on its own
- A **Gradio** user interface
- Tested against 4 required queries, including total revenue for the top 5 restaurant types in Jan 2024 and top restaurants by ratings in California

## Result
Scored **60/60**. The chatbot answered from the live database, applied guardrails on both sides of the conversation, and escalated instead of guessing.

*Note on accuracy: the guardrails are LLM-based self-checks. There is no separate judge model or numeric guardrail score in this project — do not describe it that way.*

## What I learned
- Connecting an LLM to live data is where most of the real work is — the model is the easy part
- Responsible AI is a design step, not a final check: guardrails, fallbacks, and escalation have to be built in from the start
- "Trust is the product" — a support bot is only useful if a customer (and a business) can rely on its answers

## What I would do next
- Add logged guardrail decisions so a QA team can audit *why* answers were blocked or escalated
- Add a small evaluation set of tricky / adversarial questions and track pass rate over time

## Files to add here before publishing
- [ ] Cleaned notebook or `.py` file — **no API keys anywhere in the file or its history**
- [ ] Screenshot of the Gradio chat answering a real order question
- [ ] Screenshot of a guardrail blocking or escalating a question
