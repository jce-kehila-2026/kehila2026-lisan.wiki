# Administrator User Guide

This guide explains how an authorized administrator can access and maintain the Lisan Learning Platform.

The administrator is responsible for managing users, learning content, permissions, teacher assignments, system activity, and analytics.

---

## 1. Administrator Access

### Opening the Platform

Open the deployed Lisan website:

**https://lisan-238bb.web.app/**

### Logging In

1. Open the website.
2. Enter an authorized administrator email and password.
3. Select the login button.
4. After successful authentication, the administrator dashboard is displayed.

Administrator credentials must be transferred privately and must never be published in the Wiki or GitHub repository.

---

## 2. Administrator Dashboard

After login, the administrator is directed to the main dashboard.

The dashboard provides a general overview of the Lisan platform and displays real system information stored in Firebase and Firestore.

### Main Dashboard Information

The dashboard may display:

* Number of registered students
* Number of teachers
* Learning levels
* AI conversations
* AI messages
* Shared chats
* Audio recordings
* Learning progress
* System activity
* Vocabulary and educational content statistics

### Main Navigation

The upper navigation menu allows the administrator to access the main management areas, including:

* Students
* Teachers
* Conversations
* Vocabulary
* Learning materials
* Recordings and educational content

### Full Data Analytics

The dashboard includes an option to open the full analytics view:

**צפייה בניתוח הנתונים המלא**

This view provides more detailed information about:

* Student activity
* Teacher activity
* Learning progress
* AI usage
* Shared conversations
* Vocabulary
* Audio activity
* System statistics

The analytics data is calculated from actual system information and does not use manually generated values.

### Language and View Controls

The top section also includes:

* Hebrew and Arabic language selection
* Notifications
* Student-view preview
* Logout option

The student-view preview allows the administrator to inspect how the platform appears to student users without changing the administrator account permissions.

### Dashboard Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/b3aeeb6c-1703-47b7-9dfe-6d3bbdb4e155" alt="Administrator Dashboard" width="800">
</p>

---

## 3. Student Management

The student management screen allows the administrator to view, search, filter, add, edit, suspend, reactivate, and delete student accounts.

### Opening Student Management

1. Log in with an administrator account.
2. Select **תלמידות** from the upper navigation menu.
3. The list of registered students is displayed.

### Information Displayed

For each student, the table displays:

* Student name
* Email address
* Learning level
* Assigned teacher
* Account status
* Available management actions

### Searching for a Student

Use the search field to find a student by:

* Name
* Email address
* Learning level
* Assigned teacher

Search results are updated inside the same page.

### Filtering Students

The administrator can filter the student list by:

* **Learning level** – A1, A2, B1, or B2
* **Assigned teacher**
* **Account status** – active or suspended

Multiple filters may be used together.

To return to the complete list, clear the filters or select the option that displays all values.

### Refreshing the Student List

Select the **רענון** button to reload the current student information from the system.

This is useful after:

* Adding a new student
* Editing student information
* Changing a teacher assignment
* Changing account status

### Adding a Student

1. Select **הוספת תלמידה**.
2. Enter the required student information.
3. Enter a valid email address.
4. Select the appropriate learning level.
5. Assign a teacher when required.
6. Set an initial password according to the system requirements.
7. Save the student account.
8. Confirm that the new student appears in the table.
9. Transfer the login information privately to the student.

Temporary passwords must not be published in the Wiki or sent through a public channel.

### Editing a Student

1. Find the student using the search field or filters.
2. Select the pencil icon in the student row.
3. Update the required information.
4. Review the learning level and teacher assignment.
5. Save the changes.
6. Confirm that the updated information appears in the table.

### Suspending or Reactivating a Student

The status-control icon can be used to suspend or reactivate an account.

To suspend an account:

1. Find the relevant student.
2. Select the status-control icon.
3. Confirm the action when requested.
4. Verify that the student status changed.

A suspended student should not be able to use the platform until the account is reactivated.

To reactivate the student, repeat the process and select the reactivation option.

### Deleting a Student

1. Find the student.
2. Select the trash icon.
3. Confirm that the correct student was selected.
4. Confirm the deletion.

Before deleting a student, verify whether the account contains important learning progress, conversations, recordings, or other data.

Suspending the account is safer when the user may return later.

### Assigning a Teacher

A student can be connected to an appropriate teacher through the student editing interface.

