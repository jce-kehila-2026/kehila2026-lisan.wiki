<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lisan Organization – Lisan Learning Platform</h1><h2>Customer Handover and Installation Guide</h2><p>This document provides the Lisan organization with the information required to access, operate, maintain, and troubleshoot the Lisan Learning Platform after the final project handover.</p><hr><h1>1. Introduction</h1><h2>Purpose</h2><p>The Lisan Learning Platform is a web-based educational system designed to help Arabic-speaking women learn and practice Hebrew in an interactive, accessible, and personalized environment.</p><p>The platform combines artificial intelligence, speech technologies, educational activities, communication tools, and learning progress tracking.</p><h2>Target Audience</h2><p>The platform supports three main user roles:</p><ul><li><p><strong>Students</strong> – practice Hebrew, use the AI assistant, participate in vocabulary activities, communicate with teachers, and monitor their learning progress.</p></li><li><p><strong>Teachers</strong> – view assigned students, monitor learning activity, review progress, and communicate with students.</p></li><li><p><strong>Administrators</strong> – manage users, permissions, teacher assignments, educational content, vocabulary, audio recordings, and system activity.</p></li></ul><h2>Main Capabilities</h2><ul><li><p>Secure authentication and role-based access</p></li><li><p>AI-powered Hebrew conversation practice</p></li><li><p>Speech-to-Text and Text-to-Speech functionality</p></li><li><p>Pronunciation and speaking practice</p></li><li><p>Vocabulary games and exercises</p></li><li><p>Personal learning progress tracking</p></li><li><p>Shared chats between authorized users</p></li><li><p>Teacher monitoring tools</p></li><li><p>Administrative user and content management</p></li></ul><h2>Project Team</h2><p>The project was developed by a team of five students:</p><ul><li><p><strong>Mohammad Salameh</strong> – Backend development, REST APIs, authentication, Firebase integration, and server-side logic.</p></li><li><p><strong>Anas</strong> – Artificial intelligence integration and AI-based learning functionality.</p></li><li><p><strong>Abdullah</strong> – Speech-to-Text and Text-to-Speech functionality.</p></li><li><p><strong>Layan</strong> – Frontend development and user interface implementation.</p></li><li><p><strong>Tala</strong> – Frontend development and user interface implementation.</p></li></ul><hr><h1>2. System Requirements</h1><h2>Hardware Requirements</h2><p>No special hardware is required to use the platform.</p><p>For speech and pronunciation features, users need:</p><ul><li><p>A microphone</p></li><li><p>Speakers or headphones</p></li><li><p>A computer, tablet, or smartphone</p></li><li><p>A stable internet connection</p></li></ul><h2>Software Requirements</h2><p>The platform requires:</p><ul><li><p>A modern web browser</p></li><li><p>JavaScript enabled</p></li><li><p>Internet access</p></li><li><p>Permission to use the device microphone</p></li></ul><p>Recommended browsers:</p><ul><li><p>Google Chrome</p></li><li><p>Microsoft Edge</p></li><li><p>Mozilla Firefox</p></li><li><p>Safari</p></li></ul><p>Google Chrome is recommended for the best microphone and speech compatibility.</p><h2>Supported Languages</h2><p>The platform supports:</p><ul><li><p>Hebrew</p></li><li><p>Arabic</p></li></ul><p>Some technical or administrative information may appear in English.</p><h2>External Services</h2><p>The system uses external cloud services, including:</p><ul><li><p>Firebase and Firestore for data storage</p></li><li><p>Firebase Admin SDK for secure backend access</p></li><li><p>Gemini API for artificial intelligence features</p></li><li><p>Azure Speech Services for speech functionality</p></li><li><p>Firebase Hosting for the deployed frontend</p></li></ul><p>The availability of AI and speech functionality may depend on:</p><ul><li><p>Internet connectivity</p></li><li><p>External service availability</p></li><li><p>API usage limits</p></li><li><p>Valid service credentials</p></li></ul><hr><h1>3. Access and Installation</h1><h2>3.1 Live Website</h2><p>The deployed Lisan Learning Platform is available at:</p><p><strong><a href="https://lisan-238bb.web.app/">https://lisan-238bb.web.app</a></strong></p><p>Regular users do not need to install the system locally.</p><p>The platform can be accessed through a modern browser on a computer, tablet, or smartphone.</p><h2>Login Information</h2><p>User accounts are created and managed by an authorized administrator.</p><p>For security reasons:</p><ul><li><p>Passwords must not be published in this Wiki.</p></li><li><p>Administrator credentials must be transferred privately.</p></li><li><p>Firebase credentials and API keys must not be stored in GitHub.</p></li><li><p>Temporary passwords should be changed after the first login.</p></li><li><p>Users must not share their accounts with other people.</p></li></ul><hr><h2>3.2 Local Installation for Technical Maintenance</h2><p>Local installation is required only for developers or technical maintenance personnel.</p><h3>Required Software</h3><p>Install:</p><ul><li><p>Git</p></li><li><p>Node.js and npm</p></li><li><p>Python 3</p></li><li><p>Visual Studio Code or another code editor</p></li></ul><h3>Clone the Repository</h3><pre><code class="language-bash">git clone https://github.com/jce-kehila-2026/kehila2026-lisan.git
cd kehila2026-lisan
</code></pre><h3>Install Root Dependencies</h3><pre><code class="language-bash">npm install
</code></pre><h3>Install Backend Dependencies</h3><pre><code class="language-bash">npm install --prefix backend
</code></pre><h3>Install Frontend Dependencies</h3><pre><code class="language-bash">npm install --prefix frontend
</code></pre><h3>Install AI Service Dependencies</h3><pre><code class="language-bash">cd ai-service
python -m venv .venv
</code></pre><p>On Windows:</p><pre><code class="language-bash">.venv\Scripts\activate
</code></pre><p>On macOS or Linux:</p><pre><code class="language-bash">source .venv/bin/activate
</code></pre><p>Install the required Python packages:</p><pre><code class="language-bash">pip install -r requirements.txt
cd ..
</code></pre><hr><h2>Environment Configuration</h2><p>The project requires private environment files and service credentials.</p><p>Typical required files include:</p><pre><code class="language-text">backend/.env
backend/privateKey.json
ai-service/.env
</code></pre><p>These files may contain:</p><ul><li><p>JWT configuration</p></li><li><p>Firebase credentials</p></li><li><p>Gemini API credentials</p></li><li><p>Azure Speech credentials</p></li><li><p>AI service configuration</p></li><li><p>Internal service secrets</p></li><li><p>Allowed frontend origins</p></li></ul><p>Security requirements:</p><ul><li><p>Never upload these files to GitHub.</p></li><li><p>Never include their contents in the Wiki.</p></li><li><p>Never place Firebase private credentials in the frontend.</p></li><li><p>Transfer credentials only through a secure private channel.</p></li><li><p>Replace any credential that may have been exposed.</p></li></ul><hr><h2>Starting the Backend</h2><p>Open a terminal and run:</p><pre><code class="language-bash">cd backend
npm run dev
</code></pre><p>Default local address:</p><pre><code class="language-text">http://localhost:3000
</code></pre><p>Backend health check:</p><pre><code class="language-text">http://localhost:3000/api/health
</code></pre><hr><h2>Starting the Frontend</h2><p>Open another terminal and run:</p><pre><code class="language-bash">cd frontend
npm run dev
</code></pre><p>Default local address:</p><pre><code class="language-text">http://localhost:5173
</code></pre><hr><h2>Starting the AI Service</h2><p>Open another terminal and run:</p><pre><code class="language-bash">cd ai-service
</code></pre><p>Activate the Python virtual environment, then run:</p><pre><code class="language-bash">python -m uvicorn main:app --reload --port 8000
</code></pre><p>Default local address:</p><pre><code class="language-text">http://127.0.0.1:8000
</code></pre><p>AI service documentation:</p><pre><code class="language-text">http://127.0.0.1:8000/docs
</code></pre><h2>Required Local Services</h2><p>For the complete system to work locally, all three services must be running:</p>
Service | Address
-- | --
Frontend | http://localhost:5173
Backend | http://localhost:3000
AI Service | http://127.0.0.1:8000

