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

- JWT configuration
- Firebase credentials
- Gemini API credentials
- Azure Speech credentials
- AI service configuration
- Internal service secrets
- Allowed frontend origins

Security requirements:

- Never upload these files to GitHub.
- Never include their contents in the Wiki.
- Never place Firebase private credentials in the frontend.
- Transfer credentials only through a secure private channel.
- Replace any credential that may have been exposed.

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

| Service | Address |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:3000` |
| AI Service | `http://127.0.0.1:8000` |

---

# 4. User and Maintenance Instructions

## 4.1 Administrator Instructions

The administrator is responsible for maintaining the platform after delivery.

### Administrator Login

1. Open the live website.
2. Enter the administrator email and password.
3. Select the login button.
4. After successful authentication, the administrator dashboard is displayed.

### Managing Students

Administrators can:

- View registered students
- Search for a student
- Create a student account
- Edit student information
- Change the student’s learning level
- Suspend or reactivate an account
- Delete an account when necessary
- Assign one or more teachers to a student

### Creating a Student

1. Open the student management section.
2. Select the option to add a student.
3. Enter the student’s name and email.
4. Select the appropriate learning level.
5. Enter a temporary password.
6. Assign a teacher when required.
7. Save the new account.
8. Send login details privately to the student.

### Managing Teachers

Administrators can:

- View registered teachers
- Search for a teacher
- Create a teacher account
- Edit teacher information
- Suspend or reactivate an account
- Assign students to teachers
- Remove teacher assignments

### Creating a Teacher

1. Open the teacher management section.
2. Select the option to add a teacher.
3. Enter the teacher’s name and email.
4. Enter a temporary password.
5. Save the account.
6. Assign the relevant students.
7. Save the assignments.

### Managing Roles and Permissions

The system supports:

- `student`
- `teacher`
- `admin`

Only authorized administrators should change user roles.

Before changing a role:

1. Confirm the identity of the user.
2. Confirm that the new role is required.
3. Change the role through the administrator interface.
4. Save the change.
5. Ask the user to log out and log in again.
6. Confirm that the correct interface is displayed.

Administrator permissions must never be given to an unverified user.

### Assigning Students to Teachers

1. Open the student or teacher management section.
2. Select the relevant student.
3. Open the teacher assignment option.
4. Select one or more teachers.
5. Save the changes.
6. Ask the teacher to refresh the page.

### Managing Vocabulary

Administrators can:

- View submitted vocabulary
- Search for words
- Filter words by level or status
- Approve appropriate words
- Reject incorrect words
- Edit vocabulary information
- Organize vocabulary by learning level

### Managing Audio and Educational Content

Administrators may manage:

- Audio recordings
- Vocabulary content
- Educational materials
- Learning-level assignments
- Active or inactive content

Before deleting content, verify that it is not currently being used by students or teachers.

### Analytics and Reports

Where available, the analytics section may display:

- Total students and teachers
- Active users
- AI conversations
- Shared chats
- Vocabulary activity
- Audio activity
- Learning progress
- System errors

Analytics must be calculated from real stored system data.

---

## 4.2 Teacher Instructions

Teachers can:

- Log in to the platform
- View assigned students
- Search for students
- Review student activity
- Monitor learning progress
- Review attempts or conversations when authorized
- Communicate with students
- Participate in shared chats

Teachers should only have access to students assigned to them.

If a student does not appear, the administrator should verify the teacher assignment.

---

## 4.3 Student Instructions

Students can:

- Log in to the platform
- Access their personal home page
- Start AI conversations in Hebrew
- Practice according to their learning level
- Play vocabulary games
- View previous conversations
- Communicate through shared chats
- Use speech and pronunciation functionality
- Monitor their learning progress
- Update supported profile preferences

### Using the AI Chat

1. Log in as a student.
2. Open the AI chat.
3. Start a new conversation.
4. Type or record a message.
5. Wait for the AI response.
6. Continue the conversation.
7. Review saved conversations later.

AI responses may occasionally contain mistakes. The AI assistant should be used as a learning aid and not as the only source of linguistic information.

### Using Speech Features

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

- Log out when using a shared device
- Keep passwords private
- Avoid sharing accounts
- Report suspicious activity
- Change temporary passwords
- Avoid saving passwords on public computers

Administrators should suspend an account immediately if unauthorized access is suspected.

---

# 5. Frequently Asked Questions and Troubleshooting

## Why can I not log in?

Possible reasons:

- Incorrect email or password
- The account is suspended
- The account is temporarily locked
- The backend service is unavailable
- The internet connection is unavailable

Solution:

1. Check the email and password.
2. Wait if the account is temporarily locked.
3. Ask an administrator to confirm that the account is active.
4. Check that the backend service is running.
5. Reset the password when necessary.

---

## Why does the AI chat not respond?

Possible reasons:

- The AI service is unavailable
- The Gemini API usage limit was reached
- API credentials are invalid
- The backend cannot connect to the AI service
- There is an internet connection problem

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

- Microphone permission was denied
- No microphone is connected
- Another application is using the microphone
- Azure Speech configuration is unavailable
- The browser does not support the feature correctly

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

- No data has been created yet
- Active filters exclude all results
- The user does not have permission
- Firestore is unavailable
- The backend service is unavailable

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

- Check the AI provider dashboard.
- Wait for the quota to reset.
- Verify the current usage plan.
- Check the configured fallback mechanism.
- Contact the technical administrator.

---

# 6. Support and Project Links

## Project Links

- **Live Website:**  
  https://lisan-238bb.web.app/

- **GitHub Repository:**  
  https://github.com/jce-kehila-2026/kehila2026-lisan

- **GitHub Wiki:**  
  https://github.com/jce-kehila-2026/kehila2026-lisan/wiki

## Technical Support

Support arrangements should be agreed upon with the Lisan organization.

Recommended support information includes:

- Organization contact person
- Technical administrator
- Contact email
- Expected support period
- Procedure for reporting problems

When reporting a problem, include:

- User role
- Page where the problem occurred
- Approximate time of the problem
- Screenshot
- Error message
- Browser and device type
- Steps that caused the problem

Never include:

- Passwords
- API keys
- Firebase private keys
- JWT tokens
- Private user information

---

# Final Handover Checklist

Before transferring the system to the organization, confirm that:

- [ ] The live website is accessible.
- [ ] The backend service is deployed and working.
- [ ] The AI service is deployed and working.
- [ ] Firebase access was transferred securely.
- [ ] Production environment variables are configured.
- [ ] Administrator credentials were transferred privately.
- [ ] Temporary passwords were changed.
- [ ] The Wiki was updated.
- [ ] The organization received administrator instructions.
- [ ] The organization received teacher and student instructions.
- [ ] Sensitive credentials are not stored in GitHub.
- [ ] A final system test was completed.

---

# Security Notice

This Wiki must never contain:

- User passwords
- Private API keys
- Firebase service-account files
- JWT secrets
- Azure Speech credentials
- Gemini credentials
- Production environment files

All sensitive information must be transferred separately through a secure private channel.