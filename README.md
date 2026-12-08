# Lê Hồng Quang

**Computer Science graduate · Applied AI, Computer Vision & LLMs**

I build AI systems that recognize Vietnamese text, analyze video, and answer questions from documents. My work spans data preparation, model training and evaluation, and deployment. I've worked with YOLO and TensorRT for video inference and built a retrieval-augmented generation (RAG) assistant for Vietnamese traffic regulations.

## Featured projects

### [Vietnamese Traffic Law RAG Assistant](https://github.com/lehongquang1502/vietnamese-traffic-law-rag)

I built a Streamlit assistant that retrieves passages from 151 pages of Vietnamese traffic penalty regulations. It cites the relevant article, clause, and PDF page in its answers. I evaluated it on a 10-query benchmark and analyzed where retrieval fell short.

**Stack** · Python, LangChain (LCEL), ChromaDB, Gemini, Streamlit, PyPDF

### [Vietnamese End-to-End OCR System](https://github.com/lehongquang1502/Optical-Character-Recognition)

I worked on text detection and recognition in a three-person team. The pipeline combines CRAFT for text detection with a lightweight CNN–Transformer for recognition. I implemented preprocessing and attention masks for padded inputs and built a dictionary-based post-processor to restore Vietnamese tone marks. The recognizer reached **95.06% character-level accuracy** on a **100,000-sample validation set**.

**Stack** · Python, PyTorch, CRAFT (EasyOCR), CNN, Transformer

### [Minicloud System](https://github.com/lehongquang1502/Minicloud_System)

I implemented backend and infrastructure components for a private cloud lab in a three-person team. The stack includes a Python API, BIND for internal DNS, and an Nginx reverse proxy. It uses isolated Docker networks, exposes monitoring through Prometheus and Grafana, and deploys with a single Docker Compose command.

**Stack** · Python, Docker Compose, BIND, Nginx, Prometheus, Node Exporter, Grafana

### Other repositories

| Project | What it does |
| --- | --- |
| [Visual Question Answering](https://github.com/lehongquang1502/Visual-Question-Answering-) | Uses deep learning to answer natural-language questions about images. |
| [Machine Learning Models for Classification and Regression](https://github.com/lehongquang1502/Machine-Learning-Models-for-Classification-and-Regression) | Compares models on UCI datasets, from data preprocessing to evaluation and analysis of overfitting. |
| [Cloud Lab 02](https://github.com/lehongquang1502/cloud_lab02) | Cloud computing lab repository. |

## Experience

### AI Engineer Intern · TMA Solutions

*March–June 2026*

- Contributed to product counting and fire detection modules for a smart manufacturing video analytics project.
- Compared YOLOv7 and YOLOv9 on mean average precision (mAP) and inference latency, and extended a YOLO training codebase to train across multiple datasets.
- Built an asynchronous Python pipeline to import Label Studio annotations into MongoDB using a two-worker queue.
- Converted model weights into TensorRT engines for inference and explored NVIDIA DeepStream and vision-language models for real-time video analytics.

## Technical skills

| Area | Tools and technologies |
| --- | --- |
| Programming | Python, C, C#, Java, JavaScript |
| Computer vision | PyTorch, PyTorch Lightning, YOLOv7, YOLOv9, OpenCV, Label Studio |
| Model deployment | TensorRT, NVIDIA DeepStream SDK, Docker |
| LLMs and retrieval | LangChain, Gemini, ChromaDB, vector embeddings, Streamlit |
| Data and infrastructure | MongoDB, MySQL, asyncio, Docker Compose, Nginx, Prometheus, Grafana |

## Education and recognition

- **B.Sc. in Computer Science**, Ton Duc Thang University (2022–2026) · GPA **8.09/10**
- **TDTU Academic Incentive Scholarship**, Very Good category, semester 1 of 2024–2025
- **Python for Data Science, AI & Development**, IBM (2025)
- **Agile & Scrum Framework**, TechBase (2024)
