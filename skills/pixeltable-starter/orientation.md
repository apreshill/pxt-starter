# Orientation: Pixeltable Starter Kit

## What does this app do?

This app lets you build a searchable, multimodal knowledge base — upload documents, images, and videos, and the app automatically processes and indexes every file. You can search across all file content (more here) with a single query, or chat with an AI agent that draws on the full knowledge base to answer questions.

The app enables three user actions:

- **Upload files** — Drop in a PDF, a photo, or a video. The app automatically processes it: chunks documents, generates thumbnails, extracts video keyframes, transcribes audio.
- **Search everything** — Type a query and get results across all your uploaded content — text, images, and video frames — ranked by similarity.
- **Chat with an AI** — Ask questions in a chat interface. The AI agent searches your uploaded content, calls tools, and answers using what it finds.

Everything in this repo exists to make those three user actions work.

---

## The project at a glance

```
📁 pxt-starter/
├ 📄 README.md                    # 00 — Start here: what the app does and how to run it
├ 📁 backend/
│ ├ 📄 setup_pixeltable.py        # 01 — The pipelines: defines what happens when files are uploaded
│ ├ 📁 routers/                   # 02 — The wiring: connects user clicks to the pipelines
│ ├ 📄 config.py                  # 03 — The settings: which models, which prompts, which file types
│ ├ 📄 functions.py               # 03
│ ├ 📄 main.py                    # 03
│ └ 📄 models.py                  # 04 — The data contracts: how the frontend and backend agree on shapes
├ 📁 frontend/                    # 05 — The UI: what users see and click
├ 📁 orchestration/               # 06 — Batch mode: process files in bulk without the web app
└ 📁 deploy/                      # 07 — Going live: deploy the app to cloud infrastructure
```

---

## What does Pixeltable do?

Building a multimodal app usually means assembling a lot of infrastructure yourself:

- 🔧 Pipeline scripts per file type (chunk PDFs, extract frames, transcribe audio)
- 🔧 A background job queue (Celery, Redis, or similar)
- 🔧 Embedding generation and index management as separate services
- 🔧 Orchestration logic to make sure steps run in the right order

Pixeltable is a database where you can skip all of that. Here's what it looks like in practice:

- ✅ `setup_pixeltable.py` in this repo is ~380 lines. It defines every pipeline for documents, images, videos, and an 8-step AI agent. That one file *is* the data layer.
- ✅ When a router calls `table.insert()` (e.g. in `backend/routers/data.py`), the chunking, embedding, transcription, and indexing run as part of the insert. No scripts, no queue, no workers.
- ✅ Images, video, audio, and documents are column types—you store them in a table the same way you'd store a string or an integer.
- ✅ Search indexes are defined in the schema, not managed as a separate service.

> **Does the mental model click?**
> 1. "Oh—it's like a SQL database, but columns can run Python functions, and you can store images, video, and documents directly in it."
> 2. "Not really. Walk me through what happens when I upload a video."

<details>
<summary>What happens when you upload a video</summary>

You pick a video in the browser and hit upload. Here's the full chain, triggered by one insert:

1. The router saves the file to `backend/data/` and calls `table.insert()` with the file path.
2. Pixeltable sees the new row and fires computed columns in order:
   - A thumbnail gets generated and stored.
   - A `FrameIterator` view produces one new row per keyframe—one row becomes many.
   - Each keyframe gets a CLIP embedding, making it searchable by text description.
   - A computed column extracts the audio track.
   - Whisper transcribes the audio in 30-second chunks.
   - A `StringSplitter` view breaks transcriptions into sentences.
   - Each sentence gets an embedding, making it searchable by meaning.
3. None of this required a pipeline script, a background worker, or any orchestration code. You declared the schema once. The insert did the rest.

That's the idea. The whole app is this pattern repeated for documents, images, and chat—plus an 8-step agent reasoning chain that works the same way.

</details>

---

## How does the app work?

Pick any questions below, or type `all` to see everything.

<details>
<summary>Where does the code run?</summary>

On your computer. When you run `python main.py`, it starts a local web server at `http://localhost:8000`. The frontend (started separately with `npm run dev`) runs at `http://localhost:5173`. Both run on your laptop—nothing is deployed anywhere.

</details>

<details>
<summary>Where do uploaded files go?</summary>

To a `backend/data/` folder on your machine. The router saves the file there, then tells Pixeltable about it by inserting a row.

</details>

<details>
<summary>Where are Pixeltable tables stored?</summary>