1. Find the student.
2. Select the edit icon.
3. Open the teacher-assignment field.
4. Select the relevant teacher or teachers.
5. Save the changes.
6. Ask the teacher to refresh the teacher dashboard.

If the teacher does not see the student, confirm that the assignment was saved successfully.

### Student Management Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/0655e9fc-6f5d-477d-bb8a-854d5bf448db" alt="Student Management" width="800">
</p>

---

## 4. Teacher, Administrator, and Student Assignment Management

This screen allows the administrator to manage teacher and administrator accounts and assign students to teachers.

### Opening the Management Screen

1. Log in with an administrator account.
2. Select **מורות** from the upper navigation menu.
3. The system displays the registered teachers and administrators.

### Information Displayed

Each user card may display:

* User name
* Email address
* Number of assigned students
* Assigned learning levels
* Edit option
* Student assignment option
* Delete option

### Searching for a Teacher or Administrator

Use the teacher search field to search by:

* Name
* Email address

The results are updated within the same page.

### Searching by Student

Use the student search field to find teachers connected to a specific student.

This can help the administrator verify whether a student has been assigned correctly.

### Filtering by Learning Level

Use the learning-level filter to display users associated with:

* A1
* A2
* B1
* B2
* All levels

### Adding a Teacher or Administrator

1. Select **הוספת משתמש**.
2. Enter the user’s name and email.
3. Select the required role:

   * Teacher
   * Administrator
4. Enter a temporary password.
5. Select the relevant learning levels when required.
6. Save the account.
7. Confirm that the new user appears on the screen.
8. Transfer the login details privately.

Administrator permissions should only be given to an authorized and verified person.

### Editing a User

1. Find the relevant teacher or administrator.
2. Select **עריכה**.
3. Update the required information.
4. Review the role and assigned learning levels.
5. Save the changes.
6. Confirm that the updated information appears on the user card.

### Assigning Students to a Teacher

1. Find the relevant teacher.
2. Select **שיוך תלמידות**.
3. Review the available students.
4. Select the students who should be assigned to the teacher.
5. Remove assignments that are no longer required.
6. Save the changes.
7. Ask the teacher to refresh the dashboard or log in again.

A teacher should only see students assigned to that teacher.

### Reviewing Teacher Assignments

The user card displays the current number of assigned students.

The administrator should periodically verify:

* That every active student has an appropriate teacher
* That teachers only have access to assigned students
* That inactive students are removed from unnecessary assignments
* That the selected learning levels are correct

### Deleting a Teacher or Administrator

1. Find the relevant user.
2. Select **מחיקה**.
3. Verify that the correct account was selected.
4. Confirm the deletion.

Before deleting a teacher:

* Reassign the teacher’s students to another teacher.
* Verify whether important reviews or conversations are connected to the account.
* Prefer editing or disabling the account if the user may return later.

Deleting an administrator account should only be done after confirming that another authorized administrator can maintain the system.

### Teacher and Administrator Management Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/73b66413-2328-4f6b-a3e1-0b30840c5098" alt="Teacher and Administrator Management" width="800">
</p>

---

## 5. AI Conversation Review

The AI conversation review screen allows authorized administrators to examine student conversations that require educational or quality review.

### Opening the Conversation Review Screen

1. Log in with an administrator account.
2. Select **שיחות** from the upper navigation menu.
3. The list of AI conversations is displayed.

### Information Displayed

For every conversation, the table may display:

* Student name
* Conversation date and time
* Learning level
* Review status
* Conversation summary
* Review action

### Searching for a Conversation

Use the search field to find conversations by:

* Student name
* Learning level
* Conversation summary

The results are updated within the same page.

### Conversation Status

A conversation may display a status such as:

* Waiting for review
* Reviewed
* Requires attention

The exact status depends on the stored conversation and review information.

### Viewing and Reviewing a Conversation

1. Find the relevant conversation.
2. Select **צפייה / בדיקה**.
3. Review the conversation messages.
4. Check whether the AI response is appropriate for the student’s learning level.
5. Identify language, content, or technical problems.
6. Add a review or update the status when this functionality is available.
7. Save the review.

### What the Administrator Should Check

During the review, verify:

* The AI response is relevant to the student’s message.
* The language level is suitable for the student.
* The response does not contain inappropriate content.
* The response supports Hebrew learning.
* The conversation does not reveal sensitive personal information.
* Technical errors or repeated responses are documented.

