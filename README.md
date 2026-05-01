# 🤖 HelpMate AI: Insurance Document RAG Chatbot

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![LangChain](https://img.shields.io/badge/Framework-LangChain-green.svg)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI_GPT--3.5_Turbo-orange.svg)

## 📌 Project Overview
**HelpMate AI** is a robust generative search system designed to accurately answer user queries from complex insurance policy documents[cite: 1]. By integrating Retrieval-Augmented Generation (RAG) capabilities tailored for the BFSI (Banking, Financial Services, and Insurance) domain, this chatbot moves beyond static keyword searches to deliver precise, context-aware answers directly from source documents[cite: 1]. 

## 🎯 Objective
"To develop a robust generative search system to accurately answer user queries from various complex insurance policy documents by integrating Retrieval Augmented Generation (RAG) AI capabilities."[cite: 1]

## 🛠️ Tech Stack & Frameworks
* **Core Framework:** LangChain
* **PDF Parsing:** PyMuPDF (fitz) — retains logical content flow and layout
* **Text Chunking:** RecursiveCharacterTextSplitter (`chunk_size=1000`, `chunk_overlap=200`)[cite: 1, 2]
* **Embeddings:** OpenAI `text-embedding-ada-002`[cite: 1, 2]
* **Vector Database:** FAISS (faiss-cpu)[cite: 1, 2]
* **Generative Model:** ChatOpenAI `gpt-3.5-turbo` (`temperature=0.3`)[cite: 1, 2]

## 🏗️ System Architecture
The RAG pipeline is built on a modular design featuring four key layers[cite: 1]:
1. **Input Layer:** Handles data ingestion, PDF parsing, and user query pre-processing (normalization and expansion)[cite: 1].
2. **Retrieval Layer:** Conducts vector/hybrid searches via FAISS, fetching the top 5 relevant document chunks using similarity scoring (`score_threshold=0.7`)[cite: 1, 2].
3. **Generative Layer:** Fuses the retrieved context with the GPT-3.5 Turbo LLM to synthesize highly accurate, domain-specific answers[cite: 1].
4. **Output Layer:** Delivers the generated response through an interactive chatbot interface, including complete source traceability[cite: 1].

## ✨ Key Features & Innovations
* **Advanced Document Handling:** Uses PyMuPDF to extract text precisely without losing context, optimizing the embedding and retrieval process[cite: 1].
* **Conditional Query Processing:** Features custom Python functions (`preprocess_user_query`, `process_main_question`, `process_conditional_question`) to understand and answer multi-part or conditional follow-up questions (e.g., "...and if so, what is the waiting period?")[cite: 1, 2].
* **Grounded Responses & Traceability:** Mitigates AI hallucinations by formatting answers in clear bullet points and explicitly citing the source document names and page numbers[cite: 1, 2].
* **Fine-Tuned Accuracy:** The generative model is explicitly set to a `temperature` of 0.3 to reduce randomness, ensuring that responses remain predictable, consistent, and strictly aligned with the policy texts[cite: 1, 2].

## 🚀 How to Run the Project
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/rayees-daanish-syed/HelpMateAI.git](https://github.com/rayees-daanish-syed/HelpMateAI.git)
