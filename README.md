# Jobsinbox AI 📬

**An AI-powered assistant that transforms job-related emails into organized career opportunities.**

## About the project

Jobsinbox AI is an AI-powered application designed to help job seekers manage and understand employment opportunities received through email.

The application aims to analyze job-related emails, extract relevant information, compare job requirements with the user's resume, and provide a conversational assistant to explore opportunities.

## Program context

This project is developed as a practical final project within the **AWS re/Start program by Morris & Opazo**, an intensive nine-week training program focused on cloud computing and AWS technologies.

It provides an opportunity to apply Python programming, AI Engineering, Agentic Engineering, containerization, database management, and cloud computing concepts.

## Planned features

- 📄 Resume upload and analysis.
- 📧 Email reading and classification.
- 🔎 Job opportunity extraction.
- 🧠 Resume-to-job matching.
- 💬 Conversational AI assistant.
- 🤖 Agentic tools for searching and analyzing saved opportunities.

## Architecture

The application follows **Hexagonal Architecture (Ports and Adapters)** to separate business logic from external technologies and integrations.

The goal is to keep application use cases independent of infrastructure details, making the system easier to test, maintain, and extend.

## Technology stack

**Backend and AI**
- Python
- Google Gemini API
- Gmail API

**Database and containers**
- PostgreSQL
- Docker
- Docker Compose

**Frontend**
- Streamlit

**Cloud infrastructure (planned)**
- AWS ECS / Fargate
- Amazon RDS for PostgreSQL
- Amazon ECR
- AWS IAM
- Amazon CloudWatch

## Cloud deployment

The project is intended to be containerized with Docker and progressively deployed to AWS as part of the practical cloud learning experience.

The local development environment will use PostgreSQL through Docker Compose, with a planned migration to Amazon RDS for the cloud environment.

## Project status

Currently in the initial development stage.

Features and infrastructure components will be implemented progressively throughout the program.

## Security

Sensitive information, API keys, OAuth credentials, and personal data must not be committed to the repository.

## Author

Developed as a personal educational project within the AWS re/Start program by Morris & Opazo.