Pixeltable manages its own storage locally (by default in `~/.pixeltable/`). Tables, computed results, indexes—all stored and managed by Pixeltable. You don't configure a separate database.

</details>

<details>
<summary>Where does the compute happen?</summary>

Also on your machine. When a row is inserted, Pixeltable runs the processing—chunking, embedding, transcription, LLM calls—using your local CPU/GPU and your API keys (for Claude, OpenAI Whisper, etc.).

</details>

<details>
<summary>How do I manage dependencies?</summary>

Python dependencies are in `backend/pyproject.toml`, managed with `uv`. Run `uv sync` to install. To upgrade a dependency, edit `pyproject.toml` and run `uv sync` again. Frontend JS dependencies are in `frontend/package.json`, managed with `npm`.

</details>

<details>
<summary>How do I get the app running?</summary>

The quickstart in the README walks through cloning the repo, setting up API keys, installing dependencies, initializing the Pixeltable schema, and starting the server. Once running, you can open the app in a browser and try all three user actions.

</details>

---

## What's ahead

Five modules (~15 min), then six hands-on projects. Skip what you know.

```
📁 backend/
├ setup_pixeltable.py   01 The pipelines        ~5 min
├ routers/              02 The wiring            ~3 min
├ config.py etc.        03 The settings          ~3 min
└ models.py             04 The data contracts    ~2 min
📁 frontend/            05 The UI                ~2 min
─────────────────────────────────────────────────────────
🔨 Build something      Six projects, pick any  ~15+ min
```

---

## 01 — The pipelines: `backend/setup_pixeltable.py`

```
📁 backend/
├ 📄 setup_pixeltable.py          # ← this module: all pipelines, indexes, and the agent chain
├ 📄 config.py                    # → covered in 03
├ 📄 functions.py                 # → covered in 03
├ 📄 models.py                    # → covered in 04
├ 📄 main.py                      # → covered in 03
├ 📄 pyproject.toml               # Python dependencies (managed with uv)
└ 📁 routers/                     # → covered in 02
```

**What `setup_pixeltable.py` does:** This file is the entire data model—five pipelines declared as tables, views, computed columns, and embedding indexes. When a file is uploaded or a chat message is sent, the relevant pipeline fires automatically. Nothing runs until data arrives.

<details>
<summary>Walk me through it</summary>

Open `backend/setup_pixeltable.py`. Every pipeline follows the same pattern: create a table → add views or computed columns → add an embedding index → define a `@pxt.query` search function. Once you see this pattern once, you can read the whole file.

**The document pipeline (lines 33–81)**

- **Lines 33–42:** `pxt.create_table` creates the `documents` table with a `pxt.Document` column. This is where uploaded PDFs land.
- **Lines 44–53:** `pxt.create_view` creates a `chunks` view using `document_splitter` as an iterator. One document becomes many text chunks—each chunk gets its own row in the view.
- **Lines 57–61:** `chunks.add_embedding_index("text", ...)` makes those chunks searchable by meaning. This is what powers the Search tab for documents.
- **Lines 66–81:** `@pxt.query search_documents`—notice `.similarity(query_text)`, `.where(sim > 0.5)`, `.order_by(sim)`. This is the search function the agent and the search endpoint both call.

**The image pipeline (lines 86–124)**

Same pattern, shorter. Look at:
- **Lines 97–100:** `add_computed_column` generates a thumbnail automatically whenever an image is inserted. One line of code—no script, no worker.
- **Lines 102–106:** `add_embedding_index` uses CLIP instead of a sentence-transformer. CLIP lets you search images by text description ("sunset over mountains").

**The video pipeline (lines 129–228)**

The most complex one—it branches two ways. Look at:
- **Lines 141–146:** Visual path starts with `frame_iterator(keyframes_only=True)`. One video row becomes many keyframe rows.
- **Lines 180–210:** Audio path: `extract_audio` → `audio_splitter` (30-second chunks) → Whisper transcription → `string_splitter` (sentences) → embedding index. Five steps, each one a `create_view` or `add_computed_column` call.

**The agent pipeline (lines 272–378)**

Different from the others—this is a reasoning chain, not a media pipeline.
- **Lines 274–277:** `pxt.tools` wraps `web_search` and `search_video_transcripts` as callable tools for the LLM.
- **Lines 279–290:** The agent table starts with just a `prompt` column. Everything else is computed.
- **Lines 293–306:** Step 1—first Claude call. The LLM sees the tools and decides which to call.
- **Lines 309–312:** Step 2—`invoke_tools` executes whatever the LLM chose.
- **Lines 315–336:** Steps 3–7—retrieval. Each `add_computed_column` calls one of the `@pxt.query` functions you saw earlier (`search_documents`, `search_images`, etc.). The agent pulls context from everything in the knowledge base.
- **Lines 339–378:** Steps 5–8—assemble all context, make a final Claude call, extract the answer text. Line 376 is the final column: `answer=agent.final_response.content[0].text`.

