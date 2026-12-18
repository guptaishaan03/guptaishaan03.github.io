---
layout: post
title: "Decoding Michelangelo: Uber's Machine Learning Platform"
date: 2025-09-16
categories: mlops
thumbnail: /assets/thumbnails/uber.svg
image: /assets/thumbnails/uber.svg
---

*By Ishaan Gupta — originally published September 2025, rebuilt with diagrams and video references.*

When your Uber app says **"Driver arriving in 3 minutes,"** that number is not GPS. It is the output of machine learning models scoring live features in milliseconds — and a wrong prediction is not a rounding error. At Uber's scale it means a lost customer, a frustrated driver, or **millions in revenue leaking away a few minutes at a time.**

Uber's answer is **Michelangelo**, its ML-as-a-service platform: the system that makes sure the right data flows in, the right models get trained, and the right predictions reach your phone in time. This article breaks down how it works, step by step — and what it teaches anyone building ML systems today.

> **⏱ The 30-second brief**
> **What it is:** Uber's ML platform — one paved road from raw data to production predictions, shared by every team.
> **Core techniques:** one feature store fed by *dual pipelines* (batch + streaming) so training and serving use identical features · a standardized 6-step lifecycle · monitoring wired back into retraining.
> **Steal this for your system:** if training and serving compute features differently, your model is lying in production. And make the right way the *easy* way — a platform beats heroics.

## The problem: ML before the platform

Before 2015, Uber was growing explosively — new cities, new products — but its ML work was fragmented in ways that will sound familiar to anyone who has shipped models:

- **Local experiments.** Data scientists built models in R or scikit-learn, on their laptops.
- **Manual deployments.** Every production model needed a custom, one-off system built around it.
- **No standardization.** No unified pipelines, no shared way to track experiments or store results.
- **No prioritization.** A model worth $10 got the same attention as one driving $10M.

![ML at Uber before the platform: four anti-patterns](/assets/diagrams/chaos.svg)

**The result was the classic ML anti-pattern stack: ad-hoc workflows, duplicated effort, and models nobody could reproduce or scale.** MLOps barely existed as a discipline — but at millions of trips a day, Uber couldn't wait for the tooling industry to catch up. It built the platform itself.

## The fix: one workflow, six steps

Michelangelo standardizes the entire ML lifecycle into **six steps**, the same for every team:

