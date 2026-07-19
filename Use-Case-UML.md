# Use Case UML

This page presents the main use-case diagram for the Lisan Learning Platform.

The system supports three main actors:

- **Student**
- **Teacher**
- **Admin**

The previous role name **Expert** was replaced with **Teacher** to match the final system roles.

---

## Use Case Diagram

```mermaid
flowchart LR

Student[Student]
Teacher[Teacher]
Admin[Admin]

System((Lisan Learning Platform))

Student --> Login[Login]
Student --> AIChat[Use AI Hebrew Chat]
Student --> Speech[Use Speech Features]
Student --> Games[Play Vocabulary Games]
Student --> Progress[View Learning Progress]
Student --> StudentChats[Use Shared Chats]
Student --> Profile[View Profile]

Teacher --> Login
Teacher --> ViewStudents[View Assigned Students]
Teacher --> ReviewProgress[Review Student Progress]
Teacher --> ReviewActivity[Review Student Activity]
Teacher --> TeacherChats[Communicate with Students]
Teacher --> UploadAudio[Upload Educational Audio Materials]

Admin --> Login
Admin --> ManageUsers[Manage Users]
Admin --> ManageRoles[Manage Roles and Permissions]
Admin --> AssignTeachers[Assign Students to Teachers]
Admin --> ManageVocabulary[Manage Vocabulary]
Admin --> ManageContent[Manage Educational Content]
Admin --> ReviewChats[Review AI Conversations]
Admin --> Analytics[View Analytics]
Admin --> Support[System Maintenance]

Login --> System
AIChat --> System
Speech --> System
Games --> System
Progress --> System
StudentChats --> System
Profile --> System
ViewStudents --> System
ReviewProgress --> System
ReviewActivity --> System
TeacherChats --> System
UploadAudio --> System
ManageUsers --> System
ManageRoles --> System
AssignTeachers --> System
ManageVocabulary --> System
ManageContent --> System
ReviewChats --> System
Analytics --> System
Support --> System
```

---

## Actor Descriptions

### Student

The student uses the platform to practice Hebrew, communicate with authorized users, use learning tools, and track personal progress.

Main student actions:

- Log in
- Use AI Hebrew chat
- Use Speech-to-Text and Text-to-Speech
- Play vocabulary games
- View learning progress
- Use shared chats
- View profile information

---

### Teacher

The teacher monitors assigned students, reviews their learning activity, and communicates with them.

Main teacher actions:

- Log in
- View assigned students
- Review student progress
- Review learning activity
- Communicate with students
- Upload educational audio materials when permitted

---

### Admin

The administrator manages the system after delivery.

Main administrator actions:

- Log in
- Manage users
- Manage roles and permissions
- Assign students to teachers
- Manage vocabulary
- Manage educational content
- Review AI conversations
- View analytics
- Maintain the system

---

## Notes

- The final supported roles are `student`, `teacher`, and `admin`.
- The role name `Expert` is no longer used in the final system documentation.
- Access to each feature depends on the authenticated user role and system permissions.