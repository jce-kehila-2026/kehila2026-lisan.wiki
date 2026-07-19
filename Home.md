# Lisan Project – Wiki Home

Welcome to the official Wiki of the **Lisan Project**, developed in collaboration with the **Lisan organization**.

This Wiki contains the technical documentation, installation instructions, user guides, system maintenance information, and final project handover materials.

---

## About Lisan

Lisan is a non-profit organization based in Jerusalem that supports Arabic-speaking women in learning and practicing Hebrew.

The organization aims to improve access to education, employment opportunities, public services, and social participation through language learning.

---

## Product Overview

The Lisan platform is a web-based Hebrew learning system designed for Arabic-speaking learners.

The system combines artificial intelligence, language practice, educational content, communication tools, and progress tracking in one platform.

---

## Target Users

The system supports three main user roles:

* **Students** – practice Hebrew, use the AI assistant, play vocabulary games, communicate with teachers, and follow their learning progress.
* **Teachers** – monitor assigned students, review activity and progress, and communicate with students.
* **Administrators** – manage users, roles, educational content, vocabulary, audio recordings, analytics, and system activity.

---

## Main Features

### AI Hebrew Learning Assistant

* Interactive Hebrew conversations
* Responses adapted to the learner’s level
* Language practice in a safe and accessible environment
* Support for vocabulary and conversation development

### Student Learning Tools

* Vocabulary games and exercises
* Learning progress tracking
* Pronunciation and speaking practice
* Personal profile and learning activity

### Communication

* Shared chats between students and teachers
* Student-to-student communication according to system permissions
* Notifications for new messages and relevant activity

### Teacher Tools

* View assigned students
* Monitor student progress and activity
* Review learning results
* Communicate directly with students

### Administration

* Manage students, teachers, and administrators
* Assign students to teachers
* Manage roles and permissions
* Review and approve vocabulary
* Manage educational and audio content
* View system statistics and analytics

---

## Technologies

### Frontend

* React
* Vite
* JavaScript
* Responsive RTL interface
* Lucide React

### Backend

* Node.js
* Express
* Firebase Admin SDK
* Firestore
* JSON Web Tokens
* bcrypt
* REST APIs

### Artificial Intelligence and Speech

* Gemini API
* Azure Speech Services
* FastAPI AI service

### Development and Deployment

* Git and GitHub
* Firebase
* Render
* Environment-based configuration

---

## System Architecture

The project is divided into three main services:

1. **Frontend** – the user interface for students, teachers, and administrators.
2. **Backend** – authentication, authorization, business logic, and Firestore access.
3. **AI Service** – AI conversation and language-processing functionality.

Sensitive credentials and environment variables are not stored in the Wiki or exposed in the frontend.

---

## Project Team

The project was developed by a team of five students:

* **Mohammad Salameh** – Backend development, REST APIs, authentication, Firebase integration, and server-side logic.
* **Anas** – Artificial intelligence integration and AI-based learning functionality.
* **Abdullah** – Speech-to-Text and Text-to-Speech functionality.
* **Layan** – Frontend development and user interface implementation.
* **Tala** – Frontend development and user interface implementation.

---

## Documentation Pages

The Wiki includes the following main documentation pages:

* Customer Handover and Installation
* Administrator User Guide
* Roles and Permissions
* Student and Teacher Guide
* Frequently Asked Questions and Troubleshooting

These pages explain how to install, operate, maintain, and troubleshoot the platform after delivery.

---

## Project Links

* **Live Website:**
  https://lisan-238bb.web.app/

* **Source Code:**
  https://github.com/jce-kehila-2026/kehila2026-lisan

* **GitHub Wiki:**
  https://github.com/jce-kehila-2026/kehila2026-lisan/wiki

---

## Team Workflow

The team used GitHub throughout the development process:

* Issues for task planning
* Separate branches for feature development
* Pull Requests for integration
* Code reviews for quality control
* GitHub Wiki for project documentation
* GitHub Project Board for task tracking

---

## Final Handover

The project documentation is intended to help the Lisan organization:

* Understand the purpose and capabilities of the system
* Operate the platform after project delivery
* Manage users, roles, and educational content
* Install or deploy the system when necessary
* Identify and resolve common problems

No passwords, private keys, API keys, or other sensitive credentials are included in this Wiki.