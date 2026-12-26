# Chat with your PDF

A small web app that lets you ask questions about a PDF. It extracts the document's text, splits it into overlapping chunks, finds relevant chunks using locally generated embeddings, and asks Groq to answer using only those notes. Answers include the retrieved source chunks.

## Requirements

- Node.js 22 or later
- A [Groq API key](https://console.groq.com/keys)

## Getting started

1. Install dependencies:

   ```sh
   npm install
   ```

2. Set `GROQ_API_KEY` in your environment. For example, in a Unix-like shell:

   ```sh
   export GROQ_API_KEY=your_groq_api_key
   ```

   In PowerShell, use `$env:GROQ_API_KEY="your_groq_api_key"`.
   Keep your API key private; do not commit it.

3. Start the server:

   ```sh
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000), upload a text-based PDF, and ask a question.

The embedding model (`Xenova/all-MiniLM-L6-v2`) is loaded on first use and runs locally. The first PDF upload may take longer while the model is downloaded and initialized. The language-model response uses Groq's `openai/gpt-oss-20b` model and requires a valid API key.

## How it works

1. The server extracts selectable text from the uploaded PDF.
2. It divides the text into overlapping chunks and creates an embedding for each chunk.
3. For each question, it retrieves the three closest chunks and sends the two closest chunks, along with the question, to Groq.
4. The page displays the answer and retrieved source chunks. If the answer is not in the notes, the model is instructed to say so.

Scanned/image-only PDFs without selectable text are not OCR-processed. Uploads are limited to 20 MB.

## Project files

- `server.js` — Express server, PDF processing, embeddings, retrieval, and API routes.
- `public/index.html` — Browser interface.
- `app.js` — Standalone command-line example of the PDF-to-answer flow using `story.pdf`.
- `story.pdf` — Sample PDF for trying the standalone example.

The server exposes:

- `POST /api/upload` — Upload a PDF as the `pdf` multipart form field.
- `POST /api/ask` — Ask a question with JSON containing `fileId` and `question`.

Uploaded PDF data and prepared chunks are kept in server memory; they are not persisted and are cleared when the server restarts.
