# Hi, I'm Heet

I'm a third-year BTech student in AI & Machine Learning in Mumbai (2024-2028). I build LLM and RAG tools in Python, mostly for messy documents, and I test them on data they've never seen.

I'm looking for an **internship** in GenAI, AI automation or fintech, in Mumbai or remote. I can start **now or in Summer 2027**.

## Main project: BidLens

**BidLens checks government tender bids and shows the proof for every flag.** AI reads the documents, plain code applies the rules, and the officer makes the decision.

**[Try the live demo](https://sih26100-hjclqmbsdcxkhnr3kgypz5.streamlit.app/)** | **[See the code](https://github.com/HeetHappysoul/SIH26100)**

[![A forged turnover figure, found by BidLens and highlighted in the document](https://raw.githubusercontent.com/HeetHappysoul/SIH26100/main/docs/images/proof.jpg)](https://sih26100-hjclqmbsdcxkhnr3kgypz5.streamlit.app/)

- **Tested blind, three times.** Each test used 30 new made-up bidders and frozen code. It got 17 right, then 25, then 28. A regex baseline got 11 on the last one.
- **What went wrong first.** In test 1 the AI copied almost everything correctly, but my code couldn't read "250 Lakh rupees".
- **No bad bidder was passed as safe** in any test. The last two tests caught all 13 planted faults.
- **284 automated tests**, CI on Windows and Linux, offline OCR for scans, and a Docker image.

All the bidders are synthetic, so I expect real documents to be harder. Python, Gemini, LangGraph, Pydantic, Streamlit, SQLite.

## Other AI projects

### [RAG_Search](https://github.com/HeetHappysoul/RAG_Search) (working prototype)

Answers questions about long financial PDFs, using only the document's text. I wrote it without LangChain so I could measure each step.

On 50 unseen questions, each asked two ways, my first version found the right passages 45 times out of 100. The current one finds them 88 times, and plain keyword search 74. **I haven't measured the final answers yet.** Python, FastAPI, ChromaDB, Gemini.

### [Ultron](https://github.com/HeetHappysoul/ULTRON) (working prototype)

A voice assistant for Windows. Hold a key or say "Ultron", and it opens and closes apps, types into text boxes, clicks things on the screen by name, searches the web and sets timers. Speech recognition runs offline on the CPU. Risky actions ask first, and it refuses to click Delete or Buy.

In its latest blind test, with clear computer-generated voices, it got 68 of 100 commands right and asked before acting on 20 more. It never acted on ordinary talk.

I then stress-tested it to find where it lagged. A click on a page with 12,000 links and buttons went from 0.72 to 0.08 seconds, because it now reads the screen while you're still talking. 788 automated tests. Python, Moonshine, Windows UI Automation.

## Also built

- **Stock market alerts:** a Python pipeline on AWS that fetches market data, runs calculations and sends the results to Telegram.
- **[Hehank](https://hehank.hehank-store.workers.dev/):** a live online store for a silver jewellery business, on Cloudflare Workers.

## Experience

**Automation Engineer Intern, Scale Premier** (March-June 2026): connected the OpenAI, Claude and Gemini APIs to workflows for client businesses, tested REST APIs, fixed JavaScript inside the workflows, and built reusable n8n templates.

## Tools I use

- **AI:** Gemini, OpenAI and Claude APIs, LangGraph, RAG, ChromaDB
- **Code:** Python, SQL, JavaScript, FastAPI, Pydantic, Streamlit, pytest
- **Running it:** Docker, GitHub Actions, AWS, Cloudflare Workers, n8n

## How I work

I test on data the code has never seen, and I publish the weak results as well as the good ones.

[LinkedIn](https://www.linkedin.com/in/heet-deriya-8585351b7/)
