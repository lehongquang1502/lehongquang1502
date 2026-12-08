<h1 align="center">
  <img src="./assets/profile-banner.svg" width="900" alt="Lê Hồng Quang — Computer Science Graduate. Applied AI, Computer Vision, and LLMs.">
</h1>

<p align="center">
  <a href="#featured-projects">Projects</a> ·
  <a href="#technical-skills">Tech stack</a> ·
  <a href="#experience">Experience</a> ·
  <a href="#github-activity">GitHub activity</a>
</p>

## About me

I build AI systems that recognize Vietnamese text, analyze video, and answer questions from documents. My work spans data preparation, model training and evaluation, and deployment. I've worked with YOLO and TensorRT for video inference and built a retrieval-augmented generation (RAG) assistant for Vietnamese traffic regulations.

## Featured projects

[![Vietnamese Traffic Law RAG Assistant](./assets/project-rag.svg)](https://github.com/lehongquang1502/vietnamese-traffic-law-rag)

I built a Streamlit assistant that retrieves passages from **151 pages** of Vietnamese traffic penalty regulations. It cites the relevant article, clause, and PDF page in its answers. I evaluated it on a 10-query benchmark and analyzed where retrieval fell short.

`Python` `LangChain (LCEL)` `ChromaDB` `Gemini` `Streamlit` `PyPDF`

[![Vietnamese End-to-End OCR System](./assets/project-ocr.svg)](https://github.com/lehongquang1502/Optical-Character-Recognition)

I worked on text detection and recognition in a three-person team. The pipeline combines CRAFT for text detection with a lightweight CNN–Transformer for recognition. I implemented preprocessing and attention masks for padded inputs and built a dictionary-based post-processor to restore Vietnamese tone marks. The recognizer reached **95.06% character-level accuracy** on a **100,000-sample validation set**.

`Python` `PyTorch` `CRAFT (EasyOCR)` `CNN` `Transformer`

[![Minicloud System](./assets/project-cloud.svg)](https://github.com/lehongquang1502/Minicloud_System)

I implemented backend and infrastructure components for a private cloud lab in a three-person team. The stack includes a Python API, BIND for internal DNS, and an Nginx reverse proxy. It uses isolated Docker networks, exposes monitoring through Prometheus and Grafana, and deploys with a single Docker Compose command.

`Python` `Docker Compose` `BIND` `Nginx` `Prometheus` `Node Exporter` `Grafana`

<details>
<summary>More projects</summary>

- [Visual Question Answering](https://github.com/lehongquang1502/Visual-Question-Answering-) · Answers natural-language questions about images.
- [Machine Learning Models for Classification and Regression](https://github.com/lehongquang1502/Machine-Learning-Models-for-Classification-and-Regression) · Compares models on UCI datasets, from preprocessing to evaluation and analysis of overfitting.
- [Cloud Lab 02](https://github.com/lehongquang1502/cloud_lab02) · Cloud computing lab.

</details>

## Technical skills

### Programming

![Python](https://img.shields.io/badge/Python-254775?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-254775?style=for-the-badge&logo=c&logoColor=white)
![C#](https://img.shields.io/badge/C%23-254775?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-254775?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-254775?style=for-the-badge&logo=javascript&logoColor=F7DF1E)

### Computer vision and model deployment

![PyTorch](https://img.shields.io/badge/PyTorch-14524d?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-14524d?style=for-the-badge&logo=opencv&logoColor=white)
![YOLOv7/v9](https://img.shields.io/badge/YOLOv7%2Fv9-14524d?style=for-the-badge)
![TensorRT](https://img.shields.io/badge/TensorRT-14524d?style=for-the-badge&logo=nvidia&logoColor=white)
![DeepStream](https://img.shields.io/badge/DeepStream-14524d?style=for-the-badge&logo=nvidia&logoColor=white)

Also used `PyTorch Lightning` and `Label Studio`.

### LLMs, data and infrastructure

![LangChain](https://img.shields.io/badge/LangChain-443570?style=for-the-badge&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-443570?style=for-the-badge&logo=googlegemini&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-443570?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-443570?style=for-the-badge&logo=docker&logoColor=white)

Also used `ChromaDB`, `Streamlit`, `MySQL`, `asyncio`, `Docker Compose`, `Nginx`, `Prometheus`, and `Grafana`.

## Experience

### AI Engineer Intern · TMA Solutions

*March–June 2026*

- Contributed to product counting and fire detection modules for a smart manufacturing video analytics project.
- Compared YOLOv7 and YOLOv9 on mean average precision (mAP) and inference latency, and extended a YOLO training codebase to train across multiple datasets.
- Built an asynchronous Python pipeline to import Label Studio annotations into MongoDB using a two-worker queue.
- Converted model weights into TensorRT engines for inference and explored NVIDIA DeepStream and vision-language models for real-time video analytics.

## Education and recognition

- **B.Sc. in Computer Science**, Ton Duc Thang University (2022–2026) · GPA **8.09/10**
- **TDTU Academic Incentive Scholarship**, Very Good category, semester 1 of 2024–2025
- **Python for Data Science, AI & Development**, IBM (2025)
- **Agile & Scrum Framework**, TechBase (2024)

## GitHub activity

<p align="center">
  <a href="https://github.com/lehongquang1502?tab=overview#contribution-activity">
    <img src="https://streak-stats.demolab.com/?user=lehongquang1502&amp;theme=tokyonight&amp;hide_border=true&amp;border_radius=12" width="490" alt="GitHub contribution streak for lehongquang1502">
  </a>
</p>
