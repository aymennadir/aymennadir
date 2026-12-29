# Aymen Nadir

Fifth-year student in **Artificial Intelligence and Data Science** at EMSI (Morocco).
I build AI applications that work end to end: **RAG** assistants that answer from documents and cite their sources, generative models adapted to a specific domain, real-time data pipelines, and **MLOps** workflows to deploy and monitor models.

## Projects

### [mlops-sentiment-fr](https://github.com/aymennadir/mlops-sentiment-fr)
A complete MLOps platform that classifies French movie reviews (CamemBERT).
DVC pipeline, MLflow tracking and model registry, hyperparameter search with Optuna, FastAPI API, Docker Compose, Prometheus and Grafana monitoring, drift detection with Evidently and **automatic retraining**. GitHub Actions CI and a React Native mobile app.

### [srm-rsk-chatbot](https://github.com/aymennadir/srm-rsk-chatbot)
Internship project: a customer support chatbot for a regional water and electricity utility, built on a RAG architecture.
Hybrid search (dense + BM25, RRF fusion), cross-encoder reranking, HyDE, conversation memory, French and Arabic. Chainlit interface, Streamlit admin dashboard and RAGAS evaluation: Recall@6 of 0.95 and faithfulness of 0.96.

### [rag-assistant-scolarite](https://github.com/aymennadir/rag-assistant-scolarite)
An assistant that answers students' recurring questions from official academic documents, cites its sources, and forwards uncertain cases to the registrar's office (request number, reply by email).
Hybrid search (E5 + BM25) on ChromaDB, LLM through Groq or Claude, two Streamlit apps (students and registrar's office), 26/26 test questions passed and a faithfulness score of 0.96 (RAGAS).

### [fastfood-pipeline-spark](https://github.com/aymennadir/fastfood-pipeline-spark)
A real-time data pipeline for a fictional food delivery platform.
Orders arrive in Kafka, and Spark Structured Streaming processes them and stores them in a three-layer MinIO data lake (Bronze, Silver, Gold) with Delta Lake. Graph analysis with GraphFrames and GraphX (Scala). Built with [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [hydroinsight](https://github.com/aymennadir/hydroinsight)
A Big Data and **machine learning** pipeline covering 25 years of daily rainfall and the dams of the Tensift basin (open data from data.gov.ma): Spark SQL, Spark MLlib models (rainfall regression, rainy-day classification with Random Forest, K-Means clustering), Structured Streaming, a Databricks version and a Streamlit decision-support app. Built with [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [FraudScore: bank fraud detection](https://github.com/MohamedLemine1x/Pfa-Fraude-bancaire-.) *(end-of-year project, PFA)*
A transaction scoring platform based on PaySim, built with [Mohamed Lemine](https://github.com/MohamedLemine1x).
XGBoost, LightGBM, stacking and graph features (node2vec), SHAP explainability, a secured FastAPI API (JWT, CSRF, audit), a Streamlit dashboard with four roles and a customer dispute workflow. The project exposed a data leak in PaySim: the perfect scores drop to a realistic AUC-PR of 0.77.

### [traffic-sign-recognition-hog-svm-yolov8](https://github.com/aymennadir/traffic-sign-recognition-hog-svm-yolov8)
Traffic sign recognition and detection, combining classical computer vision and deep learning.
HOG + linear SVM classification into the 43 GTSRB classes (90.25% accuracy on the official test set), YOLOv8s detection fine-tuned on four sign categories (mAP@50 of 96.4%), and a hybrid video pipeline that chains the two. FastAPI API and Streamlit interface. Built with [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [zellige-lora](https://github.com/aymennadir/zellige-lora)
Adapting Stable Diffusion 1.5 to Moroccan zellige with LoRA (Diffusers, PEFT), using 39 freely licensed images and a single T4 GPU. CLIP score evaluation, study of the rank and number of steps, Gradio demo. Group project with [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [TP-Mlops](https://github.com/aymennadir/TP-Mlops)
From the public CNOPS drug reference list (data.gov.ma) to a model served over HTTP: predicting whether a drug is a generic or a brand-name product.
Reproducible DVC pipeline, MLflow (tracking, registry, production alias), Prefect orchestration, model card and explainability safeguard.

### [SchoolSystem](https://github.com/aymennadir/SchoolSystem)
A Django school management platform: students, teachers, classes, absences, timetables and grades, with a dedicated area for each role.

## Tools

**Languages**: Python, Scala, TypeScript, SQL
**ML and MLOps**: scikit-learn, XGBoost, LightGBM, SHAP, Hugging Face Transformers, Diffusers, PEFT, Optuna, LangChain, RAGAS, MLflow, DVC, Prefect, Evidently
**Data**: Apache Spark, Databricks, Kafka, MinIO, Delta Lake, Qdrant, ChromaDB, pandas, SQLite
**Web and deployment**: FastAPI, Django, Streamlit, Chainlit, Gradio, Docker, Docker Compose, GitHub Actions, Prometheus, Grafana
