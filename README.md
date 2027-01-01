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
- **355 automated tests**, CI on Windows and Linux, offline OCR for scans, and a Docker image.

All the bidders are synthetic, so I expect real documents to be harder. Python, Gemini, LangGraph, Pydantic, Streamlit, SQLite.

## Other AI projects

### Shield

**A PDF can show one number and give an AI another. Shield compares the two.** It reads the page with OCR, compares that with the text stored in the file, and a small model I trained ranks each difference. A person decides.

**[See the code](https://github.com/HeetHappysoul/shield-pdf)**

- **Scans.** In a blind test on 225 made-up scans, it flagged 83 of 90 changed files and wrongly marked 9 of 135 honest ones as serious. 61 more honest files got "needs a look".
- **What went wrong.** A review found that a small picture pasted over a number in a normal PDF got past it. I had only thought of scans, and so had my tests.
- **After the fix.** In a new blind test on 200 normal PDFs, it marked 75 of 100 changed files as serious. The version before got 0. It wrongly marked 1 of 100 honest files, and 31 more need a look.
- **Still weak at units.** It mostly misses a small change such as "kg" to "t".

193 automated tests. Python, OCR, scikit-learn.

### Promise Checker

**Managers give targets on earnings calls. This checks whether they met them.** It reads the calls of listed Indian companies, finds each promise with a number, looks up what the company reported later, and shows both quotes side by side.

**[See the results](https://heethappysoul.github.io/RAG_Search/)** | **[See the code](https://github.com/HeetHappysoul/RAG_Search)**

In two blind tests on 17 companies it had never seen, it got 57 of 108 promises right and wrongly said once that a company missed one. My earlier RAG version got 36 right and made that mistake 6 times. **AI wrote the answer key, and no person has checked it yet.** It is weak at debt targets, and it leaves most real misses undecided or doesn't find them.

The AI has to quote the filing, and plain code works out the verdict. 271 automated tests. Python, Gemini, PostgreSQL with pgvector, MCP.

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

- **AI:** Gemini, OpenAI and Claude APIs, LangGraph, RAG, MCP, pgvector, ChromaDB, scikit-learn, OCR
- **Code:** Python, SQL, JavaScript, PostgreSQL, FastAPI, Pydantic, Streamlit, pytest
- **Running it:** Docker, GitHub Actions, AWS, Cloudflare Workers, n8n

## How I work

I test on data the code has never seen, and I publish the weak results as well as the good ones.

[LinkedIn](https://www.linkedin.com/in/heet-deriya-8585351b7/)
