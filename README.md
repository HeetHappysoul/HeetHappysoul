# Hi, I'm Heet

I'm a third-year BTech student in AI & Machine Learning in Mumbai (2024-2028). I like building tools that take a messy manual job and make it run reliably.

I'm looking for a **Summer 2027 internship** in GenAI, AI automation or fintech, in Mumbai or remote.

## Main project: BidLens

**BidLens checks government tender bids and shows the proof for every flag.** AI reads the documents, plain code applies the rules, and the officer makes the decision.

**[Try the live demo](https://sih26100-hjclqmbsdcxkhnr3kgypz5.streamlit.app/)** | **[See the code](https://github.com/HeetHappysoul/SIH26100)**

[![A forged turnover figure, found by BidLens and highlighted in the document](https://raw.githubusercontent.com/HeetHappysoul/SIH26100/main/docs/images/proof.jpg)](https://sih26100-hjclqmbsdcxkhnr3kgypz5.streamlit.app/)

- **Tested blind, three times.** Each test used 30 new synthetic bidders and frozen code. It got 17 right, then 25, then 28. In the last test, 12 bidders sent scans.
- **Careful by design.** The last two tests caught all 13 planted faults. No test showed a bad bidder as safe.
- **Built to be checked.** 284 automated tests, CI on Windows and Linux, and a Docker image.

All the data is synthetic, and this is a personal project. Python, Gemini, LangGraph, Pydantic, Streamlit, SQLite.

## Other projects

**[RAG_Search](https://github.com/HeetHappysoul/RAG_Search)** (working prototype): answers questions about long financial PDFs, using only the document's text. On 50 unseen questions, vector search with re-ranking found the evidence for 45, or 43 when they were reworded. The accuracy of the AI's answers isn't measured yet. FastAPI, ChromaDB, Gemini.

**[ULTRON](https://github.com/HeetHappysoul/ULTRON/tree/main)** (in progress): a Windows desktop assistant in Python. It turns typed commands into checked, step-by-step actions and shows the plan before anything runs. 216 automated tests. Offline speech-to-text is being tested.

## Experience

**Automation Engineer Intern, Scale Premier** (March-June 2026): built reusable n8n workflow templates, connected OpenAI, Claude and Gemini APIs, and debugged workflow logic in JavaScript.

## Tools I use

Python, JavaScript, SQL, n8n, Gemini API, LangGraph, Pydantic, Streamlit, FastAPI, pytest, Docker, GitHub Actions, AWS, Cloudflare Workers

## How I work

I build with AI coding tools and say so. I choose the problem, set the rules and make the decisions. Tests must pass before anything is merged, and I publish the weak results as well as the good ones.

[LinkedIn](https://linkedin.com/in/heet-deriya-8585351b7)