<hr><h1>4. User and Maintenance Instructions</h1><h1>4.1 Administrator Instructions</h1><p>The administrator is responsible for maintaining the platform after delivery.</p><h2>Administrator Login</h2><ol><li><p>Open the live website.</p></li><li><p>Enter the administrator email and password.</p></li><li><p>Select the login button.</p></li><li><p>After successful authentication, the administrator dashboard is displayed.</p></li></ol><h2>Managing Students</h2><p>Administrators can:</p><ul><li><p>View registered students</p></li><li><p>Search for a student</p></li><li><p>Create a student account</p></li><li><p>Edit student information</p></li><li><p>Change the student’s learning level</p></li><li><p>Suspend or reactivate an account</p></li><li><p>Delete an account when necessary</p></li><li><p>Assign one or more teachers to a student</p></li></ul><h3>Creating a Student</h3><ol><li><p>Open the student management section.</p></li><li><p>Select the option to add a student.</p></li><li><p>Enter the student’s name and email.</p></li><li><p>Select the appropriate learning level.</p></li><li><p>Enter a temporary password.</p></li><li><p>Assign a teacher when required.</p></li><li><p>Save the new account.</p></li><li><p>Send login details privately to the student.</p></li></ol><h2>Managing Teachers</h2><p>Administrators can:</p><ul><li><p>View registered teachers</p></li><li><p>Search for a teacher</p></li><li><p>Create a teacher account</p></li><li><p>Edit teacher information</p></li><li><p>Suspend or reactivate an account</p></li><li><p>Assign students to teachers</p></li><li><p>Remove teacher assignments</p></li></ul><h3>Creating a Teacher</h3><ol><li><p>Open the teacher management section.</p></li><li><p>Select the option to add a teacher.</p></li><li><p>Enter the teacher’s name and email.</p></li><li><p>Enter a temporary password.</p></li><li><p>Save the account.</p></li><li><p>Assign the relevant students.</p></li><li><p>Save the assignments.</p></li></ol><h2>Managing Roles and Permissions</h2><p>The system supports:</p><ul><li><p><code inline="">student</code></p></li><li><p><code inline="">teacher</code></p></li><li><p><code inline="">admin</code></p></li></ul><p>Only authorized administrators should change user roles.</p><p>Before changing a role:</p><ol><li><p>Confirm the identity of the user.</p></li><li><p>Confirm that the new role is required.</p></li><li><p>Change the role through the administrator interface.</p></li><li><p>Save the change.</p></li><li><p>Ask the user to log out and log in again.</p></li><li><p>Confirm that the correct interface is displayed.</p></li></ol><p>Administrator permissions must never be given to an unverified user.</p><h2>Assigning Students to Teachers</h2><ol><li><p>Open the student or teacher management section.</p></li><li><p>Select the relevant student.</p></li><li><p>Open the teacher assignment option.</p></li><li><p>Select one or more teachers.</p></li><li><p>Save the changes.</p></li><li><p>Ask the teacher to refresh the page.</p></li></ol><h2>Managing Vocabulary</h2><p>Administrators can:</p><ul><li><p>View submitted vocabulary</p></li><li><p>Search for words</p></li><li><p>Filter words by level or status</p></li><li><p>Approve appropriate words</p></li><li><p>Reject incorrect words</p></li><li><p>Edit vocabulary information</p></li><li><p>Organize vocabulary by learning level</p></li></ul><h2>Managing Audio and Educational Content</h2><p>Administrators may manage:</p><ul><li><p>Audio recordings</p></li><li><p>Vocabulary content</p></li><li><p>Educational materials</p></li><li><p>Learning-level assignments</p></li><li><p>Active or inactive content</p></li></ul><p>Before deleting content, verify that it is not currently being used by students or teachers.</p><h2>Analytics and Reports</h2><p>Where available, the analytics section may display:</p><ul><li><p>Total students and teachers</p></li><li><p>Active users</p></li><li><p>AI conversations</p></li><li><p>Shared chats</p></li><li><p>Vocabulary activity</p></li><li><p>Audio activity</p></li><li><p>Learning progress</p></li><li><p>System errors</p></li></ul><p>Analytics must be calculated from real stored system data.</p><hr><h1>4.2 Teacher Instructions</h1><p>Teachers can:</p><ul><li><p>Log in to the platform</p></li><li><p>View assigned students</p></li><li><p>Search for students</p></li><li><p>Review student activity</p></li><li><p>Monitor learning progress</p></li><li><p>Review attempts or conversations when authorized</p></li><li><p>Communicate with students</p></li><li><p>Participate in shared chats</p></li></ul><p>Teachers should only have access to students assigned to them.</p><p>If a student does not appear, the administrator should verify the teacher assignment.</p><hr><h1>4.3 Student Instructions</h1><p>Students can:</p><ul><li><p>Log in to the platform</p></li><li><p>Access their personal home page</p></li><li><p>Start AI conversations in Hebrew</p></li><li><p>Practice according to their learning level</p></li><li><p>Play vocabulary games</p></li><li><p>View previous conversations</p></li><li><p>Communicate through shared chats</p></li><li><p>Use speech and pronunciation functionality</p></li><li><p>Monitor their learning progress</p></li><li><p>Update supported profile preferences</p></li></ul><h2>Using the AI Chat</h2><ol><li><p>Log in as a student.</p></li><li><p>Open the AI chat.</p></li><li><p>Start a new conversation.</p></li><li><p>Type or record a message.</p></li><li><p>Wait for the AI response.</p></li><li><p>Continue the conversation.</p></li><li><p>Review saved conversations later.</p></li></ol><p>AI responses may occasionally contain mistakes. The AI assistant should be used as a learning aid and not as the only source of linguistic information.</p><h2>Using Speech Features</h2><ol><li><p>Allow microphone access in the browser.</p></li><li><p>Open a supported learning activity or conversation.</p></li><li><p>Select the microphone button.</p></li><li><p>Speak clearly.</p></li><li><p>Stop the recording.</p></li><li><p>Wait for transcription and feedback.</p></li><li><p>Review the returned text or pronunciation result.</p></li></ol><p>Headphones are recommended when using speech functionality in a shared environment.</p><hr><h2>Account Security</h2><p>All users should:</p><ul><li><p>Log out when using a shared device</p></li><li><p>Keep passwords private</p></li><li><p>Avoid sharing accounts</p></li><li><p>Report suspicious activity</p></li><li><p>Change temporary passwords</p></li><li><p>Avoid saving passwords on public computers</p></li></ul><p>Administrators should suspend an account immediately if unauthorized access is suspected.</p><hr><h1>5. Frequently Asked Questions and Troubleshooting</h1><h2>Why can I not log in?</h2><p>Possible reasons:</p><ul><li><p>Incorrect email or password</p></li><li><p>The account is suspended</p></li><li><p>The account is temporarily locked</p></li><li><p>The backend service is unavailable</p></li><li><p>The internet connection is unavailable</p></li></ul><p>Solution:</p><ol><li><p>Check the email and password.</p></li><li><p>Wait if the account is temporarily locked.</p></li><li><p>Ask an administrator to confirm that the account is active.</p></li><li><p>Check that the backend service is running.</p></li><li><p>Reset the password when necessary.</p></li></ol><hr><h2>Why does the AI chat not respond?</h2><p>Possible reasons:</p><ul><li><p>The AI service is unavailable</p></li><li><p>The Gemini API usage limit was reached</p></li><li><p>API credentials are invalid</p></li><li><p>The backend cannot connect to the AI service</p></li><li><p>There is an internet connection problem</p></li></ul><p>Solution:</p><ol><li><p>Check the internet connection.</p></li><li><p>Verify that the backend and AI service are running.</p></li><li><p>Review the AI service logs.</p></li><li><p>Verify the environment configuration.</p></li><li><p>Check the Gemini API usage limits.</p></li><li><p>Try again later.</p></li></ol><hr><h2>Why does the microphone not work?</h2><p>Possible reasons:</p><ul><li><p>Microphone permission was denied</p></li><li><p>No microphone is connected</p></li><li><p>Another application is using the microphone</p></li><li><p>Azure Speech configuration is unavailable</p></li><li><p>The browser does not support the feature correctly</p></li></ul><p>Solution:</p><ol><li><p>Open browser site permissions.</p></li><li><p>Allow microphone access.</p></li><li><p>Confirm that the correct microphone is selected.</p></li><li><p>Close applications that may be using the microphone.</p></li><li><p>Refresh the page.</p></li><li><p>Try Google Chrome.</p></li></ol><hr><h2>Why does a teacher not see a student?</h2><p>The student may not be assigned to the teacher.</p><p>Solution:</p><ol><li><p>Log in as an administrator.</p></li><li><p>Open student or teacher management.</p></li><li><p>Find the relevant student.</p></li><li><p>Assign the teacher.</p></li><li><p>Save the changes.</p></li><li><p>Ask the teacher to refresh or log in again.</p></li></ol><hr><h2>Why is a page empty or showing no data?</h2><p>Possible reasons:</p><ul><li><p>No data has been created yet</p></li><li><p>Active filters exclude all results</p></li><li><p>The user does not have permission</p></li><li><p>Firestore is unavailable</p></li><li><p>The backend service is unavailable</p></li></ul><p>Solution:</p><ol><li><p>Clear the active filters.</p></li><li><p>Verify the user role.</p></li><li><p>Refresh the page.</p></li><li><p>Confirm that relevant data exists.</p></li><li><p>Check the backend and Firestore connection.</p></li></ol><hr><h2>Why do shared-chat messages not appear?</h2><p>Solution:</p><ol><li><p>Confirm that the user has access to the conversation.</p></li><li><p>Refresh the page.</p></li><li><p>Verify the internet connection.</p></li><li><p>Confirm that the backend is available.</p></li><li><p>Check whether the conversation still exists.</p></li><li><p>Review backend logs for permission errors.</p></li></ol><hr><h2>Why does the website show “Connection Refused”?</h2><p>This usually means that the backend is not running or the frontend is using an incorrect backend address.</p><p>Solution:</p><ol><li><p>Start the backend.</p></li><li><p>Confirm that it is available on port <code inline="">3000</code>.</p></li><li><p>Verify the frontend API configuration.</p></li><li><p>Restart the frontend after changing environment variables.</p></li></ol><hr><h2>Why does the system display a Quota error?</h2><p>The external AI service rejected the request because its usage limit was reached.</p><p>Solution:</p><ul><li><p>Check the AI provider dashboard.</p></li><li><p>Wait for the quota to reset.</p></li><li><p>Verify the current usage plan.</p></li><li><p>Check the configured fallback mechanism.</p></li><li><p>Contact the technical administrator.</p></li></ul><hr><h1>6. Support and Project Links</h1><h2>Project Links</h2><ul><li><p><strong>Live Website:</strong><br><a href="https://lisan-238bb.web.app/">https://lisan-238bb.web.app</a></p></li><li><p><strong>GitHub Repository:</strong><br><a href="https://github.com/jce-kehila-2026/kehila2026-lisan">https://github.com/jce-kehila-2026/kehila2026-lisan</a></p></li><li><p><strong>GitHub Wiki:</strong><br><a href="https://github.com/jce-kehila-2026/kehila2026-lisan/wiki">https://github.com/jce-kehila-2026/kehila2026-lisan/wiki</a></p></li></ul><h2>Technical Support</h2><p>Support arrangements should be agreed upon with the Lisan organization.</p><p>Recommended support information includes:</p><ul><li><p>Organization contact person</p></li><li><p>Technical administrator</p></li><li><p>Contact email</p></li><li><p>Expected support period</p></li><li><p>Procedure for reporting problems</p></li></ul><p>When reporting a problem, include:</p><ul><li><p>User role</p></li><li><p>Page where the problem occurred</p></li><li><p>Approximate time of the problem</p></li><li><p>Screenshot</p></li><li><p>Error message</p></li><li><p>Steps that caused the problem</p></li><li><p>Browser and device type</p></li></ul><p>Never include:</p><ul><li><p>Passwords</p></li><li><p>API keys</p></li><li><p>Firebase private keys</p></li><li><p>JWT tokens</p></li><li><p>Private user information</p></li></ul><hr><h1>Final Handover Checklist</h1><p>Before transferring the system to the organization, confirm that:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> The live website is accessible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The backend service is deployed and working.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The AI service is deployed and working.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Firebase access was transferred securely.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Production environment variables are configured.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Administrator credentials were transferred privately.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Temporary passwords were changed.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The Wiki was updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The organization received administrator instructions.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The organization received teacher and student instructions.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Sensitive credentials are not stored in GitHub.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> A final system test was completed.</p></li></ul><hr><h1>Security Notice</h1><p>This Wiki must never contain:</p><ul><li><p>User passwords</p></li><li><p>Private API keys</p></li><li><p>Firebase service-account files</p></li><li><p>JWT secrets</p></li><li><p>Azure Speech credentials</p></li><li><p>Gemini credentials</p></li><li><p>Production environment files</p></li></ul><p>All sensitive information must be transferred separately through a secure private channel.</p></body></html><!--EndFragment-->
</body>
</html># Lisan Organization – Lisan Learning Platform

