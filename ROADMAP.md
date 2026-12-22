# Roadmap 2025-2030

**Goal:** Robotics Software Engineer (C++, ROS 2) who develops, integrates and validates AI on real robots.

## 2025: ML Foundations

### Titanic: Classification

- **Status:** Completed
- **Objective:** Build a reproducible classification pipeline from baseline to improved model.
- **Stack:** Pandas, Scikit-Learn
- **Deliverables:** Pipeline, metrics (Precision / Recall / F1), model comparison.

### House Prices: Regression

- **Status:** Completed
- **Objective:** Build a regression project with error analysis and integrated ML industrialization.
- **Stack:** Pandas, Scikit-Learn, MLflow, GitHub Actions, Docker, FastAPI
- **Deliverables:** Metrics (MAE / RMSE), error analysis, experiment tracking, CI, API endpoints (`/predict`, `/health`), and reproducible artifacts.

---

## 2026: Deep Learning & Industrial Vision

### CNN MNIST: Deep Learning Vision

- **Status:** Completed
- **Objective:** Learn CNN fundamentals and master stable training.
- **Stack:** PyTorch, torchvision
- **Deliverables:** Notebook, training curves, short report on overfitting and augmentation.

### CNN CIFAR-10: Advanced Vision

- **Status:** Completed
- **Objective:** Increase complexity with real-image classification using transfer learning and fine-tuning strategies.
- **Stack:** PyTorch, torchvision, ResNet18
- **Deliverables:** 3 comparative runs (41% → 95.5% accuracy), fine-tuning strategy analysis, dynamic comparison report, training curves, overfitting detection and analysis.

## 2026: Industrial Vision

### Smart Inspection Edge Platform: Industrial Vision

- **Status:** Completed (December 2026)
- **Repository:** [smart-inspection-edge-platform](https://github.com/dhesdin/smart-inspection-edge-platform)
- **Positioning:** First step toward robotics software, focused on the perception layer of an industrial system.
- **Objective:** Build an anomaly detection application for industrial components.
- **Dataset:** MVTec AD
- **Stack:** PyTorch, FastAPI, Streamlit, Docker Compose, GitHub Actions
- **Deliverables:** PaDiM and STFPM re-implemented from scratch, pre-registered P95 decision threshold, API endpoints (`/health`, `/models`, `/predict`, `/metrics`), Streamlit dashboard, PDF session report, Docker Compose (2 services), CI pipeline (ruff + pytest, 229 tests).
- **Results on `cable`:** STFPM F1 0.795 (Precision 0.969, Recall 0.674), image AUROC 0.936; PaDiM F1 0.658.
- **Results on `bottle`:** image AUROC 1.000 for STFPM, 0.994 for PaDiM.
- **GPU throughput (RTX 3070 Ti, batch 1):** PaDiM ~582 FPS, STFPM ~456 FPS.

---

## Next: Mobile Robotics

### Autonomous Mobile Robot

- **Status:** In preparation (starting January 2027)
- **V1:** ROS 2 and a 2D LiDAR in simulation, mapping and navigation with existing building blocks (slam_toolbox, Nav2).
- **V2:** camera perception written from scratch: calibration, stereo depth, point clouds, visual odometry.
- **Stack:** C++, ROS 2, 2D LiDAR, slam_toolbox, Nav2

---

## From Sept 2027: Master's-Level Degree (Apprenticeship)

- **Status:** Planned (target: from Sept 2027)
- **Focus:** robotics software, C++ and ROS 2 on real robots
