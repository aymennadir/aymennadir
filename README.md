# Aymen Nadir

Étudiant en 5e année **Intelligence Artificielle et Science des Données** à l'EMSI (Maroc).
Je m'intéresse surtout à ce qui se passe **après** l'entraînement d'un modèle : le rendre reproductible, le déployer, le surveiller et le réentraîner quand les données changent.

## Projets

### [mlops-sentiment-fr](https://github.com/aymennadir/mlops-sentiment-fr)
Plateforme MLOps complète pour classer des avis de films français (CamemBERT).
Pipeline DVC, suivi et registre MLflow, recherche d'hyperparamètres avec Optuna, API FastAPI, Docker Compose, monitoring Prometheus et Grafana, détection de drift avec Evidently et **réentraînement automatique**. CI GitHub Actions et application mobile React Native.

### [fastfood-pipeline-spark](https://github.com/aymennadir/fastfood-pipeline-spark)
Pipeline de données en temps réel pour une plateforme fictive de livraison de repas.
Les commandes arrivent dans Kafka, Spark Structured Streaming les traite et les range dans un lac MinIO en trois couches (Bronze, Silver, Gold) avec Delta Lake. Analyse de graphes avec GraphFrames et GraphX (Scala). En binôme avec [Mohamed Lemine](https://github.com/MohamedLemine1x).

### [FraudScore : détection de fraudes bancaires](https://github.com/MohamedLemine1x/Pfa-Fraude-bancaire-.) *(PFA)*
Plateforme de scoring des transactions sur PaySim, en binôme avec [Mohamed Lemine](https://github.com/MohamedLemine1x).
XGBoost, LightGBM, stacking et features de graphe (node2vec), explicabilité SHAP, API FastAPI sécurisée (JWT, CSRF, audit), dashboard Streamlit à quatre rôles et parcours de contestation client. Mise en évidence d'une fuite de données dans PaySim : les scores parfaits retombent à une AUC-PR réaliste de 0,77.

### [TP-Mlops](https://github.com/aymennadir/TP-Mlops)
Du référentiel public des médicaments CNOPS (data.gov.ma) à un modèle servi en HTTP : prédire si un médicament est un générique ou un princeps.
Pipeline reproductible DVC, MLflow (suivi, registre, alias de production), orchestration Prefect, carte de modèle et garde-fou d'explicabilité.

## Outils

**Langages** : Python, Scala, TypeScript, SQL
**ML et MLOps** : scikit-learn, XGBoost, LightGBM, SHAP, Hugging Face Transformers, Optuna, MLflow, DVC, Prefect, Evidently
**Données** : Apache Spark, Kafka, MinIO, Delta Lake, pandas
**Déploiement** : FastAPI, Streamlit, Docker, Docker Compose, GitHub Actions, Prometheus, Grafana
