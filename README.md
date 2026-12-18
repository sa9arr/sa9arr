# Hi, I'm Sagar 👋

**AI engineer building document AI and retrieval systems.** I fine-tune vision-language models to pull structured data out of messy documents, and build RAG, multimodal RAG and GraphRAG systems that find the right context. My loop: build the pipeline, measure it, then optimize what the numbers point to.

📍 Kathmandu, Nepal · 💬 Ask me about VLM fine-tuning, GraphRAG, or RAG evaluation

---

## 🧠 What I've built

**Document AI**
- Fully fine-tuned three 8B vision-language models (Qwen3-VL, SenseNova-MARS, ZwZ) on ~40K multi-page documents for strict JSON extraction. Field-level consensus across the three: **+21 pts accuracy** over the existing system.
- Took them to production on FP8 4B models with vLLM batch inference: **~60% lower latency** per document, accuracy within 4%.
- Split scanned multi-document batches automatically: a CNN classifies each page's form type, an XGBoost model decides where one document ends. **>99.5% accuracy**, **>90% straight-through**, 20K+ images/month.

**Retrieval**
- Multimodal RAG: BM25 + dense retrieval with reranking over OCR text, plus a ColPali branch for layout-heavy pages. **Recall@10: 0.64 → 0.93.**
- GraphRAG ingestion on LightRAG: bulk PDF pipeline extracting entities and relations into Neo4j. **Context precision: 0.55 → 0.80** over naive RAG.
- Web-search tool and source-cited answers for an agentic research assistant.

**Evaluation**
- RAGAS + G-Eval framework comparing naive RAG, hybrid search and GraphRAG; its results picked the production retrieval architecture.

**ML systems**
- Redesigned scheduling of multi-client inference jobs on a legacy Java platform (profiled with YourKit, grouped by volume tier): **~30% lower peak memory** per job.

---

## 🌱 Open source

**[LightRAG](https://github.com/HKUDS/LightRAG/commits?author=sa9arr)** · Fixed the GraphML-to-JSON attribute mapping in the Neo4j export, so entity types, descriptions, source IDs, edge weights and keywords land on the right nodes and relationships. Merged May 2025.

---

## 🛠️ Side projects

| Project | What it does | Stack |
|---|---|---|
| **Nepali News to Story Cards** | Summarizes Nepali news and auto-posts Instagram story cards. Fine-tuned on ~10K article-summary pairs, ROUGE-L 0.34 | Nepali BART, n8n, Instagrapi |
| **Football Highlight Generator** | Detects highlight moments from crowd-audio intensity and key frames (final-year project, team lead) | VGG-16, YOLOv8, ResNet |
| **Corn Disease Classifier** | Classifies corn leaf diseases from photos, served as a web app | CNN, FastAPI, React |

---

## 🧰 Toolkit

[![Skills](https://skillicons.dev/icons?i=py,java,pytorch,tensorflow,fastapi,docker,postgres,aws,azure,git,github)](https://skillicons.dev)

**Also:** vLLM · DeepSpeed · Unsloth · FP8 quantization · LangChain · LangGraph · LightRAG · ColPali · Neo4j · FAISS · Qdrant · XGBoost · RAGAS · G-Eval

---

## 🧭 Path so far

Fusemachines (AI Apprentice) → Frost Digital Ventures, a Frost & Sullivan company (Associate AI Engineer) → Smart Data Solutions (ML Engineer)

---

## 📫 Say hi

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sagar-kandel)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/sagarkdl9)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sagarkandel909@gmail.com)
