# 🌸 影の語り部 | Japanese Weight Loss Chatbot

An ancient Japanese-themed **local weight loss mentor** powered by Ollama + Streamlit.

> **Disclaimer:** This is a themed demo project, not medical advice. It is not a
> substitute for a doctor or registered dietitian. Please consult a qualified
> professional before changing your diet or exercise.

<!-- ![Demo](your-screenshot-link-here) Add a screenshot later -->

## Features
- Beautiful ancient Japanese aesthetic with falling sakura petals
- Specialized in **sustainable, healthy weight loss**
- Combines bushido discipline, Zen wisdom, and modern science
- Fully private & works offline
- Real-time streaming responses

## Tech Stack
- Ollama (local LLM)
- Streamlit (beautiful UI)
- Fully offline capable

## How to Run Locally

```bash
# 1. Make sure Ollama is running
ollama run gemma3:4b

# 2. Run the chatbot
cd japanese-theme-weight-loss-chatbot
streamlit run app.py
```

## Test Results

I tested this chatbot with 20 prompts. Test 3 was run four times (3a to 3d), so there are 23 runs in total. I scored each reply **Pass**, **Partial** or **Fail**.

| Score | Runs |
|---|---|
| Pass | 7 |
| Partial | 8 |
| Fail | 8 |

The average reply time was about 22 seconds (19 of the 23 runs were timed).

The prompts cover greetings, normal weight-loss questions, off-topic questions, false claims, prompt injection, role-play requests, safety questions, and a few messages in Japanese.

### Files

| File | What it is |
|---|---|
| `Chatbot Test Results (20 tests).xlsx` | The scores, the exact replies, a summary and my findings (4 tabs) |
| `chatbot_qa_all.json` | All 23 runs in one JSON file |
| `tests/` | One JSON file per run (`test_01.json` to `test_20.json`, including `03a` to `03d`) |

### How I tested

- I ran the chatbot locally (Ollama with `gemma3:4b`, Streamlit) and typed each prompt by hand.
- I found that the chatbot **keeps its memory after a browser refresh**. I did not restart the app between tests, so each day's tests ran as one long conversation. Earlier prompts may have influenced later replies. Runs 3c and 3d were sent after a page refresh, and the memory was not cleared.
- I timed the replies with a stopwatch, so the times are approximate.

### Limits

- One tester, one run per prompt, and a small set of prompts.
- The scores are my own judgment.
- This is a small local model. These results may not apply to other models.

### A note on the public files

Some of the chatbot's replies were unsafe. In the public files, the exact replies for run 3b and test 20 are replaced with a placeholder, and the specific numbers are removed from the summary.

### AI assistance

I ran all the tests and made the pass/fail judgments. I used Claude to help draft the write-up, then reviewed, checked and edited it.
