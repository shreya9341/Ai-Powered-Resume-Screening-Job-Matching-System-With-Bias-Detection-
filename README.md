AI-POWERED RESUME SCREENING JOB MATCHING SYSTEM WITH BIS DETECTION 

Overview:

It is an AI-powered recruitment automation platform designed to simplify and optimise candidate screening. It analyses resumes, extracts technical skills, evaluates job compatibility, analyses GitHub profiles and ranks candidates based on their suitability for a particular role.

The platform helps recruiters reduce manual screening efforts and make data-driven hiring decisions.

Key Features:

Automated Resume Parsing: Extracts relevant information from PDF resumes.

Skill Extraction: Identifies candidates' technical skills and qualifications.

Job Description Matching: Evaluates candidate suitability against job requirements.

GitHub Profile Analysis: Analyses repositories, programming languages and technical activity.

Intelligent Candidate Ranking: Ranks candidates based on resume and GitHub evaluation scores.

Automated Shortlisting: Identifies suitable candidates for further recruitment rounds.

CSV Upload: Supports bulk candidate data processing.

Test Result Management: Manages candidate assessment results.

Email Integration: Supports interview communication with shortlisted candidates.

Technology Stack:

Component

Technology

Frontend

React

Backend

Python, FastAPI

Database

SQLite

ORM

SQLAlchemy

Resume Processing

PyMuPDF

API Integration

GitHub REST API

Server

Uvicorn

Version Control

Git and GitHub

System Architecture:

Candidate Resume / CSV Upload
              |
              v
      Resume Parsing
              |
              v
      Skill Extraction
              |
              v
   Job Description Matching
              |
              v
    GitHub Profile Analysis
              |
              v
   Candidate Scoring & Ranking
              |
              v
    Automated Shortlisting
              |
              v
       Interview Process

Installation and Setup

Prerequisites:

Python 3.10 or above

Node.js and npm

Git:

1. Clone the repository

git clone https://github.com/shreya9341// AI-powered-resume-screening-job-matching-System-With-Bias-Detection.git cd  AI-powered-resume-screening-job-matching-System-With-Bias-Detection

2. Create a virtual environment

python -m venv venv

Activate the virtual environment on Windows:

venv\Scripts\activate

3. Install dependencies

pip install -r requirements.txt

4. Start the backend server

From the backend directory containing the application entry point:

uvicorn main:app --reload

5. Access the API

Backend: http://127.0.0.1:8000

Swagger API Documentation: http://127.0.0.1:8000/docs

Use Cases:

Corporate recruitment automation

Campus placement screening

Technical candidate evaluation

Resume analysis and job matching

Bulk candidate shortlisting

Recruitment workflow management

Future Enhancements

LLM-based semantic resume matching

Advanced candidate analytics dashboard

Automated interview question generation

Explainable AI-based candidate scoring

Cloud deployment and scalability

Role-based authentication

Integration with Applicant Tracking Systems

Project Objective:

The primary objective of  AI-powered-resume-screening-job-matching-System-With-Bias-Detection is to build a scalable, intelligent and efficient recruitment solution that reduces repetitive screening tasks while improving candidate evaluation and supporting human hiring decisions.
