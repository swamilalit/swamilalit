# 🚀 Lalit Swami: Data Science Lead (ML & GenAI), Dubai

[![Portfolio](https://img.shields.io/badge/Portfolio-7D4698?style=for-the-badge&logo=Tor-Browser&logoColor=white)](https://swamilalit.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lalit-swami/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lalit.swami@alumni.iitd.ac.in)
![Profile Views](https://komarev.com/ghpvc/?username=swamilalit&label=Profile%20Views&color=blue&style=for-the-badge)
<!--[![Twitter Badge](https://img.shields.io/badge/-Twitter-blue?style=flat&logo=Twitter&logoColor=white&
link=https://twitter.com/travel_and_tech/)](https://twitter.com/travel_and_tech/)
[![Medium Badge](https://img.shields.io/badge/-Medium-000000?style=flat&labelColor=000000&logo=Medium&link=https://
medium.com/)](https://medium.com/@swamilalit)
[![Website Badge](https://img.shields.io/badge/-Website-yellow?style=flat&logo=google&logoColor=white&link=https://
lalitswami.glitch.me/)](https://lalitswami.glitch.me/)
[![Kaggle Badge](https://img.shields.io/badge/-Kaggle-20BEFF?style=flat&logo=Kaggle&logoColor=white&link=https://
www.kaggle.com/)](https://www.kaggle.com/)
-->


---

<!-- render:summary -->
## 👨‍💼 Professional Summary

I'm a **Data Science Lead at SILQ Finance in Dubai** with **7+ years** of experience taking machine learning and generative AI from prototype to production across FinTech, food tech (F&B), e-commerce and ride-hailing, at SILQ Finance, Kitopi, PayU Finance and OLA. I'm the technical lead for ML and analytics, guiding 2–3 data team members while staying hands-on. IIT Delhi graduate.

### 🎯 What I've built in production
- 📈 **Campaign recommendation engine** for 500+ Deliveroo brands: **$4M+ monthly revenue**, 30%+ YoY ROI growth
- 🍳 **Demand forecasting** for 90+ UAE kitchens: **$200K/month** less waste, $350K/month fewer stock-out losses
- 💬 **Text-to-SQL (RAG)** assistant on Snowflake: **40% fewer** ad-hoc data requests
- 🤖 **Multi-agent conversational recommender** (GenAI) for dine-in bookings, restaurant discovery and loyalty
- 💳 **BNPL credit risk models** whitelisting **30M+ users**, and a collections model (XGBoost, 0.83 AUC) saving $120K+/yr
- 🚕 **Dynamic pricing** (+4% conversion, +6% revenue in 7 cities) and **OCR onboarding automation** ($2M/yr saved)
- 🏦 **Now:** analytics and risk modeling for a **SAR 450M+** B2B lending portfolio across 300+ SMEs
<!-- /render:summary -->

---

## 🛠️ Technical Expertise

### **Machine Learning & AI**
- **Deep Learning:** Neural Networks, CNN, RNN, Transformers
- **NLP:** Text Classification, Sentiment Analysis, Named Entity Recognition
- **Computer Vision:** Image Classification, Object Detection, Gesture Recognition
- **ML Libraries:** scikit-learn, PyCaret, MLflow, XGBoost, LightGBM, TensorFlow, PyTorch
- **MLOps:** Model Deployment, Monitoring, A/B Testing, CI/CD Pipelines
- **Generative AI:** LLMs, RAG, Text-to-SQL, AI Agents & Multi-Agent Systems (LangGraph, LangChain, LlamaIndex), Fine-tuning (LoRA/QLoRA), Prompt Engineering

### **Programming & Big Data**
- **Languages:** Python, R, SQL, Shell Scripting
- **Big Data:** PySpark, Apache Spark, Hadoop, Apache Hive
- **Workflow:** Apache Airflow, Git, Docker, Kubernetes
- **Cloud:** AWS (SageMaker, Lambda, S3, EC2, Redshift)

### **Business Intelligence & Analytics**
- **Visualization:** Power BI, Streamlit, Matplotlib, Plotly
- **Statistical Modeling:** Predictive Analytics, A/B Testing, KPI Optimization
- **Web Scraping:** Selenium, Beautiful Soup, Data Extraction

---

### GitHub Projects
---

Each repo is built end to end: a business question, public data, a measured baseline, then tests, CI, Docker and documented limitations. Every number below is reproducible from the repo.

### **Large Language Models (LLMs)**

<div>
  <img align="left" width="150" height="150" src="images/llm.jpeg" />
  <div style="margin-left:170px">

  **[RAGforRecruiter](https://github.com/swamilalit/RAGforRecruiter)**
  <p>Chat with a pile of resumes and get answers that cite the exact resume lines they came from. Hybrid retrieval (BM25 + embeddings, fused with RRF) reaches <b>nDCG@10 0.912</b> on 64 labelled questions, ahead of keyword-only (0.883) and embedding-only (0.871) search; on paraphrased questions it lifts nDCG from 0.50 to 0.67. Claude · sentence-transformers · Streamlit · Docker</p>
  </div>
</div>
<br clear="left"/>

### **Predictive Modeling & MLOps**

<div>
  <img align="left" width="150" height="200" src="images/machinelearning.jpeg" />
  <div style="margin-left:170px">

  **[AcademicScorePredictor](https://github.com/swamilalit/AcademicScorePredictor)**
  <p>Early-warning system that flags students likely to fail, and says why. With first-term grades it catches <b>89% of failing students</b> while flagging a third of the class, with SHAP reasons on every prediction and a fairness audit by group. XGBoost/LightGBM + Optuna · MLflow model registry · Airflow retraining · FastAPI · Docker · Kubernetes</p>

  **[TravelReviewSentiment](https://github.com/swamilalit/TravelReviewSentiment)**
  <p>Flags negative hotel reviews so complaints are read first. Fine-tuned DistilBERT vs a TF-IDF baseline on 18k TripAdvisor reviews: <b>96.1% vs 96.3% accuracy</b>, so the README weighs DistilBERT's extra complaints caught against its ~85× inference cost. PyTorch · MLflow · FastAPI · Docker · Kubernetes · drift monitoring (PSI)</p>
  </div>
</div>
<br clear="left"/>

### **Recommendation Engine**

<div>
  <img align="left" width="150" height="150" src="images/recomm.jpeg" />
  <div style="margin-left:170px">

  **[TopBitesDiscoverer](https://github.com/swamilalit/TopBitesDiscoverer)**
  <p>Where to eat and what to order, from 333k Google reviews of 2,753 places in Washington DC. Personalised picks (EASE) find the next place a person liked <b>2.4× as often as popularity</b>; a Bayesian top-rated ranking written in SQL, plus the dishes reviewers praise at each place. SQL · SciPy · FastAPI · Streamlit · Docker</p>
  </div>
</div>
<br clear="left"/>

### **Computer Vision**

<div>
  <img align="left" width="150" height="150" src="images/deeplearning.jpeg" />
  <div style="margin-left:170px">

  **[PastaIQ-TypeDetection](https://github.com/swamilalit/PastaIQ-TypeDetection)**
  <p>Identifies 20 pasta types from a photo: ResNet34 with <b>85.6% top-1 and 97.3% top-3</b> accuracy. Converted to ONNX with identical predictions on all 727 held-out images, served on CPU at 33 ms per image. fastai · ONNX Runtime · Gradio · Docker</p>

  **[Hand2CursorTech](https://github.com/swamilalit/Hand2CursorTech)**
  <p>Controls the mouse with hand gestures from a webcam. A One Euro filter cuts cursor shake by <b>61% with 7 px of lag</b> (a moving average lags 200 px), and clicks fire once per gesture. MediaPipe Tasks · OpenCV · tested without a camera</p>
  </div>
</div>
<br clear="left"/>

### **Speech Recognition**

<div>
  <img align="left" width="150" height="150" src="images/speechrecognition.jpg" />
  <div style="margin-left:170px">

  **[Speech2Math](https://github.com/swamilalit/Speech2Math)**
  <p>Say an equation, get the symbols: "x square plus y square equal to z" becomes x² + y² = z. Handles powers, nPr, nCr and integral limits; fixing misheard letters took a 32-phrase test from <b>27 to 29 correct</b> via microphone. SpeechRecognition · Streamlit · Docker</p>
  </div>
</div>
<br clear="left"/>

### **Reinforcement Learning**

<div>
  <img align="left" width="150" height="150" src="images/predictive_modeling_image.png" />
  <div style="margin-left:170px">

  **[PathfinderRL](https://github.com/swamilalit/PathfinderRL)**
  <p>SARSA vs Q-learning scored against the exact optimum from value iteration. Found and fixed a reward-hacking bug where the best strategy was to never finish; Q-learning then reaches the optimum on <b>20 of 20 seeds</b>. NumPy · value iteration · tests</p>
  </div>
</div>
<br clear="left"/>

## 📈 GitHub Statistics

<div align="center">
  
![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=swamilalit&theme=nord_dark&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs?username=swamilalit&show_icons=true&locale=en&layout=compact&theme=nord_dark&hide_border=true)

</div>

---

## 🔗 Connect & Collaborate

I'm always open to discussing **exciting opportunities**, **collaborations**, or **challenging projects** that push the boundaries of what's possible with data science and AI.

**Let's connect and explore how we can create value together!**

- **📧 Email:** lalit.swami@alumni.iitd.ac.in
- **💼 LinkedIn:** [Lalit Swami](https://www.linkedin.com/in/lalit-swami/)
- **🌐 Portfolio:** [swamilalit.github.io](https://swamilalit.github.io/)

---

<div align="center">
  
### 🚀 **Ready to Transform Data into Business Value**
  
*"Data is the new oil, but AI is the refinery that extracts its true value"*

</div>

