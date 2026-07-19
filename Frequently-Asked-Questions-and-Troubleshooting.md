# Frequently Asked Questions and Troubleshooting

This page lists common problems that may occur while using the Lisan Learning Platform and explains how to solve them.

The platform is available at:

**https://lisan-238bb.web.app/**

---

## 1. Login Problems

## The user cannot log in

### Possible reasons

* The email address is incorrect.
* The password is incorrect.
* The account is suspended.
* The account is temporarily locked after repeated failed login attempts.
* The backend service is unavailable.
* The internet connection is not working.

### Solution

1. Verify that the email address is correct.
2. Verify that the password is correct.
3. Check whether the account is active.
4. If the account is locked, wait for the lock period to end.
5. Ask an administrator to reset the password if needed.
6. Check that the system services are running.

---

## The account is locked after failed login attempts

### Reason

The system may temporarily lock an account after several failed login attempts.

This is a security feature that protects accounts from unauthorized access.

### Solution

1. Wait for the lock period to end.
2. Try logging in again with the correct password.
3. If the user still cannot log in, contact an administrator.
4. The administrator should verify the account status and update the password if necessary.

---

## The user logs in but sees the wrong page

### Possible reasons

* The user role is incorrect.
* The account was created with the wrong permission.
* The user session contains old information.

### Solution

1. Log out.
2. Log in again.
3. Ask an administrator to check the user role.
4. Confirm that the role is one of the supported roles:

   * `student`
   * `teacher`
   * `admin`
5. After changing a role, the user should log out and log in again.

---

# 2. AI Chat Problems

## The AI chat does not respond

### Possible reasons

* The AI service is unavailable.
* The Gemini API usage limit was reached.
* API credentials are invalid or missing.
* The backend cannot connect to the AI service.
* The internet connection is unstable.

### Solution

1. Check the internet connection.
2. Refresh the page.
3. Try sending the message again.
4. Verify that the backend service is running.
5. Verify that the AI service is running.
6. Check the AI service logs.
7. Check Gemini API usage limits.
8. Contact the technical administrator if the problem continues.

---

## The system shows a Gemini Quota error

### Reason

The external AI provider rejected the request because the API usage limit was reached.

### Solution

1. Wait until the quota resets.
2. Check the Gemini API dashboard.
3. Verify that the configured API key is valid.
4. Verify the billing or usage plan when applicable.
5. Use another configured key only if it was approved by the technical administrator.
6. Contact the technical administrator if the issue continues.

---

## The AI response is incorrect or unsuitable

### Reason

AI-generated responses may occasionally contain mistakes or unsuitable explanations.

### Solution

1. Use the response as learning support, not as the only source of truth.
2. Ask a teacher to review unclear answers.
3. Report repeated or inappropriate AI responses to an administrator.
4. Administrators can review AI conversations when authorized.

---

## The AI answer is too difficult for the student

### Possible reasons

* The student’s learning level is incorrect.
* The prompt or conversation was too advanced.
* The AI did not adapt correctly to the student’s level.

### Solution

1. Check the student’s assigned learning level.
2. Ask the student to use simpler messages.
3. Use Arabic explanation when available.
4. Ask an administrator to update the student’s level if needed.

---

# 3. Speech and Microphone Problems

## The microphone does not work

### Possible reasons

* Microphone permission was denied in the browser.
* No microphone is connected.
* The wrong microphone is selected.
* Another application is using the microphone.
* The browser does not fully support the feature.
* Azure Speech configuration is unavailable.

### Solution

1. Open the browser site permissions.
2. Allow microphone access.
3. Confirm that the correct microphone is selected.
4. Close other applications that may use the microphone.
5. Refresh the page.
6. Try Google Chrome.
7. If the issue affects all users, check Azure Speech configuration.

---

## Speech-to-Text does not recognize the student correctly

### Possible reasons

* Background noise is too loud.
* The student is speaking too quietly.
* The microphone quality is low.
* The internet connection is unstable.
* Speech-service configuration is unavailable.

### Solution

1. Move to a quieter place.
2. Speak clearly and slowly.
3. Use headphones with a microphone.
4. Try recording again.
5. Refresh the page.
6. Contact an administrator if the issue continues.

---

## Text-to-Speech audio is not playing

### Possible reasons

* The device volume is muted.
* The browser blocked audio playback.
* The selected audio output device is incorrect.
* The speech service is unavailable.

### Solution

1. Check the device volume.
2. Check the browser audio permissions.
3. Try clicking the speaker button again.
4. Use another browser if needed.
5. Contact an administrator if the issue affects all users.

---

# 4. Student and Teacher Access Problems

## A teacher cannot see a student

### Possible reasons

* The student is not assigned to the teacher.
* The teacher account has incorrect permissions.
* The student account is suspended.
* The teacher dashboard was not refreshed.

### Solution

1. Log in as an administrator.
2. Open the student or teacher management screen.
3. Find the relevant student.
4. Assign the student to the correct teacher.
5. Save the changes.
6. Ask the teacher to refresh the page or log in again.

---

## A student cannot open a shared chat

### Possible reasons

* The student does not have permission to chat with that user.
* The conversation does not exist.
* The participant was removed.
* The backend service is unavailable.

### Solution

1. Refresh the shared-chat page.
2. Check whether the conversation exists.
3. Confirm that the selected participant is allowed.
4. Ask an administrator to verify permissions.
5. Try creating a new conversation if allowed.

---

## Shared-chat messages are not appearing

### Possible reasons

* The internet connection is unstable.
* The conversation was not refreshed.
* The user is not authorized to view the conversation.
* The backend service is unavailable.

