# 🚑 Medical-RAG-Finetuned-LLM — First-Aid Knowledge Assistant

A hybrid **Retrieval-Augmented Generation (RAG)** and **LoRA Fine-Tuned LLM** project built around the `Qwen2-1.5B-Instruct` model and first-aid knowledge compiled from official Turkish Ministry of Health and Ministry of National Education (MEB) resources.

The project explores how document retrieval, domain-specific fine-tuning, and hybrid generation can be combined to build a more structured first-aid question-answering assistant.

> 🚀 **A separate AI Agent Skill is now available on Agensi**
>
> Looking for a lightweight version that works with compatible AI agents without requiring Python, FAISS, local model weights, or GPU setup?
>
> 👉 **[Get FirstAid Knowledge Assistant on Agensi](https://www.agensi.io/skills/firstaid-knowledge-assistant)**
>
> The Agensi Skill is a separate, text-based product informed by IFRC 2025 and ERC 2025 guidance. It includes medical-safety boundaries, emergency-response priorities, and safeguards against unsupported diagnosis and medication recommendations. It does **not** bundle this repository's fine-tuned model or original RAG pipeline.

---

## 🎥 Technical Walkthrough & Architecture Demo

Watch the project demonstration comparing three approaches:

- **RAG Mode:** Retrieves relevant first-aid information using FAISS vector search.
- **Fine-Tuning Mode:** Generates responses using the LoRA fine-tuned `Qwen2-1.5B-Instruct` model.
- **Hybrid Mode:** Combines retrieved context with the fine-tuned model to generate responses.

The walkthrough also demonstrates out-of-scope medical questions and safety-oriented response behavior.

[![First-Aid Chatbot Demo](https://img.youtube.com/vi/9BHAQY4Hscg/0.jpg)](https://www.youtube.com/watch?v=9BHAQY4Hscg)

---

## 🧠 Architecture & Key Features

### 1. Retrieval-Augmented Generation (RAG)

- First-aid documents are processed and organized using **heading-based text chunking**.
- Text chunks are converted into vector embeddings using `paraphrase-multilingual-MiniLM-L12-v2`.
- **FAISS (`IndexFlatIP`)** is used for similarity-based vector retrieval.
- Relevant retrieved content is provided as context for answering user questions.

### 2. LoRA Fine-Tuning

- Base model: `Qwen2-1.5B-Instruct`.
- Parameter-efficient fine-tuning using **LoRA**.
- Structured first-aid question-answering examples are used in the fine-tuning workflow.
- The objective is to adapt the model's response behavior to the first-aid domain.

### 3. Hybrid Retrieval + Generation

The hybrid approach combines the retrieval and generation components:

1. A user submits a first-aid question.
2. The RAG component retrieves relevant information from the indexed knowledge base.
3. Retrieved context is passed to the fine-tuned model.
4. The model generates a response using the retrieved information as supporting context.

This approach was explored to improve response relevance and clarity by combining external knowledge retrieval with domain adaptation.

### 4. Medical Safety & Out-of-Scope Handling

The project also explores safety-oriented response behavior, including:

- Rejecting or avoiding unsupported medication and product recommendations.
- Handling questions outside the available first-aid knowledge scope.
- Prioritizing emergency response in potentially life-threatening scenarios.
- Using retrieved first-aid information to support answers rather than treating the model as a medical professional.

These are project-level safeguards and demonstrations, not a substitute for clinical validation.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Base Language Model | Qwen2-1.5B-Instruct |
| Fine-Tuning | LoRA |
| Embedding Model | paraphrase-multilingual-MiniLM-L12-v2 |
| Vector Search | FAISS — IndexFlatIP |
| User Interface | Gradio |
| Development Environment | Jupyter Notebook / Google Colab |
| Data Format | Text files, JSON, JSONL |

---

## 📂 Repository Contents

- `222804012_Kaan_YILMAZ.ipynb` — Main notebook containing document preprocessing, heading-based chunking, embedding generation, FAISS indexing, LoRA fine-tuning, and RAG / Fine-Tuning / Hybrid workflow demonstrations.
- `datasets/` — Structured question-answering data and related dataset files used during development.
- `ilkyardim_qa_191.jsonl.txt` — First-aid question-answering examples in JSONL format.
- `veriler.txt` — Prepared first-aid knowledge text.
- `ilkyardim_full_text_from_chunks.txt` — Extracted first-aid document text organized into chunks.

*Note: The fine-tuned model weights are not included in this repository.*

---

## 🎯 Project Goals

The main objectives of this project are:

- To explore the use of RAG for retrieving relevant information from first-aid documents.
- To investigate LoRA fine-tuning for adapting a compact language model to a specialized domain.
- To compare retrieval-based, fine-tuned, and hybrid response-generation approaches.
- To examine how out-of-scope questions and medical-safety boundaries can be handled in an AI assistant.
- To build a practical prototype for first-aid knowledge retrieval and question answering.

---

## ⚠️ Limitations & Disclaimer

This repository represents an experimental AI research and development project.

- The system is an educational prototype, not a clinically validated medical product.
- Model responses may be incomplete, inaccurate, or outdated.
- Fine-tuning and retrieval do not guarantee hallucination-free answers.
- The assistant must not be used as a replacement for emergency services, qualified medical professionals, or certified first-aid training.
- In a life-threatening emergency, contact the appropriate local emergency service immediately.

---

## 🚀 Agensi Version — FirstAid Knowledge Assistant

The original project inspired a separate, lightweight AI Agent Skill published on Agensi.

**[FirstAid Knowledge Assistant — View on Agensi](https://www.agensi.io/skills/firstaid-knowledge-assistant)**

Unlike this repository's Python-based RAG and fine-tuning experiments, the Agensi version uses structured Markdown knowledge files and runs through compatible AI agents using their own language models.

It includes:

- Five structured first-aid knowledge references.
- Emergency-response priorities and common first-aid scenarios.
- Adult, child, and infant safety considerations.
- CPR and AED educational references.
- Medical-safety guardrails against unsupported diagnosis and medication advice.

The Agensi Skill does not include the original Qwen2 model weights, FAISS index, or hosted RAG infrastructure.

---

## 🇹🇷 Proje Özeti (Türkçe)

Sağlık Bakanlığı ve Millî Eğitim Bakanlığı (MEB) ilk yardım kaynaklarından yararlanılarak geliştirilen bu proje, **RAG (FAISS)** ve **LoRA Fine-Tuning (`Qwen2-1.5B-Instruct`)** yaklaşımlarını bir araya getiren hibrit bir ilk yardım bilgi asistanıdır.

Sistem; başlık bazlı metin parçalama, çok dilli metin embedding modeli ve FAISS vektör aramasıyla ilgili ilk yardım içeriklerini getirebilir. Ayrıca Qwen2-1.5B-Instruct modeli LoRA yöntemiyle ilk yardım alanına uyarlanmıştır.

Proje kapsamında RAG, Fine-Tuning ve Hybrid modları karşılaştırılmış; kapsam dışı tıbbi sorulara ve ilaç/ürün önerisi taleplerine yönelik güvenlik davranışları da incelenmiştir.

Bu çalışmadan yola çıkarak, orijinal model ve RAG altyapısından ayrı bir ürün olarak **FirstAid Knowledge Assistant** Agensi platformunda yayımlanmıştır.

👉 **[Agensi'de FirstAid Knowledge Assistant](https://www.agensi.io/skills/firstaid-knowledge-assistant)**

---

**Author:** Kaan Yılmaz  
**GitHub:** [Kaanyllmzz](https://github.com/Kaanyllmzz)  
**LinkedIn:** [kaanylmz46](https://www.linkedin.com/in/kaanylmz46)
**Project:** Medical-RAG-Finetuned-LLM