## Customer Handover and Installation Guide

This document provides the Lisan organization with the information required to access, operate, maintain, and troubleshoot the Lisan Learning Platform after the final project handover.

---

# 1. Introduction

## Purpose

The Lisan Learning Platform is a web-based educational system designed to help Arabic-speaking women learn and practice Hebrew in an interactive, accessible, and personalized environment.

The platform combines artificial intelligence, speech technologies, educational activities, communication tools, and learning progress tracking.

## Target Audience

The platform supports three main user roles:

* **Students** – practice Hebrew, use the AI assistant, participate in vocabulary activities, communicate with teachers, and monitor their learning progress.
* **Teachers** – view assigned students, monitor learning activity, review progress, and communicate with students.
* **Administrators** – manage users, permissions, teacher assignments, educational content, vocabulary, audio recordings, and system activity.

## Main Capabilities

* Secure authentication and role-based access
* AI-powered Hebrew conversation practice
* Speech-to-Text and Text-to-Speech functionality
* Pronunciation and speaking practice
* Vocabulary games and exercises
* Personal learning progress tracking
* Shared chats between authorized users
* Teacher monitoring tools
* Administrative user and content management

## Project Team

The project was developed by a team of five students:

* **Mohammad Salameh** – Backend development, REST APIs, authentication, Firebase integration, and server-side logic.
* **Anas** – Artificial intelligence integration and AI-based learning functionality.
* **Abdullah** – Speech-to-Text and Text-to-Speech functionality.
* **Layan** – Frontend development and user interface implementation.
* **Tala** – Frontend development and user interface implementation.