All 8 steps fire automatically when you insert one row.

</details>

---

## 02 — The wiring: `backend/routers/`

```
📁 backend/
├ 📁 routers/  
│ ├ 📄 data.py                      # /api/data/* — upload, list, delete files
│ ├ 📄 search.py                    # /api/search — cross-modal similarity search
└ └ 📄 agent.py                     # /api/agent/* — chat with AI, manage conversations
```

**What `routers/` does:** These are FastAPI route handlers—they define the API endpoints the frontend calls. Each router calls `table.insert()` or `.similarity()` to trigger the pipelines from 01. Without these files, no uploads get processed, no searches run, and the agent never answers.

<details>
<summary>Walk me through it</summary>

**Open `backend/routers/data.py`**

- **Lines 28–34:** Find `_classify_file`. This function looks at the file extension and decides which Pixeltable table to route it to—documents, images, or videos. This is the decision point for the entire upload flow.
- **Lines 46–85:** Find `upload_file`. Trace the flow: save file to disk → `pxt.get_table()` to get the right table → `table.insert()`. That single `insert` call is the trigger. Everything you saw in 01—chunking, embedding, transcription—fires automatically from this one line.

**Open `backend/routers/search.py`**

- **Lines 23–50:** Find the `search` function. Look for `.similarity(query)`—this is what calls the `@pxt.query` functions you saw in `setup_pixeltable.py`. The function runs up to four similarity searches (documents, images, video frames, transcripts), then merges and sorts all results by similarity score. The highest score wins regardless of media type.

**Open `backend/routers/agent.py`**

- **Lines 40–55:** Find the `query` endpoint. This is the most important thing to notice: `agent_table.insert()` inserts one row, then a `.select()` reads back the `answer` column. That's it. The 8 computed columns from 01 did all the reasoning, tool-calling, and context retrieval. The router just inserts and reads.

</details>

---

## 03 — The settings: `backend/` (config, functions, main)

```
📁 backend/  
├ 📄 config.py                    # ← which models, prompts, file types, CORS
├ 📄 functions.py                 # ← custom functions the agent pipeline depends on
└ 📄 main.py                      # ← glue: creates the web server, wires routers together
```

**What these files do:** `config.py` is plain Python constants (model IDs, prompts, allowed file types). `functions.py` uses Pixeltable's `@pxt.udf` decorator to turn regular Python functions into pipeline steps. `main.py` is the FastAPI app—it creates the server, wires in the routers from 02, and handles startup.

<details>
<summary>Walk me through it</summary>

**Open `backend/config.py`**

This is a short file (45 lines). Three things to find:

