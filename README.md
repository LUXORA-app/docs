# LUXORA Project Documentation

Welcome to the official documentation repository for the **LUXORA** cross-platform application. This repository contains the comprehensive system analysis, architectural blueprints, technical implementation workflows, and empirical benchmarking completed across both academic semesters.

---

## 📂 Repository Structure

The project documentation is split across two master volumes representing each semester's milestones:

### 📄 1nd_Semester Doc .pdf
This foundational document establishes the system specifications, baseline domain analysis, and overarching project blueprints.
* **Chapter 1: System Overview** – Outlines the core motivation, problem statement, target audience, and expected cultural/economic impact.
* **Chapter 2: Related Work** – Comprehensive evaluation of existing systems and contemporary applications (e.g., Google Arts & Culture, Smartify, Scriba, Mannetho).
* **Chapter 3: Domain Analysis and Technique** – Detailed glossary, risk management plans, operational procedures, and core system requirements (Functional and Non-Functional).
* **Chapter 4: Proposed System and Methodology** – Interactive blueprints, including Client/Admin Use-Case Scenarios, High-Level System Architecture, Behavioral Modeling (DFDs, Context Diagrams), and Database Entity-Relationship (ER) layouts.

### 📄 2nd_Semester Doc.pdf
This volume details the live execution, server-side code integration, algorithmic workflows, and formal quality assurance testing metrics.
* **Chapter 5: Implementation & Testing** – Deep-dive into front-end configurations (Flutter/Dart), back-end services (Laravel/PHP deployed on Contabo VPS at `164.68.125.87`), relational database routing (MySQL), and custom machine learning pipelines (YOLOv26s and ConvNeXt). It contains step-by-step algorithmic workflows for Mural Translation and Landmark Recognition alongside a Swagger-documented API overview.
* **Chapter 6: Evaluation Techniques & Results** – Quantitative empirical results detailing front-end engine diagnostics (Impeller UI vs. Raster threads inside Flutter DevTools profiling stable 58–60 FPS) and rigorous back-end load testing (Apache JMeter stress-testing 100 parallel virtual users maintaining a 0.00% request error rate).
* **Chapter 7: Conclusions & Future Work** – Final synthesis of technology-driven heritage preservation and structural roadmaps for future upgrades (e.g., IoT smart wear tracking and Voice-Activated Assistant modules).

---

## 🚀 Technical Architecture Summary

* **Front-End Mobile Canvas:** Flutter Framework & Impeller Graphics Engine
* **Back-End API Services:** Laravel Framework & Custom FastAPI/Python Model Endpoints
* **Production Deployment:** Dedicated Contabo Cloud VPS Instance 
* **Relational Storage Engine:** MySQL Relational Database
* **Computer Vision Core:** YOLOv26s Object Detection (Luxor Motif Recognition) & ConvNeXt (Landmark Classifier Architecture)
* **Benchmarking Suites:** Apache JMeter Suite & Flutter DevTools Performance Suite