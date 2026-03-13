# 🧠 AI Document Analyzer – Book Q&A + DDR Generator

An AI-powered document processing system that allows users to:

• Upload PDF documents
• Ask questions grounded in the uploaded content (RAG-style Q&A)
• Generate a **Detailed Diagnostic Report (DDR)** from inspection and thermal reports

The system processes documents using **PDF parsing, chunking, semantic extraction, and rule-based analysis** to generate structured outputs.

---

# 🚀 Features

## 📘 Book Grounded AI Q&A

* Upload any **book or document PDF**
* Automatically **extract text**
* Split document into **semantic chunks**
* Ask questions related to the uploaded content
* Retrieve answers grounded in the document

## 🏠 Detailed Diagnostic Report (DDR) Generator

Upload:

* **Inspection Report PDF**
* **Thermal Imaging Report PDF**

The system will:

1. Extract document text
2. Chunk both reports
3. Extract observations
4. Merge inspection + thermal findings
5. Detect conflicts
6. Generate a **structured DDR report**

---

# 🏗 System Architecture

User (Frontend React)
│
▼
Express API (Node.js Backend)
│
├── PDF Parsing
│
├── Text Chunking
│
├── Observation Extraction
│
├── Report Merging
│
├── Conflict Detection
│
▼
DDR Generator

---

# 🧑‍💻 Tech Stack

## Frontend

* React.js
* Fetch API
* HTML / CSS

## Backend

* Node.js
* Express.js
* Multer (File Uploads)

## AI / Processing

* OpenAI Embeddings
* Rule-based observation extraction
* Vector search (custom in-memory)

## Libraries

* pdf-parse
* cors
* dotenv
* multer
* nodemon

---

# 📂 Project Structure

book-grounded-AI-QandA-system

backend/
│
├── src/
│   ├── controllers/
│   │   └── ddr.controller.js
│   │
│   ├── routes/
│   │   ├── book.routes.js
│   │   ├── qa.routes.js
│   │   └── ddr.routes.js
│   │
│   ├── services/
│   │   ├── pdf.service.js
│   │   ├── chunk.service.js
│   │   ├── embed.service.js
│   │   ├── vector.service.js
│   │   ├── observationExtractor.service.js
│   │   ├── reportMerger.service.js
│   │   ├── conflictDetector.service.js
│   │   └── ddrGenerator.service.js
│   │
│   ├── app.js
│   └── server.js
│
frontend/
│
├── src/
│   ├── components/
│   │   ├── UploadBook.js
│   │   ├── AskQuestion.js
│   │   └── GenerateDDR.js
│   │
│   └── App.js

---

# ⚙️ Installation

## 1️⃣ Clone Repository

git clone  https://github.com/sunny-raj-sah/-AI-Document-Analyzer-Book-Q-A-DDR-Generator.git


cd AI-Document-Analyzer-Book-Q-A-DDR-Generator

---

## 2️⃣ Backend Setup

cd backend

Install dependencies

npm install

Create `.env`

OPENAI_API_KEY=your_api_key
PORT=5000

Run backend

npm run dev

Server runs on:

http://localhost:5000

---

## 3️⃣ Frontend Setup

cd ../frontend

npm install

Run frontend

npm start

Frontend runs on:

http://localhost:3000

---

# 📡 API Endpoints

## Upload Book

POST /api/book/upload

FormData

book : PDF file

Response

{
"pages": 120,
"totalChunks": 45
}

---

## Ask Question

POST /api/qa/ask

Body

{
"question": "What is the main concept of chapter 2?"
}

Response

{
"answer": "The chapter explains..."
}

---

## Generate DDR

POST /api/ddr/generate

FormData

inspectionReport : PDF
thermalReport : PDF

Response

{
"message": "DDR generated successfully",
"report": "Detailed Diagnostic Report..."
}

---

# 🧾 Example DDR Output

DETAILED DIAGNOSTIC REPORT (DDR)

1. Property Issue Summary

Issues detected across inspected areas.

2. Area-wise Observations

Area: Living Room
Inspection Observation: Crack observed near ceiling
Thermal Observation: Temperature anomaly detected
Severity: High

Area: Kitchen
Inspection Observation: Moisture around sink
Thermal Observation: Heat loss detected
Severity: Medium

3. Probable Root Cause
   Structural deterioration and moisture intrusion.

4. Severity Assessment
   Moderate to High

5. Recommended Actions
   Professional structural inspection recommended.

---

# 📊 Data Processing Pipeline

PDF Upload
↓
Text Extraction
↓
Document Chunking
↓
Observation Extraction
↓
Inspection + Thermal Merge
↓
Conflict Detection
↓
DDR Generation

---

# 🔮 Future Improvements

* AI-generated DDR using LLM
* Semantic vector search using Pinecone / FAISS
* Image extraction from thermal reports
* Download DDR as PDF
* Advanced UI dashboard
* Multi-document knowledge base
* Authentication system

---

# 🎯 Use Cases

* Property inspection analysis
* Building diagnostics
* Insurance assessment
* AI document analysis
* Knowledge-based Q&A systems

---

# 👨‍💻 Author

Sunny Raj
B.Tech CSE (2025) – GIET University

Backend-focused Full Stack Developer

Tech Stack

Node.js • Express • React • MongoDB • AI/LLM • RAG

GitHub

https://github.com/sunny-raj-sah

LinkedIn

https://linkedin.com/in/sunny-raj-885588313

---

# ⭐ If you found this project helpful

Give the repository a ⭐ on GitHub.
