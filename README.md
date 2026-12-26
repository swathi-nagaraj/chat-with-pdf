# Chat with your PDF

A small Retrieval-Augmented Generation (RAG) web app. Upload a PDF, ask questions about it, and see which parts of the document each answer was based on.

**Live demo:** <https://chat-with-pdf-8in1.onrender.com/>

## Features

- Drag-and-drop PDF upload (up to 20 MB)
- Embeddings generated locally with `Xenova/all-MiniLM-L6-v2`
- Answers from Groq (`openai/gpt-oss-20b`), instructed to use only the retrieved text
- Source chunks and match scores shown with each answer
- A view of how the PDF was split (first 50 chunks)

## How it works

**Read → Cut → Store → Search → Ask**

1. **Read:** `unpdf` extracts the selectable text.
2. **Cut:** The text is split into overlapping chunks.

   | Extracted text | Chunk size | Overlap |
   |---|---|---|
   | Under 3,000 characters | 100 characters | 20 characters |
   | 3,000 characters or more | 1,000 characters | 200 characters |

3. **Store:** Each chunk is turned into an embedding and kept in memory.
4. **Search:** The question is embedded and compared with every chunk.
5. **Ask:** The two closest chunks and the question are sent to Groq. The page also shows the third closest, marked "Not used".

Each question is answered on its own. Earlier messages are not sent to the model.

## Requirements

- Node.js 22 or later
- A [Groq API key](https://console.groq.com/keys)
- Internet access (for Groq, and for the first download of the embedding model)

## Getting started

```sh
git clone https://github.com/swathi-nagaraj/chat-with-pdf.git
cd chat-with-pdf
npm install
```

Create a `.env` file in the project folder:

```
GROQ_API_KEY=your_groq_api_key
```

Start the server:

```sh
node --env-file=.env server.js
```

Open `http://localhost:3000` in your browser. This address works only while the server is running on your own machine. In GitHub Codespaces, open the forwarded port from the **Ports** tab instead.

`npm start` does not read `.env`. Use it only if `GROQ_API_KEY` is already set in your shell or hosting settings. `.env` is listed in `.gitignore`, so do not commit your key elsewhere.

The first upload is slower because the embedding model has to download and load.

### Configuration

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `GROQ_API_KEY` | Yes, for answers | none | Groq authentication |
| `PORT` | No | `3000` | Web server port |

## Deploying on Render

Create a Web Service from this repository with these settings:

- **Build command:** `npm install`
- **Start command:** `npm start`
- **Environment variable:** `GROQ_API_KEY`, set in Render's Environment settings

Anyone who visits the deployed site uses your Groq quota.

## Command-line example

`app.js` runs the same steps on `story.pdf` and prints each one, which is useful for learning how RAG works.

```sh
node --env-file=.env app.js
```

## API

### `POST /api/upload`

Multipart form with the file in the `pdf` field.

```sh
curl -F "pdf=@story.pdf" http://localhost:3000/api/upload
```

Returns `fileId`, `pages`, `characters`, `totalChunks`, `stored` and `chunks` (first 50).

### `POST /api/ask`

```sh
curl -H "Content-Type: application/json" \
  -d '{"fileId":"<fileId>","question":"What did Meera plant?"}' \
  http://localhost:3000/api/ask
```

Returns `question`, `answer`, `error` and `found` (three closest chunks with distances; smaller is closer).

## Project structure

```
├── server.js          # Express server, PDF processing, retrieval, API
├── app.js             # Step-by-step command-line example
├── public/index.html  # Browser interface
├── story.pdf          # Sample PDF
└── package.json
```

## Privacy

Embeddings are computed on the server. The question and the two selected chunks are sent to Groq. Don't upload documents you aren't allowed to share with that service.

## Limitations

- No OCR, so scanned or image-only PDFs won't work.
- Data is held in memory (up to 20 PDFs) and lost on restart.
- Only two chunks reach the model, so questions that need the whole document, such as summaries, will be answered poorly.
- There is no authentication or rate limiting. Add both before hosting it publicly.
