<h1 align="center">Hi, I'm Hasin Almas Sifat 👋</h1>
<h3 align="center">AI Researcher | Deep Learning Lead | Applied AI Engineer</h3>

<p align="center"><em>Modeling language. Decoding decisions.</em></p>

<p align="center">
  <a href="https://almassifat.github.io/"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=17&amp;duration=2800&amp;pause=650&amp;color=5E8DDF&amp;center=true&amp;vCenter=true&amp;repeat=false&amp;width=680&amp;height=42&amp;lines=Building+evidence-grounded+AI+systems;Deep+learning+%E2%80%A2+NLP+%E2%80%A2+Computer+vision;From+research+to+reliable+AI+applications" alt="AI engineering, deep learning, multilingual NLP and computer vision" /></a>
</p>

<p align="center">
  <a href="https://almassifat.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-214CCC?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" /></a>
  <a href="https://scholar.google.com/citations?user=hOtD55QAAAAJ&amp;hl=en"><img alt="Google Scholar" src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&amp;logo=googlescholar&amp;logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/hasin-almas-sifat/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="https://www.researchgate.net/profile/Hasin-Sifat"><img alt="ResearchGate" src="https://img.shields.io/badge/ResearchGate-008C7D?style=for-the-badge&amp;logo=researchgate&amp;logoColor=white" /></a>
  <a href="https://orcid.org/0009-0004-4690-095X"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-6B9028?style=for-the-badge&amp;logo=orcid&amp;logoColor=white" /></a>
</p>

<p align="center">
  <a href="#engineering">AI Engineering</a> ·
  <a href="#research">Research</a> ·
  <a href="#toolkit">Tech Stack</a> ·
  <a href="#activity">Activity</a> ·
  <a href="#contact">Contact</a>
</p>

---

### 🔬 About Me

