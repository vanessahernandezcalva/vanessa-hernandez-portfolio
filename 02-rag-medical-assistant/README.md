# RAG Medical Assistant

**In one sentence:** A retrieval-augmented generation (RAG) system that gives healthcare professionals quick answers grounded in trusted medical manuals — instead of answers a model makes up.

| | |
|---|---|
| **Type** | Course project — UT Austin Post Graduate Program in Generative AI for Business Applications |
| **Course** | Business Applications with LLMs |
| **Result** | 59 / 60 |
| **Tools** | ChromaDB / FAISS · text-embedding-ada-002 · Groq Llama 3.3-70b · Gemini 2.0 Flash · RAGAS · LangChain · PyPDFLoader · tiktoken |
| **Built in** | Visual Studio Code / Google Colab |

## The problem
Healthcare professionals face information overload and slow access to trusted medical knowledge. A plain LLM can answer fast, but in a high-stakes setting a fast, confident, *wrong* answer is worse than no answer. The answers had to come from a trusted source, and that had to be provable.

## What I built
- A RAG pipeline from a **Medical Diagnosis Manual**: loaded and preprocessed with PyPDFLoader, split into overlapping chunks with token counting (tiktoken)
- Embedded the chunks with **text-embedding-ada-002** and stored them in a **vector database (ChromaDB / FAISS)**, retrieving the **top 5** most relevant passages per question
- Compared a **base prompt** against a **prompt-engineered** version, using **Groq Llama 3.3-70b** and **Gemini 2.0 Flash**
- Tested on **4 patient queries and 3 edge cases**
- Evaluated with **RAGAS and LLM-as-a-Judge** on groundedness, answer relevance, and context precision

## Result
Scored **59/60**. In the LLM-as-a-Judge evaluation, the RAG system rated **High / High**, compared with **Low–Medium** for the base LLM answering without retrieval — the grounding in the manual is what made the difference.

*Note on accuracy: this project does not use a reranker — do not describe it that way.*

## What I learned
- RAG works because it changes the model's job: from "remember medicine" to "read this trusted passage and answer from it"
- Evaluation is not optional in high-stakes AI — you need a method (here, RAGAS + LLM-as-a-Judge), not a feeling that the answers "look good"
- Chunking and retrieval quality decide answer quality long before the model sees the question

## What I would do next
- Test with a larger, messier set of clinician questions, including questions the manual cannot answer — and measure how often the system correctly says so
- Add source citations to every answer so a clinician can verify the passage in one click

## Files to add here before publishing
- [ ] Cleaned notebook or `.py` file — **no API keys anywhere in the file or its history**
- [ ] Screenshot of a question, the retrieved passages, and the grounded answer
- [ ] Screenshot or table of the RAGAS / LLM-as-a-Judge evaluation results
