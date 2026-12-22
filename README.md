# Aymen Nadir

Étudiant en 5e année **Intelligence Artificielle et Science des Données** à l'EMSI (Maroc).
Je conçois des applications d'IA utilisables de bout en bout : assistants **RAG** qui répondent à partir de documents en citant leurs sources, modèles génératifs adaptés à un domaine, pipelines de données en temps réel et chaînes **MLOps** pour déployer et surveiller les modèles.

## Projets

### [mlops-sentiment-fr](https://github.com/aymennadir/mlops-sentiment-fr)
Plateforme MLOps complète pour classer des avis de films français (CamemBERT).
Pipeline DVC, suivi et registre MLflow, recherche d'hyperparamètres avec Optuna, API FastAPI, Docker Compose, monitoring Prometheus et Grafana, détection de drift avec Evidently et **réentraînement automatique**. CI GitHub Actions et application mobile React Native.

### [srm-rsk-chatbot](https://github.com/aymennadir/srm-rsk-chatbot)
Projet de stage : chatbot d'assistance client pour un opérateur régional d'eau et d'électricité, fondé sur une architecture RAG.
Recherche hybride (dense + BM25, fusion RRF), reranking par cross-encoder, HyDE, mémoire conversationnelle, français et arabe. Interface Chainlit, dashboard d'administration Streamlit et évaluation RAGAS : Recall@6 de 0,95 et faithfulness de 0,96.

### [rag-assistant-scolarite](https://github.com/aymennadir/rag-assistant-scolarite)
Assistant qui répond aux questions récurrentes des étudiants à partir des documents officiels de scolarité, en citant ses sources, et transmet les cas incertains au secrétariat (numéro de demande, réponse par e-mail).
Recherche hybride (E5 + BM25) sur ChromaDB, LLM via Groq ou Claude, deux applications Streamlit (étudiants et secrétariat), 26/26 questions test réussies et fidélité aux sources de 0,96 (RAGAS).

### [fastfood-pipeline-spark](https://github.com/aymennadir/fastfood-pipeline-spark)
Pipeline de données en temps réel pour une plateforme fictive de livraison de repas.
Les commandes arrivent dans Kafka, Spark Structured Streaming les traite et les range dans un lac MinIO en trois couches (Bronze, Silver, Gold) avec Delta Lake. Analyse de graphes avec GraphFrames et GraphX (Scala). En binôme avec [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [hydroinsight](https://github.com/aymennadir/hydroinsight)
Pipeline Big Data et **machine learning** sur 25 ans de pluie journalière et les barrages du bassin du Tensift (données ouvertes data.gov.ma) : Spark SQL, modèles Spark MLlib (régression de la pluie, classification des jours pluvieux par Random Forest, clustering K-Means), Structured Streaming, version Databricks et application Streamlit d'aide à la décision. En binôme avec [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [FraudScore : détection de fraudes bancaires](https://github.com/MohamedLemine1x/Pfa-Fraude-bancaire-.) *(PFA)*
Plateforme de scoring des transactions sur PaySim, en binôme avec [Mohamed Lemine](https://github.com/MohamedLemine1x).
XGBoost, LightGBM, stacking et features de graphe (node2vec), explicabilité SHAP, API FastAPI sécurisée (JWT, CSRF, audit), dashboard Streamlit à quatre rôles et parcours de contestation client. Mise en évidence d'une fuite de données dans PaySim : les scores parfaits retombent à une AUC-PR réaliste de 0,77.

### [zellige-lora](https://github.com/aymennadir/zellige-lora)
Adapter Stable Diffusion 1.5 au zellige marocain avec LoRA (Diffusers, PEFT), à partir de 39 images sous licence libre et sur un seul GPU T4. Évaluation par score CLIP, étude du rang et du nombre de pas, démo Gradio. Projet de groupe avec [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [TP-Mlops](https://github.com/aymennadir/TP-Mlops)
Du référentiel public des médicaments CNOPS (data.gov.ma) à un modèle servi en HTTP : prédire si un médicament est un générique ou un princeps.
Pipeline reproductible DVC, MLflow (suivi, registre, alias de production), orchestration Prefect, carte de modèle et garde-fou d'explicabilité.

### [SchoolSystem](https://github.com/aymennadir/SchoolSystem)
Plateforme Django de gestion scolaire : étudiants, enseignants, classes, absences, emplois du temps et notes, avec un espace par profil.

## Outils

**Langages** : Python, Scala, TypeScript, SQL
**ML et MLOps** : scikit-learn, XGBoost, LightGBM, SHAP, Hugging Face Transformers, Diffusers, PEFT, Optuna, LangChain, RAGAS, MLflow, DVC, Prefect, Evidently
**Données** : Apache Spark, Databricks, Kafka, MinIO, Delta Lake, Qdrant, ChromaDB, pandas, SQLite
**Web et déploiement** : FastAPI, Django, Streamlit, Chainlit, Gradio, Docker, Docker Compose, GitHub Actions, Prometheus, Grafana
