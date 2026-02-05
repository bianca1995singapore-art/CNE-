# CNE

# Engineering Quantity Review Tool

An AI-powered system for intelligent review and compliance checking of engineering Bills of Quantities (BoQ).


## Overview

Engineering Quantity Review Tool is a vertical AI platform designed to assist construction cost engineers and consulting teams in reviewing, validating, and upgrading engineering quantity documents.

The system focuses on automating complex manual processes such as document parsing, regulation comparison, and audit reporting, significantly improving efficiency and accuracy in professional workflows.

This project is currently in active development and early-stage deployment.


## Problem Statement

In construction cost management, engineers often need to:

* Review large volumes of BoQ documents
* Compare historical data with updated industry standards
* Identify rule changes and calculation differences
* Manually verify compliance across multiple document versions

These processes are time-consuming, error-prone, and difficult to scale.

Frequent updates to technical and pricing standards further increase the workload, especially when migrating legacy projects to new regulations.


## Solution

This platform provides an intelligent, AI-assisted review system that simulates the workflow of experienced cost engineers.

It automates document understanding, rule validation, and difference analysis while keeping humans in control of final decisions.

Key objectives:

* Reduce manual review workload
* Improve compliance accuracy
* Provide transparent audit evidence
* Support professional decision-making


## Key Features

### Intelligent Document Processing

* Supports PDF, Excel, and scanned images
* Integrated OCR and table recognition
* Structured extraction of BoQ items

### Regulation Comparison Engine

* Automated comparison between different standard versions
* Rule change detection
* Difference classification and highlighting

### Evidence-Based Review (RAG)

* Integrated industry standards knowledge base
* Retrieval-augmented generation (RAG)
* Clause-level citation for every conclusion

### Interactive Review Reports

* Dynamic calculation walkthroughs
* Visual comparison views
* AI-assisted explanation panel

### Multi-Agent Architecture

* Document Parsing Agents
* Regulation Review Agents
* Reporting and Visualization Agents
* Coordinated task orchestration


## System Architecture

The platform adopts a modular and scalable architecture:

* Frontend: Modern web UI (Next.js, shadcn/ui)
* Backend: Python-based service layer
* AI Framework: Multi-agent orchestration
* Vector Database: Qdrant
* Embeddings: Voyage AI
* Cloud Infrastructure: Containerized deployment

The system is designed to be cloud-native and horizontally scalable.


## Technology Stack

**Languages**
Python, TypeScript

**Frontend**
Next.js, Tailwind CSS, shadcn/ui

**Backend**
Django / FastAPI, PostgreSQL

**AI & Data**
Multi-Agent Frameworks, LLM APIs, RAG Pipelines, Vector Databases

**Infrastructure**
Docker, CI/CD, Cloud Platforms


## Responsible AI Policy

This project follows responsible AI principles:

* AI outputs are used as decision support only
* All results require human review
* No autonomous approvals
* No legal, medical, or financial advice
* Usage monitoring and access controls in place

The system is designed to enhance professional judgment, not replace it.


## Development Status

Current stage: Research, prototyping, and pilot deployment

Focus areas:

* Core workflow optimization
* Regulation knowledge base expansion
* Performance tuning
* Enterprise security features


## Roadmap

* Advanced compliance automation
* Multi-region deployment
* Enterprise authentication
* Custom rule configuration
* Large-scale batch processing


## Use Cases

* Construction cost consulting firms
* Engineering audit teams
* Project management offices
* Internal compliance departments


## Contact

Maintainer: bianca
Email: bianca1995Singapore@gmail.com


## License

This project is under private development.

License terms will be published in future releases.

## Disclaimer

This software is provided as an assistive tool. Final professional decisions remain the responsibility of certified engineers and consultants.