AI Researcher, Applied AI Engineer and Deep Learning Team Lead at [NEDAAS Lab](https://nedaas.org/). I work across the AI development lifecycle: data preparation, model design, training, evaluation, explainability, API integration and application development. My focus is on translating research into practical, reliable AI systems.

- **Generative AI & NLP:** LLM integration, prompt engineering, RAG, multilingual retrieval, Transformer fine-tuning.
- **Computer Vision & Multimodal AI:** ViT, CNNs, attention mechanisms, image captioning, medical image segmentation and classification.
- **Trustworthy & Efficient AI:** Model interpretability, hybrid ensembles, evaluation, latency and resource-aware model selection.
- **Open to:** PhD opportunities, Research Associate positions, research collaborations and applied AI engineering roles.

<a name="engineering"></a>

### ⚙️ Applied AI Engineering

<p align="center">
  <img src="./profile-assets/ai-workflow.svg" alt="Illustrative AI engineering lifecycle: data, model or retrieval, evaluation, API inference, human review" width="100%" />
</p>

| Project | Architecture & capabilities | Core stack |
|---|---|---|
| 🩺 [MediAssist AI](https://github.com/almassifat/MediAssistAI) | Medical report understanding: PDF/image ingestion, OCR, regex-based field extraction, reference-range flagging, bilingual LLM explanations and contextual Q&A. | Python, FastAPI, Streamlit, Groq API, Google Vision API, Tesseract, Pillow, pdf2image, Pydantic |
| 💬 [Relay AI](https://github.com/almassifat/Relay-AI) | Bilingual RAG copilot: document chunking, BM25, character-level TF-IDF, reciprocal rank fusion, citation checks, human review and retrieval evaluation. | Python, FastAPI, Uvicorn, scikit-learn, Groq API, pypdf, SQLite, HTML/CSS/JavaScript |
| 🤖 [GenAI Assistant](https://github.com/almassifat/Gen-AI-Assistant-) | Modular LLM service with REST endpoints, reusable prompt templates, validated schemas, provider configuration and an interactive UI. | Python, FastAPI, Uvicorn, Streamlit, OpenAI SDK, Groq, Pydantic, python-dotenv |

<details>
<summary><strong>🩺 Explore MediAssist AI — OCR to LLM pipeline</strong></summary>

```text
Report image or PDF
  → OCR + preprocessing
  → Structured laboratory values and reference ranges
  → Groq-powered bilingual explanation
  → Streamlit interface and contextual Q&A
```

**Engineering decisions:** Separate OCR, parsing, LLM inference and interface services; preserve extracted data for inspection. It is an explanatory prototype, not a substitute for clinical judgment.

[Explore source code and architecture](https://github.com/almassifat/MediAssistAI)

</details>

<details>
<summary><strong>💬 Explore Relay AI — evidence-grounded RAG</strong></summary>

```text
Policy documents → extraction / chunking → SQLite
       Query → BM25 + character TF-IDF → rank fusion
       Retrieved passages → Groq → citation checks → human review
```

**Engineering decisions:** Sparse hybrid retrieval, multilingual handling, evidence validation and reproducible retrieval diagnostics; REST endpoints and a local compatibility backend.

[Explore source code and architecture](https://github.com/almassifat/Relay-AI#system-architecture)

</details>

<details>
<summary><strong>🤖 Explore GenAI Assistant — modular LLM services</strong></summary>

- FastAPI routes for topic explanation, question answering and summarization.
- Pydantic request/response schemas, reusable prompt templates, OpenAI-compatible provider configuration and a Streamlit UI.

[Explore source code](https://github.com/almassifat/Gen-AI-Assistant-)

</details>

<a name="research"></a>

### 🧠 Machine Learning & Research Implementations

| Project | Model architecture / research contribution | Libraries & tools |
|---|---|---|
| 🧠 [BrainX-SegNet](https://github.com/almassifat/BrainX-SegNet) | Multi-task MRI analysis using a CNN encoder, CBAM, lightweight Transformer bottleneck, U-Net decoder and soft-mask-guided classification. | Python, TensorFlow/Keras, OpenCV, scikit-learn, NumPy, Pandas |
| 🖼️ [Bangla Image Captioning](https://github.com/almassifat/Image-Caption-generation_Vision-Transformer-) | Vision Transformer encoder, gated cross-attention fusion and Transformer decoder for Bangla image-to-text generation; BNLIT dataset. | Python, PyTorch, torchvision, SentencePiece, NLTK, Pillow |
| 📈 [BrainXAI](https://github.com/almassifat/BRAINXAI) | EEG emotion classification with a feature-based MLP, LIME explanations and model evaluation. | Python, PyTorch, LIME, scikit-learn, NumPy, Pandas |
| 🗂️ [BanglaDial-Abuse](https://github.com/almassifat/Bangla-Regional-Dialect-Abusive-Dataset) | Corpus-grounded synthetic research dataset: 1,000 balanced examples across four regional Bangla varieties. | Bengali-script text, XLSX, Python/Pandas and scikit-learn usage examples |
| 📝 [BERT Variant Analysis](https://github.com/almassifat/NLP-BERT-Variant-Analysis) | Comparative IMDb sentiment classification across BERT, RoBERTa, DistilBERT, ALBERT and XLNet. | Python, PyTorch, Hugging Face Transformers |
| 📊 [MLP-XGBoost Ensemble](https://github.com/almassifat/MLP-XGBoost-Ensemble-Model) | Text embeddings and engineered numerical features; MLP + gradient boosting with probability averaging and SHAP analysis. | Python, PyTorch, Hugging Face, XGBoost, SHAP |

<details>
<summary><strong>🔍 Explore model architectures and evaluation</strong></summary>

| Research direction | Techniques |
|---|---|
| Medical imaging | CNN + CBAM + Transformer bottleneck, U-Net decoding and segmentation-guided classification. |
| Vision-language alignment | ViT encoder, gated cross-attention and Transformer decoding for Bangla captions. |
| Explainability | LIME for EEG models and SHAP for feature-level interpretation in hybrid ensembles. |
| Transformer benchmarking | BERT-family fine-tuning, F1, MCC and ROC-AUC-based comparisons. |

[View publications and research questions](https://almassifat.github.io/#research-questions)

</details>

**Additional software projects:** [Athlete Fitness Tracker](https://github.com/almassifat/Athlete-Fitness-Tracker-) — PHP, MySQL, MVC, AJAX, Chart.js · [Space Sentials](https://github.com/almassifat/Space-Sentials-GLUT) — C++ and OpenGL/GLUT · [Research Portfolio](https://almassifat.github.io/) — React, TypeScript, Vite, GSAP and GitHub Pages · [Computer Vision experiments](https://github.com/almassifat/CVPR).

<a name="toolkit"></a>

### 🛠️ Languages & Technical Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

| Domain | Languages, libraries & tools |
|---|---|
| **Programming & scripting** | Python, C++, Java, C#, JavaScript, TypeScript, PHP |
| **Web & data languages** | SQL, HTML5, CSS3 |
| **Deep learning & ML** | PyTorch, TensorFlow, Keras, scikit-learn, XGBoost |
| **NLP & Generative AI** | Hugging Face Transformers, SentencePiece, NLTK, Groq API, OpenAI SDK |
| **Computer vision & OCR** | OpenCV, torchvision, Pillow, Tesseract, pytesseract, pdf2image, Google Vision API |
| **Data science & XAI** | NumPy, Pandas, Matplotlib, Plotly, SHAP, LIME |
| **Backend & integration** | FastAPI, Uvicorn, Pydantic, HTTPX, Requests, python-dotenv, REST APIs |
| **Databases & frontend** | SQLite, MySQL, Streamlit, React, Vite, GSAP, Chart.js |
| **Development & testing** | Git, GitHub, GitHub Actions, Jupyter, Google Colab, VS Code, unittest |
| **Additional tools** | Docker, Jira, Roboflow |

<details open>
<summary><strong>🧪 Engineering Practice</strong></summary>

- Data ingestion, preprocessing, feature engineering and reproducible experiments
- Transformer-based model development, fine-tuning and comparative evaluation
- Model evaluation with F1, MCC, ROC-AUC and confusion matrices; SHAP and LIME analysis
- REST API design, modular service architecture, input validation, provider abstraction and configuration management
- Retrieval diagnostics, automated backend tests and GitHub Actions workflows
- Research prototypes intended for evaluation and human review, with documented deployment and validation limitations

</details>

### 🏆 Research and Recognition

- 🏅 **Best Paper Award** — CITIC 2025, Malaysia ([AIUB announcement](https://www.aiub.edu/aiub-students-win-best-paper-award-at-citic-2025-malaysia)).
- 🔬 **Research grant** — National BioMed Health ResearchCon 2025 (team award).
- 📄 Explore my [research agenda and publication library](https://almassifat.github.io/#publications).

<a name="contact"></a>

### ✉️ Contact

[![Email](https://img.shields.io/badge/Email-hasin.almas.sifat%40gmail.com-344766?style=flat-square&logo=gmail&logoColor=white)](mailto:hasin.almas.sifat@gmail.com)

**Portfolio:** [almassifat.github.io](https://almassifat.github.io/)

<a name="activity"></a>

### 📊 GitHub Activity

<p align="center">
  <a href="https://github.com/almassifat?tab=repositories"><img src="https://github-readme-stats.vercel.app/api?username=almassifat&amp;theme=transparent&amp;hide_border=true&amp;show_icons=true" alt="GitHub activity statistics" /></a>
  <a href="https://github.com/almassifat?tab=repositories"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=almassifat&amp;layout=compact&amp;theme=transparent&amp;hide_border=true" alt="Public repository language breakdown" /></a>
</p>

<p align="center">
  <a href="https://github.com/almassifat?tab=repositories">Browse all repositories</a> ·
  <a href="https://almassifat.github.io/">Explore full portfolio</a>
</p>
