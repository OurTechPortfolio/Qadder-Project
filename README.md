# Qadder | قدّر
**AI-Powered Vehicle Damage Assessment System**

## 1. Project Title

**Qadder (قدّر)**

An AI-powered platform that automates vehicle damage assessment, estimates repair costs, and generates unified digital reports to simplify the insurance claim process in Saudi Arabia.

## 2. Project Overview

Qadder is an AI-powered web application designed to streamline vehicle damage assessment and repair cost estimation in Saudi Arabia.

The platform integrates official Najm accident reports with artificial intelligence and computer vision technologies to automatically extract accident information, analyze vehicle damage images, identify affected vehicle parts, and estimate repair costs.

By combining damage analysis, pricing calculations, and fault percentage adjustments, Qadder generates a unified digital report containing relevant accident details, damage assessments, and financial summaries.

The platform aims to improve efficiency, consistency, and transparency while reducing the time and effort required in traditional vehicle damage assessment procedures.

## 3. Problem Statement

Traditional vehicle damage assessment in Saudi Arabia relies heavily on manual inspections at Taqdeer centers, which can result in long waiting times, inconsistent evaluations, and increased operational costs.

Additionally, the process involves multiple parties and separate procedures, requiring vehicle owners to go through several stages before completing their insurance claims.

Qadder addresses these challenges by introducing an AI-powered digital solution that automates damage analysis and repair cost estimation through a unified platform.

## 4. Project Objectives

- Develop a user-friendly web platform for automated vehicle damage assessment.
- Integrate Najm accident reports to extract essential accident, vehicle, and fault information.
- Apply AI and computer vision techniques to detect vehicle damage and identify affected parts.
- Automatically estimate repair costs using reference data for spare parts and labor.
- Apply fault percentage adjustments to calculate the final estimated compensation.
- Generate a unified digital report containing damage analysis and financial details.

## 5. Features

- **Najm Report Extraction:** Automatically extracts personal information, vehicle details, accident data, damaged areas, and fault percentage from uploaded PDF reports.
- **Vehicle Damage Image Upload:** Guides users to upload images of the affected vehicle areas.
- **AI Damage Detection:** Identifies damage types and affected vehicle parts using AI models.
- **Damage Classification:** Supports six damage categories: scratches, dents, cracks, broken lamps, shattered glass, and flat tires.
- **Damage Severity Assessment:** Classifies damage severity into different levels.
- **Repair Cost Estimation:** Calculates estimated repair costs based on affected parts, spare parts prices, and labor costs.
- **Fault Percentage Adjustment:** Automatically adjusts the estimated cost according to the fault percentage in the Najm report.
- **Unified Report Generation:** Generates downloadable digital reports containing accident information, damage analysis, and detailed financial summaries.

## 6. Technologies & Tools

### Development Technologies

- **Python** – Main programming language for AI models, image processing, and backend logic.
- **FastAPI** – Backend framework for API development and server-side operations.
- **Next.js** – Frontend framework for building the responsive web application.
- **PostgreSQL** – Relational database for storing structured application data.
- **SQLAlchemy** – ORM for database interactions.
- **Supabase** – Cloud database and storage services.
- **PyMuPDF** – Extracting information from Najm PDF reports.

### AI & Machine Learning

- **YOLOv8** – Vehicle damage detection and damage type classification.
- **ResNet-18** – Used in the vehicle parts segmentation model.
- **ResNet-50** – Damage severity classification.
- **TensorFlow** – Deep learning model development and processing.
- **Hugging Face** – Hosting and integrating AI models.
- **Roboflow API** – Vehicle orientation verification.

### Development & Project Management

- **GitHub** – Version control and team collaboration.
- **Google Colab** – AI model training and experimentation.
- **Kaggle** – Dataset resources.
- **ClickUp** – Project planning and task management.
- **Draw.io** – System diagrams and architecture design.
- **Canva** – Project visuals and presentation materials.

## 7. Screenshots & Demo

The following visuals showcase Qadder's development methodology, proposed solution, and application prototype.

### 7.1 Methodology

The project follows the Waterfall development methodology, progressing through structured phases from requirements gathering to testing and deployment.