### Privacy and Authorized Access

Conversation content may contain private student information.

Administrators must:

* Access conversations only for educational, maintenance, or quality-control purposes.
* Avoid sharing conversation content with unauthorized people.
* Avoid copying personal information into public documents.
* Follow the organization’s privacy rules.

### AI Conversation Review Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/4db574a9-1fbb-4d5b-ac4f-0cd3db70a564" alt="AI Conversation Review" width="800">
</p>

---

## 6. Vocabulary Review and Approval

The vocabulary review screen allows the administrator to examine new words submitted to the system before they are added to the approved learning content.

### Opening Vocabulary Review

1. Log in with an administrator account.
2. Select **מילים** from the upper navigation menu.
3. The list of words waiting for review is displayed.

### Information Displayed

For each submitted word, the table displays:

* Hebrew word
* Arabic translation or meaning
* Example sentence
* Review status
* Learning level
* Available actions

### Searching for a Word

Use the search field to find a submitted word by:

* Hebrew word
* Arabic translation
* Example sentence

The search results are updated on the same page.

### Reviewing a Word

Before approving a word, verify:

* The Hebrew spelling is correct.
* The Arabic translation is accurate.
* The example sentence is grammatically correct.
* The example is appropriate for language learning.
* The selected level matches the difficulty of the word.
* The word is not already stored in the approved vocabulary list.

### Changing the Learning Level

The administrator can assign the word to an appropriate level:

* A1
* A2
* B1
* B2

To change the level:

1. Find the relevant word.
2. Open the level selector.
3. Select the correct learning level.
4. Review the information again before approval.

### Approving a Word

1. Review the word, translation, example, and level.
2. Select **אישור**.
3. Confirm the action if requested.
4. Verify that the word is removed from the pending list or marked as approved.
5. Confirm that it appears in the approved vocabulary content when applicable.

Only correct and educationally appropriate words should be approved.

### Rejecting a Word

1. Find the incorrect or unsuitable word.
2. Select **דחייה**.
3. Confirm the rejection if requested.
4. Verify that the word is removed from the pending review list or marked as rejected.

A word should be rejected when:

* The translation is incorrect.
* The Hebrew word contains a spelling error.
* The example sentence is incorrect or unsuitable.
* The word is duplicated.
* The selected level is inappropriate and cannot be corrected during review.

### Recommended Review Practice

Administrators should:

* Review pending words regularly.
* Use consistent criteria for all levels.
* Avoid approving duplicate words.
* Confirm translations with a qualified Hebrew or Arabic speaker when uncertain.
* Verify that examples do not include personal or inappropriate information.

### Vocabulary Review Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/6b189567-a143-4573-adae-b6640b656eaa" alt="Vocabulary Review" width="800">
</p>

---

## 7. Educational Audio Materials

This screen allows authorized teachers or administrators to upload audio files and exercise materials for use in the Lisan learning platform.

### Opening the Audio Materials Screen

1. Log in with an authorized account.
2. Select **חומרים** from the upper navigation menu.
3. The audio-material upload screen is displayed.

### Uploading an Audio File

1. Select the upload area.
2. Choose an audio file from the device.
3. Confirm that the file format is supported.
4. Enter any additional information requested by the system.
5. Select the appropriate learning level.
6. Complete the upload.
7. Confirm that the new material appears in the recent uploads section.

### Supported File Formats

The screen supports common audio formats such as:

* WAV
* MP3
* M4A

Files should be clear, educational, and suitable for Hebrew language practice.

### Information Displayed for Uploaded Materials

Each uploaded material may display:

* Material or exercise title
* Upload date
* Teacher name
* Learning level
* Audio-file indicator

### Selecting the Learning Level

Each material should be assigned to the correct learning level:

* A1
* A2
* B1
* B2

The selected level should match the vocabulary, speaking speed, and difficulty of the recording.

### Recommended Upload Guidelines

Before uploading a file, verify that:

* The recording is clear and understandable.
* Background noise is limited.
* The content is appropriate for the selected level.
* The file does not contain private information.
* The title clearly describes the exercise.
* The audio does not duplicate existing material.

### Privacy and Copyright

Only upload recordings that the organization is authorized to use.

Do not upload:

* Private conversations
* Copyrighted material without permission
* Recordings containing personal information
* Files unrelated to Hebrew learning

### Reviewing Recent Uploads

The lower section displays recently uploaded exercise materials.

