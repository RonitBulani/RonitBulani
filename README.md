# Hi, I'm Ronit

I'm a Lancaster University Data Science graduate with a background in marketing strategy and performance marketing. I enjoy working through the practical side of data and AI projects: understanding a problem, getting the data into a usable form, testing different approaches and explaining what the results can actually support.

My work spans machine learning, RAG applications, data engineering and analytics. I'm currently looking for opportunities in **data science, AI/ML, analytics and related engineering roles**, primarily across the UK, and I'm open to suitable international opportunities.

## Selected projects

### [Applied ML Systems — model evaluation and local inference](https://github.com/RonitBulani/applied-ml-systems)

Three applied ML case studies built around different prediction problems. For **NYC 311**, I trained a classifier to identify requests that took more than 72 hours to close, using chronological development validation and a saved model served locally with **FastAPI and Docker**. The selected model achieved **0.948 ROC-AUC** and **0.812 average precision** on the 2025 development data.

For **Olist**, I compared models for ranking retrospectively delivered orders by late-delivery risk, with chronological folds and **MLflow** experiment tracking. The work includes data checks, calibration diagnostics and documented limits on operational use.

For **NASA C-MAPSS**, I estimated the remaining operating life of simulated turbofan engines. The model achieved **18.65 cycles MAE**, compared with **34.39 cycles** for the age-based baseline, with equal weighting across the four simulation subsets.

[Code, results and architecture](https://github.com/RonitBulani/applied-ml-systems) · [Evaluation decisions](https://github.com/RonitBulani/applied-ml-systems/blob/main/docs/portfolio_evidence_walkthrough.md)

### [ParliamentAI — GraphRAG and full-stack research application](https://github.com/RonitBulani/graphrag-uk-parliament)

This began as research into whether graph-guided retrieval could help answer questions that draw on several parliamentary speeches. I processed **39,423 Brexit-related speeches**, built a knowledge graph and vector retrieval pipeline, and compared GraphRAG with a hybrid RAG baseline using **50 evaluation questions**. GraphRAG improved speaker diversity, while other evaluation results were mixed.

I then developed **ParliamentAI**, a local **FastAPI and React** application for asking questions, examining cited speeches, filtering evidence and saving or exporting research conversations. It includes Docker and automated tests.

[Application and screenshots](https://github.com/RonitBulani/graphrag-uk-parliament) · [Research results](https://github.com/RonitBulani/graphrag-uk-parliament/blob/main/results/RESULTS.md)

### [UK Procurement Intelligence — data engineering and reporting](https://github.com/RonitBulani/procurement-intelligence)

I used **BigQuery, dbt, Python and Power BI** to analyse UK public procurement data and its reporting gaps. The original work covered **50,265 procurement processes** and **60,344 award records**. With most award amounts missing, I focused on record coverage and data quality rather than reporting an unreliable total spending figure.

I later built a separate **OCDS release-processing pilot**, including checks for incremental updates, reproducible data transformations and isolated warehouse validation. The pilot is documented as a controlled engineering workflow, not an unattended production pipeline.

[Pipeline, dashboard and validation](https://github.com/RonitBulani/procurement-intelligence)

### [Byzantine-resilient communication for multi-agent RL](https://github.com/RonitBulani/byzantine-resilient-marl-comms)

In a five-person university project, I led the **Byzantine attacks and communications** work. I implemented four message attacks and communication approaches including broadcast, gossip, trimmed mean and reputation-based aggregation. The team evaluated MAPPO and iPPO in a cooperative pursuit setting. The portfolio extract focuses on my components and documents the experiment's shared-information limitation.

[My contribution and results](https://github.com/RonitBulani/byzantine-resilient-marl-comms)

### [Amazon product analytics — PostgreSQL and clustering](https://github.com/RonitBulani/amazon-product-clustering-postgres)

My part of another university group project focused on **exploratory data analysis, PostgreSQL queries and indexing, and unsupervised product clustering**. I compared K-Means, Bisecting K-Means and Gaussian Mixture Models using text and numerical features, and documented the limitations of comparing their clustering diagnostics.

[Notebooks and results](https://github.com/RonitBulani/amazon-product-clustering-postgres)

## MSc dissertation — Network Rail

I worked with **Network Rail** to make railway drainage deterioration matrices easier to update as new inspection records become available. I reproduced an established **continuous-time Markov modelling** approach in Python, then built data-preparation, estimation and validation steps around it.

I tested the methodology using simulation, temporal holdout evaluation, diagnostics and uncertainty checks, and explored differences over time, by material and between structural and service condition. The resulting Python matrices were accepted by Network Rail for integration into its asset-planning workflow. The underlying industry data and project code are not public.

## Tools I've worked with

**Languages and analysis:** Python, SQL, pandas, NumPy, SciPy, scikit-learn, PostgreSQL

**Data and ML systems:** BigQuery, dbt, Power BI, MLflow, FastAPI, Docker, GitHub Actions

**RAG and applications:** NetworkX, ChromaDB, embeddings, retrieval evaluation, React

My earlier work in marketing strategy and performance marketing also shaped how I approach these projects: I try to connect technical choices to the problem being solved and communicate the trade-offs clearly.
