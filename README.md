# AI CV Matcher 🤖📄

An AI-powered **Resume Matching and Career Recommendation System** that evaluates how well a candidate's CV aligns with specific job opportunities using **Natural Language Processing (NLP)** and **Sentence Transformers**.

Instead of relying on simple keyword matching, the system uses **semantic similarity** to understand the contextual relationship between a candidate's experience and job requirements. It calculates a match score, identifies missing skills, and provides personalized learning recommendations to help candidates improve their qualifications.

---

## 📌 Project Overview

**AI CV Matcher** helps job seekers understand how well their background matches their target roles.

The system analyzes an uploaded CV, extracts relevant information, and compares it against job descriptions using **text embeddings** and **Cosine Similarity**.

The application can:

- 📄 Extract text from PDF resumes
- 🧠 Generate semantic embeddings for CVs and job descriptions
- 🎯 Calculate contextual CV-to-job match scores
- 📊 Rank job opportunities based on relevance
- 🔍 Identify missing or underrepresented skills
- 📚 Recommend learning resources for skill gaps

---

## ✨ Key Features

### 📄 Resume Analysis

Automatically extracts and preprocesses text from uploaded PDF resumes using **PyPDF2**.

### 🧠 Semantic Job Matching

Uses **Sentence Transformers** to understand the semantic meaning of CV content and job descriptions rather than depending only on exact keyword matches.

### 📊 CV Match Score

Generates a similarity-based percentage score indicating how closely a candidate's profile matches a selected job opportunity.

### 🔎 Semantic Search & Job Ranking

Compares the candidate's CV against multiple job postings and ranks them according to their semantic relevance.

### 🛠️ Skill Gap Analysis

Identifies important skills mentioned in job requirements that are missing from the candidate's profile.

### 📚 Personalized Learning Recommendations

Maps detected skill gaps to relevant learning resources, helping candidates build the skills required for their target roles.

---

## 🛠️ Technologies & Tools

### Programming & Data Processing

- Python
- Pandas
- NumPy

### NLP & Machine Learning

- Sentence Transformers
- Hugging Face
- Cosine Similarity

### PDF Processing & Application

- PyPDF2
- Streamlit

### Development Environment

- Google Colab
- Jupyter Notebook

---

## 📊 Dataset & Inputs

### Job Postings Dataset

A structured dataset containing job titles, descriptions, and required skills:

`all_job_post.csv`

### Resume Input

A sample candidate CV provided as a PDF:

`sample_cv.pdf`

### Skills Taxonomy

A collection of skills extracted from job categories and requirements, used for skill-gap analysis and recommendation generation.

---

## 🔄 System Workflow

```text
                 ┌─────────────────┐
                 │   Upload CV     │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Text Extraction │
                 │    (PyPDF2)     │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Text Processing │
                 └────────┬────────┘
                          │
                          ▼
                 ┌────────────────────────┐
                 │ Sentence Transformer  │
                 │   Text Embeddings      │
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │  Cosine Similarity      │
                 │ CV ↔ Job Description    │
                 └───────────┬────────────┘
                             │
                ┌────────────┴────────────┐
                ▼                         ▼
        ┌───────────────┐        ┌────────────────┐
        │ Job Ranking   │        │ Skill Gap      │
        │ & Match Score │        │ Identification │
        └───────────────┘        └───────┬────────┘
                                        │
                                        ▼
                              ┌────────────────────┐
                              │ Learning Resources │
                              │  & Recommendations │
                              └────────────────────┘