Use this section to confirm:

* The upload was completed successfully.
* The teacher name is correct.
* The assigned level is correct.
* The material title and date are displayed correctly.

### Educational Audio Materials Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/6494ab76-4334-47ba-a755-48e5e4ceb9f6" alt="Educational Audio Materials" width="800">
</p>

---

## 8. Full Data Analytics

The full analytics screen provides the administrator with a comprehensive overview of activity across the Lisan platform.

All displayed values are calculated from actual system data stored in Firebase and Firestore. The page does not use manually entered or random statistics.

### Opening the Analytics Screen

1. Log in with an administrator account.
2. Open the main administrator dashboard.
3. Select **צפייה בניתוח הנתונים המלא**.
4. The full analytics page is displayed.

The page can also be opened directly at:

**https://lisan-238bb.web.app/admin/analytics**

### Overview Cards

The upper section displays key system indicators, including:

* Total number of students
* Total number of teachers
* Total number of users
* Active users
* AI conversations
* AI messages
* Shared chats
* Audio recordings
* Pending vocabulary words
* Average learning progress

The values may change automatically as users interact with the platform.

### General Search

The general search field can be used to search for relevant students, teachers, or other available records.

Search results are displayed inside the same analytics page.

### Date Filtering

The administrator can select:

* Start date
* End date

After selecting the dates, select **סינון** to apply the filter.

Only data from the selected period is included in the displayed analytics when date information is available.

Select **רענון** to clear or refresh the current results.

### Analytics Sections

The lower navigation bar contains several analytics sections:

* **סקירה כללית** – general overview
* **תלמידות** – student analytics
* **מורות** – teacher analytics
* **התקדמות** – learning progress
* **שיחות AI** – AI conversation analytics
* **צ'אטים משותפים** – shared-chat analytics
* **אוצר מילים** – vocabulary analytics
* **הקלטות** – audio and recording analytics
* **מערכת** – system activity and errors

Selecting a section does not open a separate page. The content changes inside the same analytics screen.

### Student Analytics

The student section may display:

* Student name and email
* Learning level
* Assigned teacher
* Activity status
* AI conversation count
* Shared-message activity
* Audio-recording activity
* Learning progress
* Last activity

The administrator can use search and filters to identify active, inactive, high-progress, or low-progress students.

### Teacher Analytics

The teacher section may display:

* Teacher name and email
* Number of assigned students
* Student communication activity
* Reviews or evaluations
* Average progress of assigned students
* Last activity

This information helps the organization monitor teacher workload and student assignment distribution.

### Learning Progress Analytics

The progress section may include:

* Average system progress
* Progress by learning level
* Highest-progress students
* Students requiring additional support
* Detailed student progress records

A value of `0` or **אין נתונים** indicates that no relevant progress data is currently available.

### AI Analytics

The AI section may display:

* Total AI conversations
* Total AI messages
* AI activity by student or level
* Most active users
* API errors
* Quota-related errors
* Response-time information when available

The administrator should use this section to identify unusual failures or interruptions in the AI service.

### Shared-Chat Analytics

The shared-chat section may display:

* Total shared conversations
* Total messages
* Student-to-teacher conversations
* Student-to-student conversations
* Unread activity
* Most active participants

### Vocabulary Analytics

The vocabulary section may display:

* Total vocabulary items
* Pending words
* Approved words
* Rejected words
* Words by learning level

If no pending vocabulary exists, the corresponding value is displayed as `0`.

### Audio Analytics

The recording section may display:

* Total audio recordings
* Recordings by learning level
* Recordings by student
* Pronunciation scores when available
* Failed speech evaluations when available

### System Analytics

The system section may include available technical information such as:

* API errors
* Firebase errors
* AI service errors
* Failed login attempts
* Recent system events

Only information recorded by the system can be displayed.

### Interpreting Missing Data

When no data exists for a metric, the system displays:

* `0`
* An empty table
* **אין נתונים**

This does not necessarily indicate a technical error. It may simply mean that users have not yet generated the relevant activity.

### Refreshing the Analytics

Use the refresh button after:

* Adding or editing a user
* Completing a learning activity
* Sending an AI or shared-chat message
* Uploading an audio recording
* Approving or rejecting vocabulary

This reloads the newest available data from the system.

### Analytics Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/8f0dd2bf-590c-460f-ac2c-0a466430c042" alt="Full Data Analytics" width="800">
</p>