---

# 2. System Requirements

## Hardware Requirements

No special hardware is required to use the platform.

For speech and pronunciation features, users need:

* A microphone
* Speakers or headphones
* A computer, tablet, or smartphone
* A stable internet connection

## Software Requirements

The platform requires:

* A modern web browser
* JavaScript enabled
* Internet access
* Permission to use the device microphone

Recommended browsers:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

Google Chrome is recommended for the best microphone and speech compatibility.

## Supported Languages

The platform supports:

* Hebrew
* Arabic

Some technical or administrative information may appear in English.

## External Services

The system uses external cloud services, including:

* Firebase and Firestore for data storage
* Firebase Admin SDK for secure backend access
* Gemini API for artificial intelligence features
* Azure Speech Services for speech functionality
* Firebase Hosting for the deployed frontend

The availability of AI and speech functionality may depend on:

* Internet connectivity
* External service availability
* API usage limits
* Valid service credentials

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

* Passwords must not be published in this Wiki.
* Administrator credentials must be transferred privately.
* Firebase credentials and API keys must not be stored in GitHub.
* Temporary passwords should be changed after the first login.
* Users must not share their accounts with other people.

---

## 3.2 Local Installation for Technical Maintenance

Local installation is required only for developers or technical maintenance personnel.

### Required Software

