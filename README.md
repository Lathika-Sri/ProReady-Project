# ProReady — AI-Assisted Career Preparation Platform

An AI-powered career preparation platform that combines resume generation, personalized learning roadmaps, notes summarization, study-resource management, and learning progress tracking in one application.

**Repository:** [Lathika-Sri/ProReady-Project](https://github.com/Lathika-Sri/ProReady-Project)

## At a Glance

| Area | Technology / Implementation |
|---|---|
| Frontend | React 18, React Router, Tailwind CSS, Recharts |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| AI Integration | Google Gemini API (`gemini-2.5-flash`) |
| Resume Generation | AI-assisted content generation |
| PDF Generation | PDFKit |
| Study Tracking | Session management and learning streaks |
| API Communication | Axios, REST APIs |

## 1. Problem Statement

Students often use multiple disconnected applications for career preparation, including document editors for resumes, bookmarks for learning resources, spreadsheets for tracking study progress, and separate AI tools for learning plans.

Managing these activities independently makes it difficult to organize preparation and monitor progress.

ProReady brings these workflows together through a centralized career preparation platform.

The application allows users to:

- Create and manage their career profiles.
- Generate AI-assisted resume content.
- Download structured resumes in PDF format.
- Generate role-oriented learning roadmaps.
- Summarize study notes using AI.
- Manage learning resources.
- Track study sessions and learning streaks.
- Monitor preparation activities through analytics.

## 2. System Architecture

ProReady follows a client-server architecture with a React frontend, Express REST API, MongoDB persistence, and Google Gemini API integration.

### Architecture Overview

```mermaid
flowchart TD
    A[Student] --> B[React Frontend]
    B -->|Axios REST API| C[Express Backend]
    C --> D[JWT Authentication Middleware]
    D --> E[Feature Controllers]

    E --> F[Resume Module]
    E --> G[Learning Roadmap Module]
    E --> H[Notes Module]
    E --> I[Resource Management]
    E --> J[Study Session and Streak Module]

    F --> K[Google Gemini API]
    G --> K
    H --> K

    F --> L[PDFKit]
    L --> B

    E --> M[(MongoDB)]
    M --> N[User]
    M --> O[Resume]
    M --> P[Resource]
    M --> Q[Session]
    M --> R[Streak]
    M --> S[Notes]
```

### Request Processing Flow

1. The user interacts with the React frontend.
2. Axios sends requests to the Express backend.
3. JWT middleware verifies authentication for protected routes.
4. The backend processes the request through the appropriate module.
5. MongoDB stores and retrieves application data.
6. AI-related modules communicate with the Gemini API.
7. PDFKit generates downloadable resume documents.
8. The backend returns the processed response to the frontend.

MongoDB handles application persistence, while Gemini provides external AI inference capabilities.

## 3. Core Modules and Implementation

### 3.1 User Authentication

ProReady implements user registration and login using JWT-based authentication.

**Implementation:**

- Users register with name, email, and password.
- Passwords are hashed using bcryptjs with 10 salt rounds.
- Login verifies the submitted password against the stored hash.
- Successful authentication generates a signed JWT.
- Tokens expire after one day.
- Protected routes validate the Bearer token.
- The authenticated user ID is attached to `req.user.id` for subsequent operations.

**Authentication Flow:**

```mermaid
flowchart TD
    A[User Registration / Login] --> B[Express Auth API]
    B --> C{Registration or Login?}
    C -->|Register| D[Hash Password with bcryptjs]
    D --> E[Save User in MongoDB]
    C -->|Login| F[Compare Password Hash]
    E --> G[Generate JWT]
    F --> H{Valid Credentials?}
    H -->|Yes| G
    H -->|No| I[Authentication Error]
    G --> J[Return JWT]
    J --> K[Protected API Request]
    K --> L[JWT Verification Middleware]
    L --> M[Attach User ID to Request]
```

### 3.2 AI-Assisted Resume Generation

The resume module generates resume content from structured candidate information.

**Workflow:**

1. Users enter personal details, education, skills, projects, experience, certifications, and achievements.
2. The frontend organizes comma-separated fields into structured arrays.
3. The profile data is sent to the backend.
4. The backend sends a prompt containing the structured information to Google Gemini.
5. Gemini generates resume content.
6. If AI generation fails, a template-based fallback generates basic resume content.
7. PDFKit creates an A4 PDF using the structured profile information.
8. Resume information and generated text are saved in MongoDB under the authenticated user.
9. The generated PDF buffer is returned as Base64 for frontend download.

**Resume Generation Flow:**

```mermaid
flowchart TD
    A[Candidate Profile Input] --> B[Structured Resume Data]
    B --> C[Express Backend]
    C --> D[Google Gemini API]
    D --> E{AI Generation Successful?}
    E -->|Yes| F[AI-Generated Resume Text]
    E -->|No| G[Template-Based Fallback]
    F --> H[Save Resume Data in MongoDB]
    G --> H
    B --> I[PDFKit]
    I --> J[A4 PDF Generation]
    J --> K[Base64 PDF Response]
    H --> L[Frontend]
    K --> L
```

**Important implementation detail:** AI-generated resume text and PDF generation follow separate processing paths. Gemini or the template fallback produces the resume text, whereas PDFKit creates the downloadable PDF from structured profile fields. Therefore, the wording in the generated text and PDF may differ.

### 3.3 Role-Oriented Learning Roadmap

The roadmap module generates personalized learning plans based on the user's target career role and preparation duration.

**Implementation:**

- Users select a target job role.
- Preparation duration can be selected between 4 and 24 weeks.
- The backend sends the role and duration to Gemini.
- Gemini generates a weekly learning plan.
- The response includes focus areas, topics, estimated study hours, and learning resources.
- A basic staged fallback plan is returned when AI generation fails or the response cannot be parsed.

**Current implementation note:** The generated roadmap is returned to the frontend but is not currently persisted. Although a `Roadmap` Mongoose model exists, the generation route does not write to that collection.

### 3.4 AI-Based Notes Summarization

The notes module helps users convert lengthy study material into concise revision content.

**Features:**

- Create notes with a title and original content.
- Generate AI-based summaries using Gemini.
- Extract important key points.
- Store original notes and generated summaries.
- Retrieve notes belonging to the authenticated user.
- Use a simple text fallback when AI generation fails.

This module helps organize study material and supports revision.

### 3.5 Learning Resource Management

The resource module allows users to organize their learning materials.

**Features:**

- Display predefined learning resources.
- Create custom learning resources.
- Categorize resources.
- Store resource URLs.
- Retrieve default resources along with the current user's custom resources.
- Restrict custom resource deletion to its owner.

Custom resources are associated with the user who created them.

### 3.6 Study Session Tracking and Learning Streaks

The study tracking module records preparation activities and helps users monitor consistency.

**Study Session Features:**

- Start a study session against a selected resource.
- Prevent a second active session for the same user.
- End an active session.
- Calculate session duration.
- Record problems solved, topics studied, and notes.
- Generate session analytics by date range and resource.
- Retrieve resource information using Mongoose `populate()`.

**Learning Streak Features:**

- Maintain overall learning streaks.
- Track longest streaks.
- Maintain resource-specific streak information.
- Record the last active date.
- Update learning activity when sessions end.

Resource-specific streaks are stored as an embedded array inside the user's Streak document.

## 4. Database Design

MongoDB with Mongoose is used to manage application data and user-specific information.

The application defines seven main models.

### 4.1 User Collection

Stores user account information and authentication details.

| Field | Description |
|---|---|
| `_id` | Unique user identifier |
| `name` | User's name |
| `email` | Unique email address |
| `password` | Hashed password |

### 4.2 Resume Collection

Stores structured resume information and generated content.

| Field | Description |
|---|---|
| `userId` | Reference to User |
| `personalInfo` | Personal information |
| `education` | Educational details |
| `skills` | Technical and professional skills |
| `projects` | Project information |
| `experience` | Experience details |
| `generatedResume` | Generated resume text |
| `pdfPath` | PDF-related field |

### 4.3 Resource Collection

Stores default and user-created learning resources.

| Field | Description |
|---|---|
| `name` | Resource name |
| `category` | Resource category |
| `url` | Resource link |
| `isCustom` | Identifies custom resources |
| `userId` | Creator's user reference |

### 4.4 Session Collection

Stores study-session information.

| Field | Description |
|---|---|
| `userId` | Reference to User |
| `resourceId` | Reference to Resource |
| `startTime` | Session start timestamp |
| `endTime` | Session end timestamp |
| `duration` | Calculated session duration |
| `activityDetails` | Study activity information |
| `isActive` | Active-session status |

### 4.5 Streak Collection

Stores overall and resource-specific learning streaks.

| Field | Description |
|---|---|
| `userId` | Reference to User |
| `currentStreak` | Current learning streak |
| `longestStreak` | Longest recorded streak |
| `lastActiveDate` | Latest activity date |
| `resourceStreaks` | Embedded resource-specific streak data |

### 4.6 Notes Collection

Stores original study notes and AI-generated summaries.

| Field | Description |
|---|---|
| `userId` | Reference to User |
| `title` | Note title |
| `originalContent` | Original study material |
| `summary` | AI-generated summary |
| `keyPoints` | Important extracted points |
| `tags` | Note categories |

### 4.7 Roadmap Collection

Defines the schema for learning roadmap persistence.

| Field | Description |
|---|---|
| `userId` | Reference to User |
| `targetRole` | Selected career role |
| `duration` | Preparation duration |
| `weeklyPlan` | Weekly learning plan |

**Note:** The Roadmap model is defined in the application, but the current roadmap generation workflow does not save generated roadmaps to MongoDB.

### 4.8 Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ RESUME : owns
    USER ||--o{ SESSION : records
    USER ||--o{ NOTES : writes
    USER ||--o{ RESOURCE : creates_custom
    USER ||--|| STREAK : has
    RESOURCE ||--o{ SESSION : used_for
    RESOURCE ||--o{ STREAK_RESOURCE : tracks
    USER ||--o{ ROADMAP : schema_only

    USER {
        ObjectId _id PK
        string name
        string email UK
        string password
    }

    RESUME {
        ObjectId _id PK
        ObjectId userId FK
        object personalInfo
        array education
        object skills
        array projects
        string generatedResume
    }

    RESOURCE {
        ObjectId _id PK
        string name
        string category
        boolean isCustom
        ObjectId userId FK
    }

    SESSION {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId resourceId FK
        datetime startTime
        datetime endTime
        number duration
        boolean isActive
    }

    STREAK {
        ObjectId _id PK
        ObjectId userId FK
        number currentStreak
        number longestStreak
        datetime lastActiveDate
    }

    NOTES {
        ObjectId _id PK
        ObjectId userId FK
        string title
        string originalContent
        string summary
    }

    ROADMAP {
        ObjectId _id PK
        ObjectId userId FK
        string targetRole
        number duration
        array weeklyPlan
    }
```

**Database design notes:**

- A user can maintain multiple resumes, study sessions, and notes.
- Each study session is associated with a user and a learning resource.
- A user has one Streak document.
- Resource-specific streak information is embedded inside the Streak document rather than stored in a separate collection.
- Custom resources are associated with their creator.
- The Roadmap relationship represents the defined schema; the current generation route does not persist roadmaps.

These are application-level MongoDB ObjectId references, not SQL-enforced foreign-key constraints.

## 5. API and Backend Modules

The backend organizes functionality into separate feature modules.

| Module | Responsibility |
|---|---|
| Authentication | Registration, login, and JWT verification |
| Resume | Resume creation and retrieval |
| AI Service | Gemini integration and fallback handling |
| Roadmap | Role-based learning plan generation |
| Notes | Note creation and AI summarization |
| Resources | Default and custom resource management |
| Sessions | Study session management and analytics |
| Streaks | Overall and resource-specific learning progress |
| PDF Generation | Structured resume PDF creation using PDFKit |

Protected operations use JWT authentication and user-scoped database queries where implemented.

## 6. Security and Data Protection

### Implemented Security Measures

- Password hashing using bcryptjs with 10 salt rounds.
- JWT-based authentication.
- One-day JWT expiration.
- Bearer-token verification middleware.
- User-scoped operations for resumes, sessions, notes, and custom resources.
- Unique email constraint in the User schema.

### Security Improvements

The following areas should be strengthened before production deployment:

- Configure a CORS origin allow-list instead of permissive CORS.
- Introduce API rate limiting.
- Apply consistent request validation and payload size restrictions.
- Use secure token storage and stronger session-management practices.
- Implement password recovery and stronger password policies.
- Add audit logging for sensitive operations.
- Keep MongoDB credentials, JWT secrets, and Gemini API keys in environment variables.
- Rotate credentials if they have previously been committed to source control.

## 7. Key Features and Real-World Applications

### Key Features

- Centralized career preparation workspace.
- AI-assisted resume content generation.
- Structured PDF resume generation.
- Role-based weekly learning roadmap generation.
- AI-powered study notes summarization.
- Learning resource management.
- Study session tracking.
- Overall and resource-specific learning streaks.
- User authentication and protected workflows.
- Basic AI fallback handling.

### Real-World Applications

ProReady can be used as a foundation for:

- Student career preparation platforms.
- University placement preparation portals.
- Role-specific learning and study planning.
- Personal resume management.
- Learning progress monitoring.
- Bootcamp and career-transition preparation programs.

The application combines career preparation and learning management workflows. It is not currently a validated ATS scoring engine or job-placement prediction system.

## 8. Limitations

- AI-generated content depends on Gemini availability, quota, prompt quality, and response parsing.
- Template-based fallback content provides basic output rather than personalized AI feedback.
- Generated resume text and PDF output may differ because they use separate generation paths.
- Generated roadmaps are not currently persisted in MongoDB.
- The Roadmap model exists but is not integrated into the current generation workflow.
- Multiple study sessions ending on the same calendar day may overcount `totalSessionDays` in the current streak implementation.
- Resource and session validation can be strengthened.
- No dedicated AI evaluation suite currently measures resume accuracy, ATS compatibility, or roadmap quality.
- The current authentication implementation does not provide a complete production session-management system.

## 9. Future Enhancements

- Persist, edit, and version generated learning roadmaps.
- Add job-description parsing and resume tailoring.
- Introduce structured AI response validation.
- Add human review before exporting AI-generated content.
- Implement privacy controls and consent for sharing profile data with external AI services.
- Develop placement-cell administration and institutional dashboards.
- Improve streak calculations with timezone-safe and idempotent daily updates.
- Add API rate limiting and comprehensive request validation.
- Introduce secure refresh-token and session-management workflows.
- Add automated tests for ownership validation, AI fallback behaviour, and PDF generation.
- Develop measurable AI evaluation for resume and roadmap quality.

## 10. Installation and Setup

### Prerequisites

- Node.js compatible with the frontend package requirement (Node 24.x is specified in the frontend configuration).
- MongoDB local instance or MongoDB Atlas.
- Google Gemini API key for live AI generation.
- npm.

### Backend Setup

```bash
git clone https://github.com/Lathika-Sri/ProReady-Project.git
cd ProReady-Project/backend
npm install
```

Create a `.env` file inside the backend directory:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
GEMINI_API_KEY=your_gemini_api_key
PORT=5000
NODE_ENV=development
```

Start the backend:

```bash
npm run dev
```

### Frontend Setup

Open another terminal:

```bash
cd ProReady-Project/frontend/frontend
npm install
npm start
```

Configure the frontend API base URL in its API utility if the backend is running at a different address.

**Security note:** Never commit `.env` files, API credentials, database passwords, or generated personal resume documents.

---

**Project Status:** Full-stack AI-assisted career preparation prototype featuring JWT authentication, MongoDB persistence, Gemini-powered content generation, PDF export, study-resource management, and learning progress tracking.
