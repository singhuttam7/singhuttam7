<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a8a&height=220&section=header&text=Uttam%20Kumar%20Singh&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=AI%20%2F%20ML%20Developer%20%C2%B7%20Research%20Intern%20%40%20IIT%20Ropar&descSize=18&descAlignY=58" alt="Uttam Kumar Singh" />

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/uttam-singh-b936a1310/)
[![Kaggle](https://img.shields.io/badge/KAGGLE-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/uttamkumarsingh7)
[![Gmail](https://img.shields.io/badge/GMAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhuttam786790@gmail.com)
![Profile Views](https://komarev.com/ghpvc/?username=singhuttam7&style=for-the-badge&label=PROFILE+VIEWS&color=1e3a8a)

</div>

## 👨‍💻 About Me

I am a Computer Science and Engineering undergraduate specializing in **Data Science and AI** at **IIIT Senapati, Manipur**, and a **Research Intern at IIT Ropar**. I enjoy taking an AI idea from experiment to working application: preparing data, building models and serving them through APIs and web interfaces.

My current focus is **Generative AI**: retrieval-augmented generation, agentic workflows with LangGraph and LangChain, and multimodal content processing. This builds on hands-on study of machine learning, deep learning, NLP and computer vision, documented across my public repositories.

### 🔬 Research

**Research Intern, IIT Ropar** (December 2026)
- URL-based vs. local image comparison
- Barcode-based ground-truth dataset collection and preparation
- Implementation of a semi-supervised learning research paper

**Research interests:** Large Language Models · NLP · Information Retrieval · RAG · AI Systems

### 🎓 Education

| Qualification | Institution | Score |
|---|---|---|
| B.Tech, CSE (Data Science & AI) | IIIT Senapati, Manipur | CGPI 8.46/10 *(up to 5th semester)* |
| Senior Secondary (XII) | Oasis Sainik School, Rajasthan | 87.20% |
| Secondary (X) | Oasis Sainik School, Rajasthan | 90% |

### 🏅 Leadership and Activities

- Jury member for a college hackathon, evaluating project demonstrations and presentations
- Participated in a college-level hackathon as part of a development team

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,c,cpp,java,dart,js,mysql,postgres" alt="Python, C, C++, Java, Dart, JavaScript, MySQL, PostgreSQL" />

<br/><br/>

![LLMs](https://img.shields.io/badge/LLMs-8A2BE2?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-4682B4?style=flat-square)
![NLP](https://img.shields.io/badge/NLP-2E8B57?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-8A2BE2?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FC521F?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OR-Tools](https://img.shields.io/badge/Google_OR--Tools-4285F4?style=flat-square&logo=google&logoColor=white)

<br/>

<img src="https://skillicons.dev/icons?i=html,css,react,flutter,fastapi,git,github,docker" alt="HTML, CSS, React, Flutter, FastAPI, Git, GitHub, Docker" />

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

</div>

## 📈 Activity Overview

| Focus area | Representative work |
|---|---|
| Generative AI and agents | RAG pipelines, multi-agent systems, AI video assistant |
| Deep learning and NLP | Emotion classification with RNN, LSTM, GRU and BiGRU |
| Applied machine learning | Explainable credit risk analysis |
| Optimisation | Railway maintenance block planning |

<div align="center">

```mermaid
pie showData
    title Public repositories by area
    "Web and Mobile" : 15
    "CS Fundamentals and Programming" : 11
    "ML, DL and Optimisation" : 9
    "Generative AI and Agents" : 7
```

</div>

## 🐍 Contribution Snake
name: Generate contribution snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/snake.svg?color_snake=purple
            dist/snake-dark.svg?palette=github-dark&color_snake=purple

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/singhuttam7/singhuttam7/output/snake-dark.svg" />
  <img width="100%" alt="Contribution snake animation" src="https://raw.githubusercontent.com/singhuttam7/singhuttam7/output/snake.svg" />
</picture>
</div>

## 🚀 Featured Work

| Project | What it does | Built with |
|---|---|---|
| [**GenAI Content Transformation Platform**](https://github.com/singhuttam7/genai-content-transformation-platform) *(in progress)* | Turns text, documents, images, audio and video into summaries, advisories and presentations using RAG | FastAPI, LangGraph, pgvector, React |
| [**RailOptiX**](https://github.com/singhuttam7/railway-automatic-block-planning) | Prioritises railway maintenance tasks and schedules maintenance blocks, with what-if re-optimisation | OR-Tools, FastAPI, React, PostgreSQL |
| [**Credence**](https://github.com/singhuttam7/Credence-Credit-Risk-Analysis) | Predicts loan default risk with calibrated, explainable models | XGBoost, SHAP |
| [**Movie Recommendation System**](https://github.com/singhuttam7/Movie_Recommendation_system) | Recommends similar titles and extracts structured movie details with an LLM | TF-IDF, Grok, FastAPI, Streamlit |

## 📊 GitHub Stats

<div align="center">

<img src="https://streak-stats.demolab.com?user=singhuttam7&theme=tokyonight&hide_border=true" alt="GitHub streak" />

</div>

<div align="center">

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/uttam-singh-b936a1310/)
[![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/singhuttam7)
[![Kaggle](https://img.shields.io/badge/KAGGLE-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/uttamkumarsingh7)
[![Gmail](https://img.shields.io/badge/GMAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhuttam786790@gmail.com)

*Open to AI/ML internships, research collaborations and full-time roles*

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a8a&height=100&section=footer" alt="" />