### Solution

1. Refresh the conversation page.
2. Return to the shared-chat list.
3. Open the conversation again.
4. Check the internet connection.
5. Contact an administrator if the issue continues.

---

# 5. Vocabulary and Games Problems

## Vocabulary words do not appear

### Possible reasons

* No words are available for the student’s level.
* The selected category has no words.
* Words are still waiting for administrator approval.
* Active filters are hiding the results.

### Solution

1. Check the selected category.
2. Try another category.
3. Check the student’s learning level.
4. Ask an administrator to review pending vocabulary.
5. Clear any filters if available.

---

## A vocabulary game does not update progress

### Possible reasons

* The quiz was not completed.
* The result was not saved.
* The internet connection was interrupted.
* The backend service is unavailable.

### Solution

1. Complete the full quiz.
2. Wait for the result screen if available.
3. Refresh the profile or progress page.
4. Try the quiz again.
5. Contact an administrator if progress is still not saved.

---

## A word translation is incorrect

### Solution

1. Report the word to a teacher or administrator.
2. The administrator should review the word.
3. Incorrect words should be rejected or edited.
4. Only accurate and appropriate vocabulary should be approved.

---

# 6. Progress and Analytics Problems

## No progress data is displayed

### Possible reasons

* The student has not completed enough activities.
* Progress data has not been generated yet.
* The page needs refreshing.
* Firestore data is unavailable.
* The progress calculation has no relevant records.

### Solution

1. Complete more learning activities.
2. Refresh the page.
3. Log out and log in again.
4. Ask an administrator to check the student activity.
5. Contact technical support if data should exist but does not appear.

---

## The analytics page shows `0` or “אין נתונים”

### Reason

This usually means that no relevant data exists for that metric.

For example:

* No audio recordings were uploaded.
* No words are pending review.
* No progress records exist yet.
* No activity happened in the selected date range.

### Solution

1. Clear date filters.
2. Refresh the analytics page.
3. Confirm that the relevant activity exists.
4. Check whether the selected section has data.
5. If the problem continues, check backend and Firestore access.

---

## Analytics numbers do not update immediately

### Possible reasons

* The page has not been refreshed.
* The browser is showing old data.
* Firestore data update is delayed.
* The activity was not saved.

### Solution

1. Select the refresh button.
2. Refresh the browser page.
3. Wait a short time.
4. Verify that the activity was completed and saved.
5. Contact technical support if the data still does not update.

---

# 7. Page and Connection Problems

## The website shows “Connection Refused”

### Reason

This usually means that the frontend cannot reach the backend service.

### Solution for local development

1. Start the backend service.
2. Confirm that the backend is running on port `3000`.
3. Confirm that the frontend is running on port `5173`.
4. Verify the frontend API configuration.
5. Restart the frontend after environment changes.

### Solution for production

1. Check that the deployed backend service is running.
2. Check hosting-service logs.
3. Confirm that environment variables are configured.
4. Contact the technical administrator.

---

## A page is empty or does not load

### Possible reasons

* The user does not have permission.
* The backend service is unavailable.
* Firestore is unavailable.
* The browser session expired.
* The page has no data to display.

### Solution

1. Refresh the page.
2. Log out and log in again.
3. Verify the user role.
4. Check internet connectivity.
5. Contact an administrator if the issue continues.

---

## The user is redirected to login

### Possible reasons

* The session expired.
* The authentication token is missing.
* The user logged out from another tab.
* The browser storage was cleared.

### Solution

1. Log in again.
2. Avoid clearing browser storage during use.
3. Contact an administrator if the problem repeats frequently.

---

# 8. File and Audio Upload Problems

## Audio upload fails

### Possible reasons

* Unsupported file format.
* File size is too large.
* Internet connection failed during upload.
* The backend service is unavailable.
* Storage or upload configuration is unavailable.

### Solution

1. Use a supported audio format:

   * WAV
   * MP3
   * M4A
2. Try a smaller file.
3. Check the internet connection.
4. Refresh the page and try again.
5. Contact the technical administrator if upload fails for all users.

---

## Uploaded material does not appear

### Possible reasons

* The upload was not completed.
* The page needs refresh.
* The material was saved under another level or category.
* The user does not have permission to view it.

### Solution

1. Refresh the materials page.
2. Check the selected learning level.
3. Search for the material name.
4. Ask an administrator to verify the upload record.

---

# 9. Security and Privacy Issues

## A user suspects unauthorized access

### Immediate action

1. Contact an administrator.
2. Suspend the account if necessary.
3. Change the password.
4. Review recent activity.
5. Rotate exposed credentials if needed.

---

## Sensitive information was accidentally shared

### Examples

* Password
* API key
* Firebase private key
* JWT token
* Azure Speech credential
* Gemini credential

### Required action

1. Remove the exposed information immediately.
2. Rotate the exposed credential.
3. Update the environment configuration.
4. Check system logs if available.
5. Notify the responsible technical administrator.

Sensitive information must never be stored in GitHub, Wiki pages, screenshots, or public messages.

---

# 10. Contact and Support

When reporting a problem, include:

* User role
* Page where the issue occurred
* Approximate time
* Screenshot
* Error message
* Steps that caused the problem
* Browser name
* Device type

Do not include:

* Passwords
* API keys
* Firebase private keys
* JWT tokens
* Private user information

For code-related problems, the organization may use the GitHub repository issue tracker if this support process remains active.

---

# Related Documentation

* [[Customer Handover and Installation]]
* [[Administrator User Guide]]
* [[Student and Teacher Guide]]
* [[Roles and Permissions]]
