# 🎬 YouTube Video Explorer - A RAG System

Ask any YouTube video a question in plain English and get an answer **grounded in the actual transcript**, complete with clickable timestamps that jump you to the exact moment.

This project builds a full **Retrieval-Augmented Generation (RAG)** pipeline from scratch - the same technique behind ChatGPT's document features and tools like Perplexity. It was created as a hands-on workshop for the university AI Club to teach the core ideas behind modern AI applications.

---

## What it does

You paste a YouTube link or video ID, and the app:
1. Fetches the video's transcript
2. Breaks it into searchable passages
3. Lets you ask questions about it in natural language
4. Answers using **only** what's actually in the video - and tells you when something isn't covered, instead of making it up
5. Shows the exact source passages with clickable timestamps

---

## The RAG pipeline

**Fetch → Chunk → Embed → Store → Retrieve → Generate**

| Step | What happens | Concept |
|------|-------------|---------|
| **Fetch** | Pull the video's transcript with timestamps | Source of truth |
| **Chunk** | Group tiny fragments into meaningful passages (with overlap) | Data preparation |
| **Embed** | Convert each chunk into a vector that captures its meaning | Embeddings |
| **Store** | Save the vectors in a vector database | Vector databases (Chroma) |
| **Retrieve** | Find the chunks closest in meaning to the question | Semantic search |
| **Generate** | Have an LLM answer using only the retrieved chunks | Grounding / anti-hallucination |

---

## Tech stack

- **Environment:** Google Colab (browser-based, no local install)
- **Transcripts:** `youtube-transcript-api`
- **Embeddings:** `sentence-transformers` (`all-mpnet-base-v2`)
- **Vector database:** `chromadb` (in-memory)
- **LLM (generation):** Groq API (`openai/gpt-oss-20b`)
- **Interface:** Gradio

---

## Features

- 🔎 **Semantic search** - finds relevant content by *meaning*, not keyword matching
- 🛡️ **Grounded answers** - the AI answers only from the transcript, reducing hallucination
- ⏱️ **Clickable timestamps** - jump straight to the moment in the video
- 🎚️ **Adjustable chunk size** - experiment with how the transcript is split
- 🗂️ **View stored chunks** - peek inside the vector database
- 📺 **Interactive player** - timestamps jump the embedded video straight to the moment
- 📚 **Video library** - switch between videos you've already loaded instantly
- 📊 **Video Insights** - chunk stats, a heatmap of which parts of the video answers come from, and match scores for each question
- 💾 **Transcript caching** - saved as JSONL after the first fetch, so videos aren't re-downloaded
- 🧪 **Built-in experiments** - try your own questions and adjust retrieval settings

---

## How to run it

1. Open the notebook in **Google Colab**
2. Get a free API key from [console.groq.com](https://console.groq.com)
3. In Colab, click the **🔑 (key) icon** → add a secret named **`GROQ_API_KEY`** with your key as the value → enable **Notebook access**
4. Run the cells from top to bottom
5. In the app that appears, paste a YouTube link or video ID (a video with captions) and start asking questions

> **Note:** the API key is never stored in the notebook - it's read securely from Colab Secrets via `userdata.get('GROQ_API_KEY')`.

---

## Troubleshooting

**"RequestBlocked" / transcript won't fetch:** YouTube sometimes blocks the IP address that Google Colab is running on (cloud IPs are distrusted, and repeated fetches during testing can trigger it). If this happens:
- **Restart the runtime** to get a fresh IP - in Colab, go to **Runtime → Disconnect and delete runtime**, then reconnect and run again. Waiting a minute or two before retrying also helps.
- **Or use a pre-fetched transcript** - the notebook caches each transcript as a JSONL file after the first successful fetch, so it doesn't re-download the same video. You can also load a previously saved transcript file instead of fetching live.
- Switching from shared/campus Wi-Fi to **mobile data** can also help, since it gives a different IP.

This mostly comes up during heavy testing (fetching the same video repeatedly); a single fetch of a new video is far less likely to be blocked.

---

## Concepts demonstrated

This project is a practical introduction to:
- **Embeddings** - representing meaning as numbers
- **Semantic search** - retrieving by meaning instead of keywords
- **Vector databases** - storing and searching embeddings efficiently
- **Grounding** - anchoring an LLM's answers to real source material to prevent hallucination
- **Practical engineering** - caching, pinned dependencies, and a usable interface

---

## About

Built for a university AI Club workshop to give students hands-on experience building a real RAG system - from raw transcript to a working, grounded question-answering app.
