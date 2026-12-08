# 🎓 GlobalFlow AI – AI-Driven Quality Learning Ecosystem

**Breaking Language Barriers. Empowering Educators. Transforming Learning.**

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-Framework-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google-Gemini_AI-4285F4?logo=google&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?logo=tailwindcss&logoColor=white)
![Backblaze](https://img.shields.io/badge/Backblaze-B2_Cloud_Storage-E21E29)

---

## 📖 About the Project

**GlobalFlow AI** is an AI-powered educational platform designed to make education more accessible, personalized, and efficient for students, professors, and academic institutions.

The platform combines the functionalities of a traditional Learning Management System (LMS) with Artificial Intelligence to address language barriers, reduce educators' manual workload, and simplify academic administration.

GlobalFlow AI enables students to access lectures in their preferred language, receive AI-powered learning assistance, attempt quizzes, and obtain detailed assignment feedback. Professors can record lectures directly within the platform, generate quizzes using AI, evaluate assignments, and manage academic activities.

The platform also supports a multi-university administrative hierarchy with centralized management, storage allocation, and system performance monitoring.

---

## 🎯 Project Objectives

- Reduce language barriers through multilingual lecture transcription and audio translation.
- Provide personalized AI-powered learning assistance to students.
- Reduce professors' workload through automated quiz generation and assignment evaluation.
- Simplify academic management through a hierarchical role-based system.
- Provide an integrated platform for lecture recording, learning, assessment, and academic administration.
- Support scalable cloud storage management through a subscription-based allocation model.

---

## ✨ Key Features

### 🌐 Multilingual Lecture Audio Translation

- Converts recorded lectures into text using Whisper-large-v3 through the Groq API.
- Translates lecture transcripts into different supported languages.
- Generates translated lecture audio using Text-to-Speech technology.
- Supports English, Hindi, and Gujarati.
- Allows students to learn in their preferred language without requiring professors to record the same lecture multiple times.

### 🎥 In-Browser Lecture Recording

Professors can record lectures directly within the web application without using external recording software.

The platform provides three recording modes:

- **Screen + Microphone:** Suitable for presentations, coding demonstrations, and practical explanations.
- **Camera + Microphone:** Suitable for face-to-camera lectures.
- **Screen + Camera + Microphone:** Combines screen sharing, webcam recording, and voice narration.

Professors can also upload previously recorded audio and video files for AI processing.

### 📝 AI-Based Lecture Transcription

- Automatically converts lecture audio into text.
- Generates timestamped transcript segments.
- Helps students locate specific topics within a lecture.
- Supports multilingual transcript translation.
- Provides downloadable transcript resources for revision.

### 🤖 AI-Based Assignment Evaluation

- Professors create assignments by uploading question PDFs.
- Students submit their completed assignments in PDF format.
- Google Gemini evaluates student answers using the original question PDF as context.
- Generates question-wise marks and detailed feedback.
- Identifies unanswered questions and calculates total marks.
- Reduces repetitive evaluation work while supporting professor review.

### 📚 Personalized AI Study Assistant

- Provides AI-powered academic assistance to students.
- Helps students understand difficult concepts through simple explanations and examples.
- Supports examination preparation, revision, and doubt solving.
- Allows students to continue conversations and ask follow-up questions.
- Encourages independent and self-paced learning.

### 💬 Lecture-Specific AI Assistant

- Provides AI assistance directly within the lecture page.
- Uses the lecture transcript as context when answering questions.
- Helps students understand specific topics covered by their professors.
- Allows students to resolve doubts without switching to external applications.

### 🧠 AI-Powered Quiz Generation

- Generates multiple-choice questions directly from lecture transcripts.
- Provides answer options and correct answers.
- Reduces manual quiz preparation.
- Automatically evaluates submitted quiz answers.
- Helps professors assess students' understanding of lecture content.

### 🛡️ Quiz Proctoring

- Monitors browser tab switching during assessments.
- Detects full-screen exits.
- Records potential assessment violations.
- Provides proctoring information for professor review.

### ☁️ Subscription-Based Storage Allocation

- Uses Backblaze B2 for cloud-based object storage.
- Allows the Super Admin to allocate storage to individual universities.
- Supports further storage distribution among institutions.
- Tracks allocated, utilized, and remaining storage.
- Supports a potential subscription-based business model.
- Helps manage cloud storage resources and operational costs.

### 📊 System Analytics and Performance Monitoring

- Monitors system operations and their execution times.
- Tracks successful and failed operations.
- Helps identify slow-running processes and performance bottlenecks.
- Provides insights into system performance and reliability.
- Assists administrators in identifying and investigating operational issues.

---

## 👥 User Roles and Academic Hierarchy

GlobalFlow AI follows a hierarchical Role-Based Access Control (RBAC) structure to manage multiple universities, institutions, and departments within a single platform.

    Super Admin
        │
        └── University Admin
                │
                └── Institution Admin
                        │
                        └── Department Admin
                                │
                                ├── Academic Admin
                                │
                                └── Professor

    Students access academic resources through their enrolled courses.

### 👑 Super Admin

- Create, update, and delete universities.
- Create and manage University Admin accounts.
- Allocate storage to universities.
- Monitor cloud storage utilization.
- Monitor system performance and failed operations.
- Manage overall platform activities.

### 🏛️ University Admin

- Create and manage institutions.
- Create and manage Institution Admin accounts.
- Monitor university-level academic activities.
- Manage and monitor institutional storage allocation.
- View university-level analytics.

### 🏫 Institution Admin

- Create and manage departments.
- Create and manage Department Admin accounts.
- Monitor departmental academic performance.
- Manage institutional resources and storage usage.

### 🏢 Department Admin

- Create and manage Academic Admin accounts.
- Create and manage Professor accounts.
- Manage department-level academic activities.
- Monitor departmental performance.

### 📋 Academic Admin

The Academic Admin plays an important role in managing the academic structure of an institution.

- Manage academic semesters and divisions.
- Manage courses and academic records.
- Assign professors to their respective courses.
- Organize student and course associations.
- Maintain the academic structure required for teaching and learning activities.

### 👨‍🏫 Professor

- Access assigned courses through a dedicated dashboard.
- Upload audio and video lectures.
- Record lectures directly within the web application.
- Manage uploaded lectures and transcripts.
- Generate quizzes using AI.
- Create assignments and review AI-generated evaluations.
- Record and manage student attendance.
- Maintain academic marks through the gradebook.
- View individual student history and academic activities.
- Monitor course-level student performance.

### 👨‍🎓 Student

- Access enrolled courses and available lectures.
- Watch or listen to recorded lectures.
- Translate lecture transcripts into preferred languages.
- Listen to AI-generated multilingual lecture audio.
- Interact with the lecture-specific AI Assistant.
- Use the personalized AI Study Assistant.
- Attempt quizzes and view results.
- Submit assignments and receive AI-generated feedback.
- Track attendance, marks, and academic progress.
- Download available learning resources.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface development |
| Vite | Frontend development and build tool |
| Tailwind CSS | Responsive user interface styling |
| JavaScript | Client-side application logic |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side application execution |
| Express.js | REST API development |
| MongoDB | NoSQL database management |
| Mongoose | Database schema and document management |
| JWT | Token-based user authentication |
| bcrypt | Secure password hashing |
| PDFKit | PDF document generation |

### Artificial Intelligence and Cloud Services

| Technology | Purpose |
|---|---|
| Whisper-large-v3 | Multilingual speech recognition and transcription |
| Groq API | Speech recognition model inference |
| Google Gemini | Translation, quiz generation, assignment evaluation, and AI assistance |
| Text-to-Speech | Multilingual lecture audio generation |
| Backblaze B2 | Cloud-based object storage |
| S3-Compatible API | Cloud storage integration |

### Development Tools

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code management and collaboration |
| Visual Studio Code | Application development |

---

## 🏗️ System Architecture

GlobalFlow AI follows a client-server architecture that separates the user interface, backend services, database, AI processing, and cloud storage.

    ┌──────────────────────────────────────┐
    │                Users                 │
    │    Admins | Professors | Students    │
    └──────────────────┬───────────────────┘
                       │
                       ▼
    ┌──────────────────────────────────────┐
    │               Frontend               │
    │     React.js + Vite + Tailwind CSS   │
    └──────────────────┬───────────────────┘
                       │
                    REST API
                       │
                       ▼
    ┌──────────────────────────────────────┐
    │               Backend                │
    │         Node.js + Express.js         │
    │      Authentication & Authorization  │
    │           Application Logic          │
    └──────────┬───────────┬─────────┬─────┘
               │           │         │
               ▼           ▼         ▼
         ┌──────────┐ ┌─────────┐ ┌───────────┐
         │ MongoDB  │ │   AI    │ │ Backblaze │
         │ Database │ │Services │ │    B2     │
         └──────────┘ └─────────┘ └───────────┘
                       │
                       ├── Groq / Whisper
                       ├── Google Gemini
                       └── Text-to-Speech

The frontend communicates with the backend through REST APIs. The backend handles authentication, authorization, academic workflows, database operations, AI service integration, and cloud storage management.

---

## ⚙️ Core System Workflows

### Multilingual Lecture Processing

    Lecture Upload / In-Browser Recording
                    ↓
            Cloud Storage
                    ↓
      Speech-to-Text (Whisper + Groq)
                    ↓
          Timestamped Transcript
                    ↓
           Language Translation
                    ↓
            Text-to-Speech
                    ↓
        Multilingual Lecture Audio
                    ↓
            Student Learning

### AI Assignment Evaluation

    Professor Uploads Question PDF
                    ↓
          Student Submits Answer PDF
                    ↓
       Question PDF + Student Answer PDF
                    ↓
           Google Gemini Evaluation
                    ↓
        Question-Wise Marks and Feedback
                    ↓
           Total Marks Calculation
                    ↓
        Results Available to Users

### AI Quiz Generation

    Lecture Transcript
            ↓
      Google Gemini
            ↓
    AI-Generated Questions
            ↓
      Quiz Publication
            ↓
      Student Attempts
            ↓
    Automatic Evaluation
            ↓
      Score and Results

---

## 🔐 Security and Access Control

The platform implements security mechanisms to protect academic information and restrict unauthorized access.

- JWT-based authentication.
- Secure password hashing using bcrypt.
- Role-Based Access Control (RBAC).
- Protected backend API endpoints.
- University, institution, and department-level data isolation.
- Input validation and authorization checks.
- Controlled access to cloud-stored resources.
- System activity and audit monitoring.

---

## 📈 Functional Requirements

| Requirement | Description |
|---|---|
| User Management | Manage authentication and role-based permissions. |
| Academic Management | Manage universities, institutions, departments, courses, and academic structures. |
| Lecture Management | Record, upload, process, and manage lectures. |
| Multilingual Learning | Generate translated transcripts and lecture audio. |
| AI Learning Assistance | Provide lecture-specific and personalized academic assistance. |
| Assessment Management | Manage quizzes, assignments, and automated evaluations. |
| Attendance and Gradebook | Maintain attendance records and academic marks. |
| Storage Management | Allocate and monitor cloud storage resources. |
| System Analytics | Monitor system operations and performance. |

## 📋 Non-Functional Requirements

| Requirement | Description |
|---|---|
| Performance | Efficient AI processing and responsive system operations. |
| Scalability | Support increasing users, institutions, and academic resources. |
| Security | Protect sensitive information through authentication and access control. |
| Reliability | Provide consistent system operation and identify processing failures. |
| Usability | Provide a simple, responsive, and user-friendly interface. |
| Maintainability | Support future improvements through modular application design. |

---

## 🚀 Getting Started

### Prerequisites

Ensure that the following tools and services are available before setting up the project:

- Node.js
- npm
- MongoDB
- Git
- Groq API credentials
- Google Gemini API credentials
- Backblaze B2 cloud storage credentials

### Clone the Repository

    git clone https://github.com/VrajPatel82/AI-Driven-Quality-Learning-Ecosystem.git

    cd AI-Driven-Quality-Learning-Ecosystem

### Install Dependencies

Navigate to the respective frontend and backend directories and install the required dependencies.

    npm install

### Environment Configuration

Configure the required environment variables according to the application's configuration, including:

- MongoDB connection URI
- JWT secret
- Groq API key
- Google Gemini API key
- Backblaze B2 credentials
- Cloud storage bucket and endpoint configuration
- Backend and frontend URLs

**Note:** Never commit API keys, passwords, or other sensitive credentials to the repository.

### Run the Application

Use the development scripts defined in the respective frontend and backend `package.json` files to start the application.

---

## 🧪 Testing

The application has been tested across different functional modules, including:

- User authentication and role-based authorization.
- Academic hierarchy and user management.
- Lecture uploading and AI transcription.
- Multilingual transcript and audio generation.
- AI-based quiz generation and evaluation.
- Assignment submission and AI evaluation.
- Attendance and gradebook management.
- Cloud storage allocation.
- System analytics and performance monitoring.

---

## ⚠️ Current Limitations

- Multilingual support currently focuses on English, Hindi, and Gujarati.
- AI-powered features depend on external API availability.
- Transcription accuracy depends on the quality of the original audio.
- AI processing time may vary depending on lecture length and service availability.
- Assignment evaluation may face difficulties with unclear handwritten or scanned documents.
- AI-generated responses and evaluation results may require human review.

---

## 🔮 Future Scope

- Real-time multilingual lecture transcription and translation.
- Support for additional regional and international languages.
- Improved handwritten assignment recognition and evaluation.
- Advanced personalized learning recommendations.
- Predictive analytics for student academic performance.
- Dedicated mobile applications for Android and iOS.
- Enhanced assessment security and proctoring.
- Integration with other educational platforms.
- Further improvements in AI processing efficiency and scalability.

---

## 📚 References

- [Backblaze B2 Cloud Storage Documentation](https://www.backblaze.com/docs/cloud-storage-s3-compatible-api)
- [Moodle Learning Platform](https://moodle.org/)
- [Canvas LMS](https://www.instructure.com/canvas)
- [Blackboard Learning Management System](https://www.blackboard.com)
- [OpenAI Whisper](https://github.com/openai/whisper)
- [Groq Documentation](https://console.groq.com/docs)
- [Node.js Documentation](https://nodejs.org/docs/latest/api)
- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [Google Gemini AI Documentation](https://ai.google.dev/)
- [ECMAScript Language Specification](https://www.ecma-international.org/publications-and-standards/standards/ecma-262/)
- [JSON Web Token – RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)
- [GitHub Documentation](https://docs.github.com/)

---

## 👨‍💻 Project Team

Developed as an academic engineering project under the guidance of **Prof. Hiten Sadani**.

**GitHub Repository:** [AI-Driven Quality Learning Ecosystem](https://github.com/VrajPatel82/AI-Driven-Quality-Learning-Ecosystem)

---

## 🙏 Acknowledgements

We would like to express our sincere gratitude to our project guide, faculty members, and everyone who supported us throughout the development of this project.

We also acknowledge the open-source technologies, AI services, and cloud platforms that made the development of GlobalFlow AI possible.

---

## 🌟 Conclusion

GlobalFlow AI brings together Artificial Intelligence, multilingual education, automated assessment, and academic administration within a unified educational platform.

The project aims to make education more accessible to students, reduce repetitive work for educators, and provide institutions with an organized and scalable academic management solution.

Rather than replacing traditional teaching methods, GlobalFlow AI uses technology to support educators and improve the overall learning experience.

---

**GlobalFlow AI — Learn Beyond Language Barriers.**

⭐ If you find this project interesting, consider giving the repository a star!