- **Lines 10–13:** Four model IDs—embedding, CLIP, Whisper, Claude. Each one is overridable via environment variable. To swap a model, change it here and re-run `setup_pixeltable.py`.
- **Lines 16–23:** Two system prompts. `INITIAL_SYSTEM_PROMPT` tells the LLM which tools to use. `FINAL_SYSTEM_PROMPT` tells it how to answer. Edit these to change the agent's personality and behavior.
- **Lines 31–35:** `ALLOWED_EXTENSIONS`. Want to accept `.mp3` or `.csv`? Add them here. (You'll also need a new table and pipeline in `setup_pixeltable.py`.)

**Open `backend/functions.py`**

- **Line 8:** Notice `@pxt.udf`—this decorator turns a regular Python function into something Pixeltable can use as a computed column. That's how custom logic gets into the pipeline.
- **Lines 9–37:** `web_search`—the tool the agent can call. It's just a Python function that calls DuckDuckGo. The `@pxt.udf` decorator is the only thing that makes it special.
- **Lines 91–145:** `assemble_final_messages`—this is how the agent "sees" images. Look at lines 110–125: images get base64-encoded and added as message content. This is why the agent can reason about visual content.

**Open `backend/main.py`**

- **Lines 22–32:** `lifespan`—runs on startup. It tries `pxt.get_table("app.agent")`; if that fails, the schema hasn't been initialized. The server starts but every API call will fail. This is the "run `setup_pixeltable.py` first" check.
- **Lines 50–52:** Three `include_router` calls—`data`, `search`, `agent`. This is all the wiring between FastAPI and the router files.
- **Lines 64–74:** SPA fallback. In production, `npm run build` outputs to `backend/static/`, and this catch-all route serves those files. One process, one port.

</details>

---

## 04 — The data contracts: `backend/models.py`

```
📁 backend/
└ 📄 models.py                    # ← Pydantic schemas for rows and API responses
```

This app has two type systems guarding different boundaries. They don't overlap:

- 🗄️ **Pixeltable types** guard the data boundary—what goes into tables and what computed columns produce (`pxt.Document`, `pxt.Image` in `setup_pixeltable.py`)
- 🌐 **[Pydantic](https://docs.pydantic.dev/) models** guard the API boundary—what JSON the frontend and backend exchange (`FileItem`, `SearchResult` in this file)

Pixeltable never touches API responses. Pydantic never touches database tables. `models.py` defines every Pydantic model in the app—the exact fields for upload responses, file lists, search results, and agent answers. Routers sit in between: query Pixeltable → `to_pydantic()` → JSON response.

<details>
<summary>Walk me through it</summary>

**Open these two files side by side:**
- `backend/models.py`
- `frontend/src/types/index.ts`

Scroll through both. You'll see the same names repeated across the two files:

- `FileItem` in Python (line 38) → `FileItem` in TypeScript (line 28)
- `FilesResponse` in Python (line 45) → `FilesResponse` in TypeScript (line 35)
- `ChunkItem` in Python (line 56) → `ChunkItem` in TypeScript (line 41)
- `SearchResult` in Python (line 109) → `SearchResult` in TypeScript (line 71)

Open any matching pair. Inside each one, the field names are the same too. Python's `FileItem` has `uuid`, `name`, `thumbnail`. TypeScript's `FileItem` has `uuid`, `name`, `thumbnail`. Different languages, same words.

That's the contract between the two halves of the app. When these shapes match, the frontend can trust what the backend sends—no guessing field names, no runtime surprises, no "why is this undefined?" bugs. When you add a new feature, you define the shape once in Python, mirror it in TypeScript, and both sides know exactly what data looks like.

</details>

---

## 05 — The UI: `frontend/`

```
📁 frontend/
├ 📄 package.json                 # JS dependencies
└ 📁 src/
  ├ 📄 App.tsx                    # Tab layout: Data / Search / Agent
  ├ 📁 components/                # Page components and shared UI
  ├ 📁 lib/                       # api.ts — typed fetch wrapper that calls the backend
  └ 📁 types/                     # TypeScript interfaces matching backend Pydantic models
```

**What `frontend/` does:** This is the browser layer. React builds the interface (upload buttons, search bar, chat window). Tailwind handles styling. TypeScript adds type-checking so the editor catches mistakes before you run the code. The frontend never talks to Pixeltable directly—it sends requests to the FastAPI layer you saw in 02, and those routers handle everything with Pixeltable behind the scenes.

<details>
<summary>Walk me through it</summary>

**Open `frontend/src/App.tsx`**

This is the top-level page users see. Look at lines 8–12: a `TABS` array defines three tabs—Data, Search, Agent. Now look at lines 58–60: each tab renders one page component (`DataPage`, `SearchPage`, `AgentPage`). When a user clicks a tab, that component shows up. That's the whole layout.

**Open `frontend/src/lib/api.ts`**

This is how the browser talks to the backend. Each function in this file maps to one FastAPI endpoint from 02.

- **Line 12:** `const BASE = '/api'`—every request goes to `/api/...`.
- **Lines 28–37:** `uploadFile`—sends a file to `/api/data/upload`. That's the same endpoint you saw in `routers/data.py`.
- **Lines 61–70:** `search`—sends a query to `/api/search`. That's the endpoint in `routers/search.py`.
- **Lines 74–82:** `sendQuery`—sends a chat message to `/api/agent/query`. That's the one-insert endpoint in `routers/agent.py`.

Notice: these are just `fetch()` calls with URLs. No Pixeltable imports, no special client. The frontend has no idea Pixeltable exists—it just talks to URLs.

**Open `frontend/src/types/index.ts`**

You saw this in 04. The types imported at the top of `api.ts` (lines 1–10) come from here. They ensure the frontend expects the same field names the backend sends.

</details>

---

## What else is in this repo?

Two folders that aren't part of the app itself:

- **`orchestration/`** — A template for batch processing. Use this when you need to process hundreds of files on a schedule and export results to an existing database (Postgres, Snowflake, etc.) instead of serving them through a web app. Spin up a container, process, export, shut down. See `orchestration/README.md` when you have that use case.

- **`deploy/`** — Deployment configs for getting the app running on cloud infrastructure. Includes Helm charts, Terraform for AWS/GCP/Azure, and an AWS CDK option. Each subdirectory has its own README. The one thing they all share: `PIXELTABLE_HOME=/data/pixeltable` must point to persistent storage, or you lose your data on restart.

---

## Build something

### 1. Run the app and try all three tabs

1. Follow the Quick Start in the README to get the app running locally.
2. Download [Attention Is All You Need](https://arxiv.org/pdf/1706.03762) (the Transformer paper, ~15 pages) and upload it in the Data tab.
3. Search for "self-attention" in the Search tab—you should see the chunks where the mechanism is described.
4. Ask the agent "How does the Transformer avoid recurrence?" in the Agent tab.
5. Open `backend/routers/data.py`. Find the `upload_file` function. Follow the code from where the file is saved to where `table.insert()` is called.
6. Open `backend/setup_pixeltable.py`. Find the document pipeline (lines 33–61). Look at each step that fires after the insert you just traced.

### 2. Trace an agent chat message end to end

1. Open `backend/routers/agent.py`. Find the `query` function (around line 40).
2. Find `agent_table.insert()`—that's the trigger. Find the `.select()` that reads back the answer—that's the result.
3. Open `backend/setup_pixeltable.py`. Go to line 279 (`agent = pxt.create_table`).
4. Read each `add_computed_column` call from line 293 to line 378, in order. For each one, answer: what column does it create, and which earlier column does it depend on?
5. Find the ones that call `search_documents`, `search_images`, `search_video_frames`. These are the `@pxt.query` functions from the media pipelines—reused here by the agent.

### 3. Swap a model with a one-line config change

1. Open `backend/config.py`. Find `EMBEDDING_MODEL_ID` on line 10.
2. Change it to a different sentence-transformer model (e.g. `all-MiniLM-L6-v2`).
3. Re-run `python setup_pixeltable.py` to rebuild the schema with the new model.
4. Re-upload the Transformer paper and search for "self-attention" again.
5. Notice: you changed one string in a config file. No pipeline code changed, no embedding logic changed, no rewriting of search queries. The schema declaration handles the rest. Try the same thing with `CHAT_MODEL_ID`—swap the LLM and re-run the agent.

### 4. Add a new file type

The app handles PDFs (`pxt.Document`), images (`pxt.Image`), and videos (`pxt.Video`). Pixeltable also supports `pxt.Audio` as a first-class type—but this app doesn't use it yet. Check the [multimodal type system](https://docs.pixeltable.com/platform/type-system) to see what's available.

1. Open `backend/config.py`. Find `ALLOWED_EXTENSIONS` on line 31. Add audio extensions (`.mp3`, `.wav`, `.flac`).
2. Open `backend/routers/data.py`. Find `_classify_file` (line 28). Add an `"audio"` classification branch.
3. Open `backend/setup_pixeltable.py`. Create an `audio` table with a `pxt.Audio` column. What computed columns make sense? Whisper transcription is already used for video audio—you could reuse that pattern here, plus add an embedding index on the transcription chunks.
4. Open `frontend/src/components/DataPage.tsx`. Find where accepted file types are defined and add your audio extensions. Update the file list rendering to handle audio files (icon, preview, etc.).
5. Open `frontend/src/types/index.ts` and `backend/models.py`. Do you need a new response model, or can audio files reuse the existing `FileItem` shape?

### 5. Break the agent pipeline on purpose

1. Open `backend/setup_pixeltable.py`. Go to the agent pipeline section (line 293 onward).
2. Comment out one `add_computed_column` in the middle—try `doc_context` (line 315) or `chat_memory_context` (line 327).
3. Re-run `python setup_pixeltable.py`.
4. Ask the agent something that depends on the missing context (e.g. "What documents have you seen about attention mechanisms?").
5. Does it fail entirely, or produce a partial answer? What does that tell you about how computed column dependencies work?

### 6. Read the search results and explain the ranking

1. Upload the Transformer paper (if you haven't already) and an image—try a diagram of the Transformer architecture or any neural network diagram you have handy.
2. Search for "attention mechanism"—you should get hits from both the PDF chunks and the image.
3. Open `backend/routers/search.py`. Find the `search` function (around line 23).
4. Read how results from different media types get collected. Find where they're sorted—what are they sorted by?
5. Look at the similarity scores in the results. What do the numbers mean? Why does one result rank higher than another?