Install:

* Git
* Node.js and npm
* Python 3
* Visual Studio Code or another code editor

### Clone the Repository

```bash
git clone https://github.com/jce-kehila-2026/kehila2026-lisan.git
cd kehila2026-lisan
```

### Install Root Dependencies

```bash
npm install
```

### Install Backend Dependencies

```bash
npm install --prefix backend
```

### Install Frontend Dependencies

```bash
npm install --prefix frontend
```

### Install AI Service Dependencies

```bash
cd ai-service
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the required Python packages:

```bash
pip install -r requirements.txt
cd ..
```

---

## Environment Configuration

The project requires private environment files and service credentials.

Typical required files include:

```text
backend/.env
backend/privateKey.json
ai-service/.env
```

These files may contain:

* JWT configuration
* Firebase credentials
* Gemini API credentials
* Azure Speech credentials
* AI service configuration
* Internal service secrets
* Allowed frontend origins

Security requirements:

* Never upload these files to GitHub.
* Never include their contents in the Wiki.
* Never place Firebase private credentials in the frontend.
* Transfer credentials only through a secure private channel.
* Replace any credential that may have been exposed.

---

## Starting the Backend

Open a terminal and run:

```bash
cd backend
npm run dev
```

Default local address:

```text
http://localhost:3000
```

Backend health check:

```text
http://localhost:3000/api/health
```

---

## Starting the Frontend

Open another terminal and run:

```bash
cd frontend
npm run dev
```

Default local address:

```text
http://localhost:5173
```

---

## Starting the AI Service

Open another terminal and run:

```bash
cd ai-service
```

Activate the Python virtual environment, then run:

```bash
python -m uvicorn main:app --reload --port 8000
```

Default local address:

```text
http://127.0.0.1:8000
```

AI service documentation:

```text
http://127.0.0.1:8000/docs
```

## Required Local Services

For the complete system to work locally, all three services must be running:

| Service    | Address                 |
| ---------- | ----------------------- |
| Frontend   | `http://localhost:5173` |
| Backend    | `http://localhost:3000` |
| AI Service | `http://127.0.0.1:8000` |

