# Lisan Organization – Lisan Learning Platform

## Customer Handover and Installation Guide

This document provides the Lisan organization with the information required to access, operate, maintain, and troubleshoot the Lisan Learning Platform after the final project handover.

---

# 1. Introduction

## Purpose

The Lisan Learning Platform is a web-based educational system designed to help Arabic-speaking women learn and practice Hebrew in an interactive, accessible, and personalized environment.

The platform combines artificial intelligence, speech technologies, educational activities, communication tools, and learning progress tracking.

## Target Audience

The platform supports three main user roles:

- **Students** – practice Hebrew, use the AI assistant, participate in vocabulary activities, communicate with teachers, and monitor their learning progress.
- **Teachers** – view assigned students, monitor learning activity, review progress, and communicate with students.
- **Administrators** – manage users, permissions, teacher assignments, educational content, vocabulary, audio recordings, and system activity.

## Main Capabilities

- Secure authentication and role-based access
- AI-powered Hebrew conversation practice
- Speech-to-Text and Text-to-Speech functionality
- Pronunciation and speaking practice
- Vocabulary games and exercises
- Personal learning progress tracking
- Shared chats between authorized users
- Teacher monitoring tools
- Administrative user and content management

## Project Team

The project was developed by a team of five students:

- **Mohammad Salameh** – Backend development, REST APIs, authentication, Firebase integration, and server-side logic.
- **Anas** – Artificial intelligence integration and AI-based learning functionality.
- **Abdullah** – Speech-to-Text and Text-to-Speech functionality.
- **Layan** – Frontend development and user interface implementation.
- **Tala** – Frontend development and user interface implementation.

---

# 2. System Requirements

## Hardware Requirements

No special hardware is required to use the platform.

For speech and pronunciation features, users need:

- A microphone
- Speakers or headphones
- A computer, tablet, or smartphone
- A stable internet connection

## Software Requirements

The platform requires:

- A modern web browser
- JavaScript enabled
- Internet access
- Permission to use the device microphone

Recommended browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

Google Chrome is recommended for the best microphone and speech compatibility.

## Supported Languages

The platform supports:

- Hebrew
- Arabic

Some technical or administrative information may appear in English.

## External Services

The system uses external cloud services, including:

- Firebase and Firestore for data storage
- Firebase Admin SDK for secure backend access
- Gemini API for artificial intelligence features
- Azure Speech Services for speech functionality
- Firebase Hosting for the deployed frontend

The availability of AI and speech functionality may depend on:

- Internet connectivity
- External service availability
- API usage limits
- Valid service credentials

---

# 3. Access and Installation

## 3.1 Live Website

The deployed Lisan Learning Platform is available at:

**https://lisan-238bb.web.app/**

Regular users do not need to install the system locally.

The platform can be accessed through a modern browser on a computer, tablet, or smartphone.

## Login Information

User accounts are created and managed by an authorized administrator.

For security reasons:

- Passwords must not be published in this Wiki.
- Administrator credentials must be transferred privately.
- Firebase credentials and API keys must not be stored in GitHub.
- Temporary passwords should be changed after the first login.
- Users must not share their accounts with other people.

---

## 3.2 Local Installation for Technical Maintenance

Local installation is required only for developers or technical maintenance personnel.

### Required Software

Install:

- Git
- Node.js and npm
- Python 3
- Visual Studio Code or another code editor

### Clone the Repository

```bash
git clone https://github.com/jce-kehila-2026/kehila2026-lisan.git
cd kehila2026-lisan