![Qadder Development Methodology](images/methodology.webp)

### 7.2 Proposed Solution

The proposed workflow demonstrates how Qadder processes Najm accident reports, extracts relevant information, analyzes vehicle damage using AI, calculates repair costs, and generates a unified report.

![Qadder Proposed Solution](images/proposed-solution.webp)

### 7.3 Application Prototype

A preview of Qadder's responsive web application, showcasing the main interface, report submission process, vehicle damage analysis, cost estimation, and final report generation.

![Qadder Application Prototype](images/prototype.webp)

**Demo:** Not publicly available.

## 8. Research Papers & References

The development of Qadder was supported by several scientific research papers and previous studies covering its three main technical components: PDF data extraction, vehicle damage analysis, and repair cost estimation.

The following papers were reviewed and used as a scientific foundation to guide the project's research, technical decisions, and implementation approach.

### 8.1 PDF Data Extraction

**A Comparative Study of PDF Parsing Tools Across Diverse Document Categories**

A comparative study evaluating different PDF parsing tools and their effectiveness in extracting text and tables from various document types.

- [View Research Paper (PDF)](research-papers/pdf-parsing-tools.pdf)

### 8.2 Vehicle Damage Detection

**CarDD: A New Dataset for Vision-based Car Damage Detection**

This research introduces a dataset for vehicle damage detection and provides benchmark experiments supporting computer vision-based damage identification and classification.

- [View Research Paper (PDF)](research-papers/car-dd-damage-detection.pdf)

### 8.3 Damage Detection & Severity Classification

**Automatic Damaged Vehicle Estimator Using Enhanced Deep Learning Algorithm**

This study explores deep learning techniques for detecting vehicle damage, identifying damage locations, and classifying damage severity.

- [View Research Paper (PDF)](research-papers/automatic-damaged-vehicle-estimator.pdf)

### 8.4 Repair Cost Estimation

**Enhancing Car Damage Repair Cost Prediction: Integrating Ontology Reasoning with Regression Models**

This research explores combining ontology reasoning with regression models to improve vehicle damage repair cost prediction.

- [View Research Paper (PDF)](research-papers/car-damage-repair-cost-prediction.pdf)

### 8.5 Automated Repair Price Prediction

**CarDRP – An Advanced Tool for Price Prediction from Unstructured Damage Reports**

This study presents an approach for extracting structured information from unstructured vehicle damage reports and using machine learning to predict repair costs.

- [View Research Paper (PDF)](research-papers/car-drp-price-prediction.pdf)

## 9. Team Members & Contributions

### Team Members

- Hadeel Alweldi
- Raghad Alotaibi
- Lames Bahbaish
- Shroug Alharbi

### Team Collaboration Approach

As a graduation project, we believe that every team member should have a comprehensive understanding of the entire system, including its research, design, development, and implementation processes.

Therefore, we adopted a collaborative approach throughout the project rather than limiting each member to a specific task. We held regular team meetings to discuss progress, review completed work, address technical challenges, share knowledge, and agree on upcoming tasks and development steps.

This approach ensured that all team members remained actively involved and maintained a shared understanding of the project's overall workflow and technical decisions.

## 10. Project Details

| Detail | Information |
|---|---|
| Project Type | AI-Powered Web Platform |
| Course | Graduation Project |
| Project Number | 499 |
| Team Size | 4 Members |
| Development Status | Completed |
| Methodology | Waterfall Model |

---

## Additional Information

Qadder was developed as a graduation project. The current implementation focuses on a selected range of common vehicle models in Saudi Arabia and supports visible external vehicle damage.

This repository provides an overview of the project, selected visual materials, and references to the research papers and scientific studies that supported our work. The project source code and detailed technical documentation are not publicly available in this repository.

However, we welcome discussions and inquiries from researchers, developers, and anyone interested in learning more about Qadder. We would be happy to connect, exchange knowledge, and discuss our work with anyone interested.

For access requests or further project inquiries, please contact us via email:

**Email:** [qadder.ksa@gmail.com](mailto:qadder.ksa@gmail.com)