---

# 4. User and Maintenance Instructions

# 4.1 Administrator Instructions

The administrator is responsible for maintaining the platform after delivery.

## Administrator Login

1. Open the live website.
2. Enter the administrator email and password.
3. Select the login button.
4. After successful authentication, the administrator dashboard is displayed.

## Managing Students

Administrators can:

* View registered students
* Search for a student
* Create a student account
* Edit student information
* Change the student’s learning level
* Suspend or reactivate an account
* Delete an account when necessary
* Assign one or more teachers to a student

### Creating a Student

1. Open the student management section.
2. Select the option to add a student.
3. Enter the student’s name and email.
4. Select the appropriate learning level.
5. Enter a temporary password.
6. Assign a teacher when required.
7. Save the new account.
8. Send login details privately to the student.

## Managing Teachers

Administrators can:

* View registered teachers
* Search for a teacher
* Create a teacher account
* Edit teacher information
* Suspend or reactivate an account
* Assign students to teachers
* Remove teacher assignments

### Creating a Teacher

1. Open the teacher management section.
2. Select the option to add a teacher.
3. Enter the teacher’s name and email.
4. Enter a temporary password.
5. Save the account.
6. Assign the relevant students.
7. Save the assignments.

## Managing Roles and Permissions

The system supports:

* `student`
* `teacher`
* `admin`

