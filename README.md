# AI Portfolio Showcase

Trained as an Automation Technician (BTS in Electrical Engineering, 2020), with 7 years in industry, 5 as an automation technician, especially in robotics and supervision. I worked on projects with international teams, and I now build on that field experience, with the **following goal:** become a Robotics Software Engineer (C++, ROS 2) who develops, integrates and validates AI on real robots.
A structured portfolio of projects in machine learning, deep learning, computer vision, MLOps, industrial vision, and mobile robotics.

## Purpose

This portfolio documents a structured progression from ML foundations to robotics software, with computer vision as a supporting skill applied to industrial inspection and mobile robotics.

## Roadmap Overview

- **2025: ML Foundations**
- **2026: Deep Learning & Computer Vision**
- **2026: Industrial Vision** (Smart Inspection, completed December 2026)
- **Next: Autonomous Mobile Robot** (in preparation, starting January 2027)
- **From Sept 2027:** Master's-level degree through an apprenticeship (planned): robotics software, C++ and ROS 2 on real robots

## Projects

| Year      | Project                                                      | Status    | Stack                                                                       | Main Goal                                                                                                                | Repository                                                           |
| --------- | ------------------------------------------------------------ | --------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| 2025      | Titanic: Classification                                      | Completed | Pandas, Scikit-Learn                                                        | Build a reproducible classification pipeline from baseline to improved model                                             | [Repository](https://github.com/dhesdin/titanic-ml-foundations)      |
| 2025      | House Prices: Regression                                     | Completed | Pandas, Scikit-Learn, MLflow, GitHub Actions, Docker, FastAPI               | Build a regression pipeline with error analysis, MLOps tracking (MLflow), CI/CD, and API deployment (FastAPI, Docker)    | [Repository](https://github.com/dhesdin/house-prices-ml-foundations) |
| 2026      | CNN MNIST: Deep Learning Vision                              | Completed | PyTorch, Computer Vision                                                    | Learn CNN fundamentals and stable training practices                                                                     | [Repository](https://github.com/dhesdin/cnn_mnist)                   |
| 2026      | CNN CIFAR-10: Advanced Vision                                | Completed | PyTorch, Transfer Learning, ResNet18                                        | Work on real-image classification, transfer learning, and performance improvement                                        | [Repository](https://github.com/dhesdin/cnn-cifar-10)                |
| 2026      | Smart Inspection Edge Platform: Industrial Vision            | Completed (December 2026) | PyTorch, FastAPI, Streamlit, Docker Compose, GitHub Actions                 | Re-implement PaDiM and STFPM from scratch on MVTec AD and serve them through an API and a dashboard                      | [Repository](https://github.com/dhesdin/smart-inspection-edge-platform) |
| Next      | Autonomous Mobile Robot                                      | In preparation (starting January 2027) | C++, ROS 2, 2D LiDAR, slam_toolbox, Nav2                                    | V1: ROS 2 and a 2D LiDAR in simulation, mapping and navigation with existing building blocks (slam_toolbox, Nav2). V2: camera perception written from scratch: calibration, stereo depth, point clouds, visual odometry. | Coming soon                                                          |
| From Sept 2027 | Master's-level degree through an apprenticeship              | Planned   | C++, ROS 2                                                                  | Robotics software, C++ and ROS 2 on real robots                                                                          | To be defined                                                        |

## Current Focus

[Smart Inspection Edge Platform](https://github.com/dhesdin/smart-inspection-edge-platform) was completed in December 2026. The next project, an autonomous mobile robot, is in preparation.

### Smart Inspection Edge Platform

Status: Completed (December 2026)

Industrial anomaly detection on MVTec AD, from model implementation to a containerized application:

- PaDiM and STFPM re-implemented from scratch in PyTorch
- pre-registered P95 decision threshold
- FastAPI service: `/health`, `/models`, `/predict`, `/metrics`
- Streamlit dashboard with a PDF session report
- Docker Compose (2 services)
- GitHub Actions CI (ruff + pytest, 229 tests)

Results:

- `cable`: STFPM F1 0.795 (Precision 0.969, Recall 0.674), image AUROC 0.936; PaDiM F1 0.658
- `bottle`: image AUROC 1.000 for STFPM, 0.994 for PaDiM
- GPU throughput (RTX 3070 Ti, batch 1): PaDiM ~582 FPS, STFPM ~456 FPS

### Next Project: Autonomous Mobile Robot

Status: In preparation (starting January 2027)

Stack: C++, ROS 2, 2D LiDAR, slam_toolbox, Nav2

- V1: ROS 2 and a 2D LiDAR in simulation, mapping and navigation with existing building blocks (slam_toolbox, Nav2).
- V2: camera perception written from scratch: calibration, stereo depth, point clouds, visual odometry.

## Repository Strategy

This repository is a showcase repository.

Its role is to centralize:

- the roadmap
- the list of projects
- links to dedicated repositories
- the overall technical direction of the portfolio

Each major project is maintained in its own dedicated GitHub repository.

## Long-Term Direction

This portfolio is built around a concrete technical and career target:

- **2026**: Industrial computer vision (Smart Inspection, completed December 2026)
- **Next**: Autonomous mobile robot (C++, ROS 2, simulation first), in preparation (starting January 2027)
- **From Sept 2027**: Master's-level degree through an apprenticeship (planned): robotics software, C++ and ROS 2 on real robots
- **2030+**: Robotics Software Engineer (C++, ROS 2)

## Status

This portfolio is under active development.