![Michelangelo's six-step workflow](/assets/diagrams/lifecycle.svg)

1. **Manage data** — build the features models will consume
2. **Train models** — distributed training, from decision trees to deep networks
3. **Evaluate models** — every run recorded and compared in a model repository
4. **Deploy models** — three deployment modes, matched to the use case
5. **Make predictions** — online in milliseconds, or offline in bulk
6. **Monitor predictions** — live accuracy checks that feed back into retraining

Everything below is one of these steps, in depth.

## Step 1 — Manage data: two pipelines, one feature store

Uber's use cases — ETA prediction, surge pricing, fraud detection, demand forecasting, recommendations — each need features computed in specific ways, at very different speeds. Michelangelo's answer is a **dual-pipeline architecture**:

![Offline and online pipelines feeding the Feature Store](/assets/diagrams/dual-pipeline.svg)

**Offline pipelines (HDFS + Spark).** Transactional and log data lands in a data lake on HDFS. Data scientists write Hive SQL, executed by Spark across many machines, to produce features like *average driver acceptance rate* or *long-term demand by region*. These power **batch training** on historical data and **batch prediction** — nightly churn scores, next-day demand forecasts.

**Online pipelines (Kafka + Samza + Cassandra).** Some features are worthless if they're an hour old. Live events stream through Kafka; Samza computes features in real time — *average meal prep time in the last hour*; Cassandra serves them at low latency, so when you place an order, **the model already has features that are seconds old, not days.**

Uber then serves online features two ways, depending on how fast each feature changes:

- **Batch precompute** — slow-changing features are computed in bulk and periodically loaded into Cassandra. *Example: 7-day average prep time.* Cheap, simple, fresh enough.
- **Near-real-time compute** — fast-changing features are recomputed continuously from the Kafka stream, and logged back to HDFS for retraining. Essential when the feature *is* the current state of the world.

### The Feature Store

Teams kept rebuilding the same features — *average restaurant prep time* is useful for ETA prediction **and** restaurant ranking **and** dispatch. So Uber built a **Feature Store**: a central registry where a feature is published once, with an owner, a description, and an SLA — and any team can consume it by referencing its canonical name in a model config.

![The Feature Store: publish once, consume everywhere](/assets/diagrams/feature-store.svg)

**This is the single most copied idea in the whole platform.** It is why "feature store" is now a product category. Reuse killed duplication, and — just as important — the *same* feature definition serves training and production, which removes an entire class of train/serve skew bugs.

## Step 2 — Train models: configuration in, distributed job out

Training in Michelangelo is **offline and distributed**, across clusters managed by YARN or Mesos, and supports everything from decision trees and k-means to time-series models and deep neural networks, on billions of samples.

Every job starts from a **model configuration file**: model type, hyperparameters, feature transformations (written in a DSL), and compute resources. Submit the config, and the platform launches and manages the distributed job. Two features make training smarter than the default "run it and see":

![Training: config in, distributed job out — with hyperparameter search and partitioned models](/assets/diagrams/training.svg)

- **Hyperparameter search.** Instead of hand-tuning learning rates and tree depths, the platform runs many jobs in parallel and selects the best-performing configuration automatically.
- **Partitioned models.** ETA patterns in New York are not ETA patterns in Mumbai. Training data can be split by a user-defined key (like city) so each partition gets its own model — and **if a partition has too little data, it falls back to a parent model** (state or country level). Local accuracy where data supports it, global robustness where it doesn't.

Jobs can be launched and watched from a web UI or driven entirely through APIs — which is what makes automated retraining possible.

## Step 3 — Evaluate models: every experiment becomes an asset

Uber's teams train **hundreds of models that never reach production.** Michelangelo treats those "failures" as institutional knowledge instead of waste. Every trained model is stored as a **versioned object in a Model Repository** (backed by Cassandra), with a complete record:

![What the Model Repository keeps for every model](/assets/diagrams/evaluation.svg)

- **Training metadata** — who trained it, when, and the full configuration
- **Data references** — links to the training/test datasets, feature distributions, and feature-importance analysis (partial dependence plots, histograms)
- **Performance metrics** — the right report for the model type: fitted-vs-residual and error percentiles for regression, tree visualizations for decision trees, ROC / PR curves / confusion matrices as standard
- **Artifacts** — the full learned parameters, plus summary statistics

**The lesson: evaluation is not a gate at the end of training, it's a memory.** Because every run is recorded and comparable side by side, the next experiment starts from evidence instead of folklore.

## Step 4 — Deploy models: three modes, chosen by latency

![Three deployment modes from one Model Repository](/assets/diagrams/deployment.svg)

One model, three ways to ship it:

- **Offline deployment** — the model runs inside a Spark job and scores massive datasets in bulk. *Nightly at 2 AM: which drivers are likely to churn next month?* No latency requirement; throughput is everything.
- **Online deployment** — the model runs in a prediction-service cluster (hundreds of machines) and answers over the network, in real time. *You place an UberEATS order; the ETA comes from a live call with the order's features.*
- **Library deployment** — the model is packaged as a Java library (JAR) and embedded directly inside another service, invoked like a function call. *Fraud scoring inside the transaction path — no network hop, because there is no time for one.*

**The platform doesn't force one serving pattern on every problem. The deployment mode is a per-use-case decision about how fast the answer has to arrive.**

## Step 5 — Make predictions, and Step 6 in disguise: referencing models

Raw data isn't model-ready. At prediction time, features pass through the same **DSL transformations** used in training — cleaning, formatting, consistency — are assembled into a feature vector, and scored: instantly for online requests, in bulk for offline jobs written back to Hive.

What makes this safe at scale is how models are **referenced**:

![Gradual rollout: UUIDs, tags, and instant switching](/assets/diagrams/rollout.svg)

- **Every model has a UUID and an optional tag (alias).** A prediction request carries the UUID or tag, and routing just follows it.
- **Seamless switching.** If a new model uses the same features, point the existing tag at it — **the serving container picks it up with zero client changes.**
- **Gradual rollouts.** Or give the new model its own UUID and shift traffic a little at a time, watching it earn trust.
- **A/B testing at scale.** Multiple models, live traffic split across them, decisions made on measured outcomes.

Scaling itself is almost boring — deliberately. **Models are stateless and share nothing, so scaling out means adding hosts** behind the load balancer for online serving, or adding Spark executors for offline jobs.

## Step 6 — Monitor predictions: models rot, pipelines break

A model is trained on yesterday's world. Traffic, weather, driver supply, and demand all move — and **if a data pipeline silently degrades, even a perfect model produces garbage.** So Michelangelo monitors both:

![Monitoring: log predictions, compare against reality, alert and retrain](/assets/diagrams/monitoring.svg)

- **Prediction logging** — a sample of predictions is logged and later compared against what actually happened, catching accuracy drift early
- **Metrics tracking** — regression models are followed on R², RMSE, and MAE, wired into Uber's monitoring and alerting, so teams see trends and get paged before users do

## The management plane

Underneath all of it sits a **management plane**: the application behind the web UI and API, integrated with monitoring and alerting, plus a **workflow system** that orchestrates the batch pipelines, training jobs, prediction jobs, and deployments. It's the unglamorous layer that turns six good steps into one operable system.

## Watch it from the source

- **[Science at Uber: Powering Machine Learning at Uber](https://www.uber.com/en-CI/blog/uber-science-machine-learning-platform/)** — Uber's own video walkthrough of Michelangelo, from a handful of models to thousands
- **[Michelangelo Learners and Transformers](https://www.uber.com/blog/three-approaches-to-scaling-machine-learning-with-uber-seattle-engineering)** — Uber Seattle engineering talk on Michelangelo's logical and physical workflows
- **[Mike Del Balso on the lessons of Michelangelo](https://www.youtube.com/watch?v=6cIxCtOCoo0)** — the platform's PM lead, later co-founder of Tecton, on why great models need great features
- **[Accelerating ML at Uber with the Palette Feature Store](https://youtu.be/VJYM0tpfiL0)** — Feature Store Summit talk on Michelangelo's feature platform in production
- **[Michelangelo: Going Open Source](https://confs.space/conf/mlops-world-genai-summit-2025/michelangelo-uber-s-ml-platform-going-open-source/)** — MLOps World / GenAI Summit 2025: where the platform is heading now

## The five lessons I take from Michelangelo

1. **Standardization is the foundation.** One six-step workflow replaced dozens of one-off systems. Platforms win by making the right path the easy path.
2. **Customize where the business differs.** Dual pipelines, partitioned models, three deployment modes — the platform bends where use cases genuinely differ, and nowhere else.
3. **Automate the repetitive, keep the judgment.** Feature reuse, hyperparameter search, tag-based switching — automation removed toil *and* risk at the same time.
4. **Monitor the model and the data feeding it.** Prediction checks plus pipeline health. Most production ML failures are data failures wearing a model's clothes.
5. **Learn from every model — including the ones that never ship.** A repository that remembers everything turns failed experiments into compounding knowledge.

## Why this matters to my own work

I keep coming back to Michelangelo because the same patterns show up, at smaller scale, in everything I build now. My [LLM gateway](https://github.com/guptaishaan03/llm-gateway) is a management plane problem — routing, fallback, cost and latency telemetry, an eval gate before anything ships. My [AML investigation agent](https://github.com/guptaishaan03/AML_Investigation_Agent) borrows the evaluation lesson directly: **a deterministic policy engine decides, the LLM only narrates, and every decision is logged so it can be audited and compared** — Michelangelo's model repository, applied to agent decisions. And the feature-store lesson — *define it once, reuse it everywhere, keep training and serving identical* — is just the agent-era version of a context layer.

**MLOps was never really about models. It's about building the system around the model so the model can be trusted.** Michelangelo is still the clearest proof of that I've found.

---

**Source:** Hermann, J. & Del Balso, M., ["Meet Michelangelo: Uber's Machine Learning Platform,"](https://www.uber.com/en-IN/blog/michelangelo-machine-learning-platform/) Uber Engineering Blog, Sept 2017 — plus the talks linked above.