Only authorized administrators should change user roles.

Before changing a role:

1. Confirm the identity of the user.
2. Confirm that the new role is required.
3. Change the role through the administrator interface.
4. Save the change.
5. Ask the user to log out and log in again.
6. Confirm that the correct interface is displayed.

Administrator permissions must never be given to an unverified user.

## Assigning Students to Teachers

1. Open the student or teacher management section.
2. Select the relevant student.
3. Open the teacher assignment option.
4. Select one or more teachers.
5. Save the changes.
6. Ask the teacher to refresh the page.

## Managing Vocabulary

Administrators can:

* View submitted vocabulary
* Search for words
* Filter words by level or status
* Approve appropriate words
* Reject incorrect words
* Edit vocabulary information
* Organize vocabulary by learning level

## Managing Audio and Educational Content

Administrators may manage:

* Audio recordings
* Vocabulary content
* Educational materials
* Learning-level assignments
* Active or inactive content

Before deleting content, verify that it is not currently being used by students or teachers.

## Analytics and Reports

Where available, the analytics section may display:

* Total students and teachers
* Active users
* AI conversations
* Shared chats
* Vocabulary activity
* Audio activity
* Learning progress
* System errors

Analytics must be calculated from real stored system data.

---

# 4.2 Teacher Instructions

Teachers can:

* Log in to the platform
* View assigned students
* Search for students
* Review student activity
* Monitor learning progress
* Review attempts or conversations when authorized
* Communicate with students
* Participate in shared chats

Teachers should only have access to students assigned to them.

If a student does not appear, the administrator should verify the teacher assignment.

---

# 4.3 Student Instructions

Students can:

* Log in to the platform
* Access their personal home page
* Start AI conversations in Hebrew
* Practice according to their learning level
* Play vocabulary games
* View previous conversations
* Communicate through shared chats
* Use speech and pronunciation functionality
* Monitor their learning progress
* Update supported profile preferences

## Using the AI Chat

1. Log in as a student.
2. Open the AI chat.
3. Start a new conversation.
4. Type or record a message.
5. Wait for the AI response.
6. Continue the conversation.
7. Review saved conversations later.

AI responses may occasionally contain mistakes. The AI assistant should be used as a learning aid and not as the only source of linguistic information.

## Using Speech Features

1. Allow microphone access in the browser.
2. Open a supported learning activity or conversation.
3. Select the microphone button.
4. Speak clearly.
5. Stop the recording.
6. Wait for transcription and feedback.
7. Review the returned text or pronunciation result.

Headphones are recommended when using speech functionality in a shared environment.

---

## Account Security

All users should:

* Log out when using a shared device
* Keep passwords private
* Avoid sharing accounts
* Report suspicious activity
* Change temporary passwords
* Avoid saving passwords on public computers

Administrators should suspend an account immediately if unauthorized access is suspected.

---

# 5. Frequently Asked Questions and Troubleshooting

## Why can I not log in?

Possible reasons:

* Incorrect email or password
* The account is suspended
* The account is temporarily locked
* The backend service is unavailable
* The internet connection is unavailable

Solution:

1. Check the email and password.
2. Wait if the account is temporarily locked.
3. Ask an administrator to confirm that the account is active.
4. Check that the backend service is running.
5. Reset the password when necessary.

---

## Why does the AI chat not respond?

Possible reasons:

* The AI service is unavailable
* The Gemini API usage limit was reached
* API credentials are invalid
* The backend cannot connect to the AI service
* There is an internet connection problem

Solution:

1. Check the internet connection.
2. Verify that the backend and AI service are running.
3. Review the AI service logs.
4. Verify the environment configuration.
5. Check the Gemini API usage limits.
6. Try again later.

---

## Why does the microphone not work?

Possible reasons:

* Microphone permission was denied
* No microphone is connected
* Another application is using the microphone
* Azure Speech configuration is unavailable
* The browser does not support the feature correctly

Solution:

1. Open browser site permissions.
2. Allow microphone access.
3. Confirm that the correct microphone is selected.
4. Close applications that may be using the microphone.
5. Refresh the page.
6. Try Google Chrome.

---

## Why does a teacher not see a student?

The student may not be assigned to the teacher.

Solution:

1. Log in as an administrator.
2. Open student or teacher management.
3. Find the relevant student.
4. Assign the teacher.
5. Save the changes.
6. Ask the teacher to refresh or log in again.

---

## Why is a page empty or showing no data?

Possible reasons:

* No data has been created yet
* Active filters exclude all results
* The user does not have permission
* Firestore is unavailable
* The backend service is unavailable

Solution:

1. Clear the active filters.
2. Verify the user role.
3. Refresh the page.
4. Confirm that relevant data exists.
5. Check the backend and Firestore connection.

---

## Why do shared-chat messages not appear?

Solution:

1. Confirm that the user has access to the conversation.
2. Refresh the page.
3. Verify the internet connection.
4. Confirm that the backend is available.
5. Check whether the conversation still exists.
6. Review backend logs for permission errors.

---

## Why does the website show “Connection Refused”?

This usually means that the backend is not running or the frontend is using an incorrect backend address.

Solution:

1. Start the backend.
2. Confirm that it is available on port `3000`.
3. Verify the frontend API configuration.
4. Restart the frontend after changing environment variables.

---

## Why does the system display a Quota error?

The external AI service rejected the request because its usage limit was reached.

Solution:

* Check the AI provider dashboard.
* Wait for the quota to reset.
* Verify the current usage plan.
* Check the configured fallback mechanism.
* Contact the technical administrator.

---

# 6. Support and Project Links

## Project Links

* **Live Website:**
  https://lisan-238bb.web.app/

* **GitHub Repository:**
  https://github.com/jce-kehila-2026/kehila2026-lisan

* **GitHub Wiki:**
  https://github.com/jce-kehila-2026/kehila2026-lisan/wiki

## Technical Support

Support arrangements should be agreed upon with the Lisan organization.

Recommended support information includes:

* Organization contact person
* Technical administrator
* Contact email
* Expected support period
* Procedure for reporting problems

When reporting a problem, include:

* User role
* Page where the problem occurred
* Approximate time of the problem
* Screenshot
* Error message
* Steps that caused the problem
* Browser and device type

Never include:

* Passwords
* API keys
* Firebase private keys
* JWT tokens
* Private user information

---

# Final Handover Checklist

Before transferring the system to the organization, confirm that:

* [ ] The live website is accessible.
* [ ] The backend service is deployed and working.
* [ ] The AI service is deployed and working.
* [ ] Firebase access was transferred securely.
* [ ] Production environment variables are configured.
* [ ] Administrator credentials were transferred privately.
* [ ] Temporary passwords were changed.
* [ ] The Wiki was updated.
* [ ] The organization received administrator instructions.
* [ ] The organization received teacher and student instructions.
* [ ] Sensitive credentials are not stored in GitHub.
* [ ] A final system test was completed.

---

# Security Notice

This Wiki must never contain:

* User passwords
* Private API keys
* Firebase service-account files
* JWT secrets
* Azure Speech credentials
* Gemini credentials
* Production environment files

All sensitive information must be transferred separately through a secure private channel.