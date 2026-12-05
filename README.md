# JobPortel – Full-Stack Job Recruitment Platform 🚀

<p align="center">
  <b>A MERN Stack-Based Job Search, Recruitment and Application Management Platform</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.2-blue?logo=react" />
  <img src="https://img.shields.io/badge/Vite-Frontend-purple?logo=vite" />
  <img src="https://img.shields.io/badge/Node.js-Backend-green?logo=node.js" />
  <img src="https://img.shields.io/badge/Express.js-API-black?logo=express" />
  <img src="https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb" />
  <img src="https://img.shields.io/badge/Cloudinary-Media%20Storage-blue" />
</p>

JobPortel is a full-stack job recruitment web application developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js). The platform connects job seekers with recruiters by providing a centralized environment for discovering job opportunities, managing company information, posting vacancies, and handling job applications.

The application provides separate workflows for students/job seekers and recruiters. Job seekers can create accounts, manage their professional profiles, upload resumes, browse job opportunities, and apply for suitable positions. Recruiters can register companies, publish job openings, manage their job listings, view applicants, and update application statuses.

The project integrates JWT-based authentication, bcrypt password hashing, MongoDB database management, Cloudinary file storage, and REST API communication.

It demonstrates practical full-stack development concepts, including frontend-backend integration, authentication middleware, database relationships, file uploads, protected routes, and application lifecycle management.

🌐 **Live Demo:** [JobPortel Website](https://job-portel-one.vercel.app/)

📂 **GitHub Repository:** [PranayThombre/Job-Portel](https://github.com/PranayThombre/Job-Portel)

---

## 📖 Table of Contents

1. Project Overview
2. Problem Statement
3. Project Objectives
4. Key Features
5. System Architecture
6. Application Workflow
7. Technology Stack
8. User Modules
9. Backend API Structure
10. Project Directory Structure
11. Database Design
12. Installation and Setup
13. Environment Configuration
14. Running the Application
15. Testing and Verification
16. Security Implementation
17. Author


---

## 1. Project Overview

JobPortel is an online recruitment platform designed to simplify the job search and hiring process.

The application provides two primary user roles:

**Job Seeker (Student)**

Job seekers can create an account, maintain their professional profiles, upload resumes, browse available job opportunities, and apply for jobs.

**Recruiter**

Recruiters can create and manage company profiles, publish job vacancies, view applicants, and update application statuses.

The application uses React.js for the frontend, Node.js and Express.js for backend operations, and MongoDB for persistent data storage.

### Real-World Use Case

Consider a company looking to hire a software developer.

1. A recruiter registers on JobPortel.
2. The recruiter creates a company profile.
3. The recruiter publishes a software developer job opening.
4. The job information is stored in MongoDB.
5. Job seekers browse available opportunities.
6. A student selects a suitable job.
7. The student submits an application.
8. The application is stored in the database.
9. The recruiter views applicants for the job.
10. The recruiter updates the application status.

This workflow demonstrates how a recruitment platform manages users, companies, job listings, and applications through a full-stack web application.

---

## 2. Problem Statement

Traditional job search and recruitment processes often involve multiple disconnected platforms for job discovery, resume submission, candidate management, and recruitment tracking.

This can create difficulties for both job seekers and recruiters.

**Problems addressed by JobPortel:**

- Job seekers need a centralized platform to discover job opportunities.
- Candidates need a way to maintain professional profiles and upload resumes.
- Recruiters need a platform to publish job vacancies.
- Companies need to manage their recruitment information.
- Recruiters need to view applicants for specific job openings.
- Application statuses need to be managed throughout the recruitment process.

**Solution:**

JobPortel provides a centralized recruitment application that supports job discovery, profile management, company registration, job posting, job applications, and applicant status management.

---

## 3. Project Objectives 🎯

The main objectives of this project are:

1. Develop a full-stack recruitment platform using the MERN stack.
2. Implement student and recruiter registration and login.
3. Develop JWT-based authentication.
4. Implement password hashing using bcrypt.
5. Build REST APIs using Node.js and Express.js.
6. Store application data using MongoDB and Mongoose.
7. Implement company registration and management.
8. Develop job posting and job discovery functionality.
9. Implement job application workflows.
10. Allow recruiters to view job applicants.
11. Implement application status updates.
12. Integrate Cloudinary for profile and resume file storage.
13. Develop protected frontend routes.
14. Deploy the frontend application using Vercel.

---

## 4. Key Features ✨

### 4.1 User Authentication and Authorization

- Student registration.
- Recruiter registration.
- User login and logout.
- JWT-based authentication.
- Password hashing using bcryptjs.
- HTTP-only cookie-based token storage.
- Authentication middleware.
- Protected backend API routes.
- Protected frontend dashboard routes.

### 4.2 Job Seeker Module

Job seekers can:

- Register and log in.
- Create a professional profile.
- Update personal information.
- Add professional skills.
- Upload profile pictures.
- Upload resumes.
- Browse available job listings.
- View detailed job descriptions.
- Apply for available positions.
- View their submitted applications.
- Access profile information.

### 4.3 Recruiter Module

Recruiters can:

- Register and log in.
- Create company profiles.
- Update company information.
- Upload company-related images.
- Create job vacancies.
- View jobs created by themselves.
- Manage job information.
- View applicants for specific job openings.
- Update application statuses.

### 4.4 Company Management

The application provides company management functionality.

Features include:

- Company registration.
- Retrieving registered companies.
- Retrieving company details by ID.
- Updating company information.
- Company logo/media upload.

### 4.5 Job Management

Recruiters can publish job opportunities with information such as:

- Job title.
- Job description.
- Requirements.
- Salary.
- Location.
- Experience level.
- Job type.
- Number of positions.
- Associated company.

Job information is stored in MongoDB using Mongoose models.

### 4.6 Job Search and Discovery

The backend provides job listing functionality with keyword-based searching.

The search operation checks job titles and descriptions using MongoDB regular expressions.

Students can:

- Browse available jobs.
- Search jobs using keywords.
- Open individual job descriptions.
- View associated company information.

### 4.7 Job Application Management

Job seekers can submit applications for available jobs.

The backend:

1. Identifies the authenticated user.
2. Retrieves the selected job.
3. Checks whether the job exists.
4. Checks whether the user has already applied.
5. Creates a new application record.
6. Adds the application reference to the corresponding job.

### 4.8 Applicant Management

Recruiters can retrieve applicants associated with a specific job.

The application also supports updating application statuses, allowing recruiters to manage the recruitment workflow.

### 4.9 Cloudinary File Storage

Cloudinary is integrated for cloud-based file and image management.

The application uses:

- Multer for handling multipart file uploads.
- Data URI conversion for uploaded files.
- Cloudinary for storing uploaded media.
- Secure Cloudinary URLs for retrieving uploaded files.

---

## 5. System Architecture 🏗️

JobPortel follows a client-server architecture consisting of three primary layers.

### Architecture Diagram

```mermaid
flowchart TB
    U[Job Seekers and Recruiters]

    subgraph Frontend["Frontend - React.js and Vite"]
        UI[React Components]
        ROUTER[React Router]
        REDUX[Redux Toolkit]
        AXIOS[Axios API Requests]
    end

    subgraph Backend["Backend - Node.js and Express.js"]
        SERVER[Express Server]
        AUTH[JWT Authentication]
        USER[User Management]
        COMPANY[Company Management]
        JOB[Job Management]
        APP[Application Management]
        UPLOAD[Multer Upload Middleware]
    end

    DB[(MongoDB)]
    CLOUD[Cloudinary]

    U --> UI
    UI --> ROUTER
    UI --> REDUX
    UI --> AXIOS
    AXIOS --> SERVER

    SERVER --> AUTH
    SERVER --> USER
    SERVER --> COMPANY
    SERVER --> JOB
    SERVER --> APP
    SERVER --> UPLOAD

    USER --> DB
    COMPANY --> DB
    JOB --> DB
    APP --> DB

    UPLOAD --> CLOUD
```

### Architecture Explanation

**1. Frontend Layer**

The frontend is developed using React.js and Vite.

Responsibilities:

- Displaying application pages.
- Handling user interactions.
- Managing navigation.
- Maintaining application state.
- Sending API requests.
- Displaying job listings and application information.

React Router is used for navigation, while Redux Toolkit manages shared frontend state.

**2. Backend Layer**

The backend uses Node.js and Express.js.

Responsibilities:

- Processing HTTP requests.
- User authentication.
- Company management.
- Job creation and retrieval.
- Application management.
- File upload processing.
- Database communication.

**3. Database Layer**

MongoDB stores application information.

Mongoose provides schema definitions, models, and database operations.

**4. File Storage Layer**

Cloudinary is used to store uploaded profile images and resumes.

---

## 6. Application Workflow 🔄

### Job Seeker Workflow

```mermaid
flowchart TD
    A[Visit JobPortel] --> B[Register Account]
    B --> C[Select Student Role]
    C --> D[Login]
    D --> E[Create or Update Profile]
    E --> F[Upload Resume]
    F --> G[Browse Jobs]
    G --> H[View Job Description]
    H --> I[Apply for Job]
    I --> J[Application Saved in MongoDB]
    J --> K[View Applied Jobs]
```

### Recruiter Workflow

```mermaid
flowchart TD
    A[Visit JobPortel] --> B[Register Account]
    B --> C[Select Recruiter Role]
    C --> D[Login]
    D --> E[Create Company]
    E --> F[Publish Job]
    F --> G[Job Saved in MongoDB]
    G --> H[View Posted Jobs]
    H --> I[View Applicants]
    I --> J[Update Application Status]
```

### Job Application Workflow

```mermaid
sequenceDiagram
    participant Student
    participant Frontend
    participant Backend
    participant MongoDB

    Student->>Frontend: Select and Apply for Job
    Frontend->>Backend: Send Application Request
    Backend->>Backend: Validate JWT Cookie
    Backend->>MongoDB: Find Selected Job
    MongoDB-->>Backend: Job Details
    Backend->>MongoDB: Check Existing Application
    MongoDB-->>Backend: Application Check
    Backend->>MongoDB: Create Application
    Backend->>MongoDB: Update Job Application Reference
    Backend-->>Frontend: Application Success
    Frontend-->>Student: Display Confirmation
```

---

## 7. Technology Stack 🛠️

| Category | Technology | Purpose |
|---|---|---|
| Frontend | React.js 18 | User interface development |
| Frontend Tooling | Vite 5 | Development server and build tooling |
| Styling | Tailwind CSS | UI styling |
| Routing | React Router DOM | Client-side navigation |
| State Management | Redux Toolkit | Global application state |
| State Persistence | Redux Persist | Persisting selected frontend state |
| HTTP Client | Axios | Frontend-backend communication |
| Animations | Framer Motion | UI animations |
| Backend | Node.js | JavaScript runtime |
| Backend Framework | Express.js 5 | REST API development |
| Database | MongoDB | Data storage |
| ODM | Mongoose | MongoDB schema and model management |
| Authentication | JSON Web Token | Token-based authentication |
| Password Security | bcryptjs | Password hashing |
| File Upload | Multer | Handling file uploads |
| Cloud Storage | Cloudinary | Image and resume storage |
| Middleware | Cookie Parser | Reading authentication cookies |
| Cross-Origin | CORS | Frontend-backend communication |
| Environment | dotenv | Environment variable management |
| Icons | Lucide React | Interface icons |

---

## 8. User Modules

### 8.1 Student / Job Seeker Module

The student module is designed for candidates searching for employment opportunities.

Main functionality:

- Student registration.
- Student login.
- Profile management.
- Resume upload.
- Skills management.
- Job browsing.
- Job details.
- Job application.
- Applied job history.

### 8.2 Recruiter Module

The recruiter module supports company and recruitment operations.

Main functionality:

- Recruiter registration.
- Recruiter login.
- Company registration.
- Company management.
- Job creation.
- Job listing management.
- Applicant retrieval.
- Application status management.

### User Role Comparison

| Functionality | Student | Recruiter |
|---|---|---|
| Register and login | Yes | Yes |
| Manage profile | Yes | Yes |
| Upload resume | Yes | Not the primary workflow |
| Browse jobs | Yes | Available through job listing pages |
| Apply for jobs | Yes | No |
| Create company | No | Yes |
| Post jobs | No | Yes |
| View applicants | No | Yes |
| Update application status | No | Yes |

---

## 9. Backend API Structure

The backend exposes REST APIs using Express.js.

**Base URL:**

```text
http://localhost:4000/api/v1
```

### 9.1 User APIs

Base path:

```text
/api/v1/user
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /register | Register a student or recruiter |
| POST | /login | Authenticate a user |
| GET | /logout | Log out the authenticated user |
| POST | /profile/update | Update profile and upload resume |

### 9.2 Company APIs

Base path:

```text
/api/v1/company
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /register | Register a company |
| GET | /get | Retrieve registered companies |
| GET | /get/:id | Retrieve company details |
| PUT | /update/:id | Update company information |

### 9.3 Job APIs

Base path:

```text
/api/v1/job
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /post | Create a job |
| GET | /all | Retrieve and search jobs |
| GET | /admin | Retrieve jobs created by authenticated user |
| GET | /:id | Retrieve job details by ID |

### 9.4 Application APIs

Base path:

```text
/api/v1/application
```

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /apply/:id | Apply for a specific job |
| GET | /get | Retrieve applications of authenticated user |
| GET | /:id/applicants | Retrieve applicants for a job |
| PUT | /status/:id | Update application status |

**Important:** Protected endpoints require a valid authentication cookie. The exact authorization checks should be reviewed in the backend middleware and controllers before describing an endpoint as recruiter-only or student-only.

---

## 10. Project Directory Structure 📂

The repository separates the frontend and backend applications.

```text
Job-Portel/
│
├── Backend/
│   │
│   ├── auth/
│   │   └── isAuthenticated.js
│   │
│   ├── db/
│   │   └── connection.js
│   │
│   ├── middleware/
│   │   └── multer.js
│   │
│   ├── models/
│   │   ├── usermodel.js
│   │   ├── jobmodel.js
│   │   ├── companymodel.js
│   │   └── applicationmodel.js
│   │
│   ├── controllers/
│   │   ├── user.js
│   │   ├── jobcontroller.js
│   │   ├── companycontroller.js
│   │   └── applicationcontroller.js
│   │
│   ├── route/
│   │   ├── userroute.js
│   │   ├── companyroute.js
│   │   ├── jobroute.js
│   │   └── applicationroute.js
│   │
│   ├── utils/
│   │   ├── cloudinary.js
│   │   └── datauri.js
│   │
│   ├── index.js
│   └── package.json
│
├── Frontend/
│   │
│   └── Job_Protel/
│       │
│       ├── public/
│       │
│       ├── src/
│       │   ├── Components/
│       │   │   ├── auth/
│       │   │   ├── admin/
│       │   │   ├── Home.jsx
│       │   │   ├── Jobs.jsx
│       │   │   ├── JobDescription.jsx
│       │   │   ├── Profile.jsx
│       │   │   ├── Companies.jsx
│       │   │   ├── CompanySetup.jsx
│       │   │   ├── CompanyCreate.jsx
│       │   │   ├── Browse.jsx
│       │   │   └── PostedJobs.jsx
│       │   │
│       │   ├── App.jsx
│       │   ├── App.css
│       │   └── main.jsx
│       │
│       ├── package.json
│       ├── vite.config.js
│       └── tailwind.config.js
│
└── README.md
```

*Directory structure is a documentation overview of the main modules; check the repository for the complete current file listing.*

### Important Backend Files

| File | Responsibility |
|---|---|
| Backend/index.js | Initializes Express server and registers routes |
| Backend/db/connection.js | Connects application to MongoDB |
| Backend/auth/isAuthenticated.js | Verifies JWT authentication |
| Backend/controllers/user.js | User registration, login and profile updates |
| Backend/controllers/jobcontroller.js | Job creation, retrieval and search |
| Backend/controllers/companycontroller.js | Company management operations |
| Backend/controllers/applicationcontroller.js | Job application and applicant management |
| Backend/models/usermodel.js | User database schema |
| Backend/models/jobmodel.js | Job database schema |
| Backend/utils/cloudinary.js | Cloudinary configuration |
| Backend/middleware/multer.js | File upload middleware |

### Important Frontend Files

| File | Responsibility |
|---|---|
| src/App.jsx | Application routing |
| src/Components/Home.jsx | Homepage |
| src/Components/Jobs.jsx | Job listing interface |
| src/Components/JobDescription.jsx | Job details interface |
| src/Components/Profile.jsx | User profile |
| src/Components/PostedJobs.jsx | Posted jobs interface |
| src/Components/Companies.jsx | Company listing |
| src/Components/CompanyCreate.jsx | Company creation |
| src/Components/CompanySetup.jsx | Company information management |
| src/Components/Browse.jsx | Job browsing |
| src/Components/admin/CreateJobs.jsx | Job creation interface |
| src/Components/admin/Applicants.jsx | Applicant management interface |
| src/Components/admin/ProtectedRoute.jsx | Protected frontend routes |

---

## 11. Database Design 🗄️

MongoDB is used to store user, company, job, and application information.

Mongoose provides schema definitions and database interaction.

### 11.1 User Model

The User model stores:

- Full name.
- Email.
- Phone number.
- Password hash.
- User role.
- Profile information.
- Profile picture.
- Resume URL.
- Skills.
- Company reference.

The application supports two roles:

- student
- recruiter

### 11.2 Company Model

The Company model stores company-related information and is referenced by job listings and recruiter profiles.

### 11.3 Job Model

The Job model stores:

- Job title.
- Description.
- Requirements.
- Salary.
- Location.
- Experience level.
- Job type.
- Number of positions.
- Company reference.
- Created-by user reference.
- Application references.

### 11.4 Application Model

The Application model maintains the relationship between:

- Job seeker.
- Job listing.
- Application status.

It allows recruiters to retrieve applicants associated with individual job listings.

### Database Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ JOB : creates
    USER ||--o{ APPLICATION : submits
    USER }o--o| COMPANY : associated_with
    COMPANY ||--o{ JOB : publishes
    JOB ||--o{ APPLICATION : receives

    USER {
        ObjectId _id
        string fullname
        string email
        string password
        string role
        string phoneNumber
    }

    COMPANY {
        ObjectId _id
        string name
    }

    JOB {
        ObjectId _id
        string title
        string description
        number salary
        string location
        string jobType
    }

    APPLICATION {
        ObjectId _id
        ObjectId applicant
        ObjectId job
        string status
    }
```

---

## 12. Installation and Setup ⚡

Follow these steps to run JobPortel locally.

### Prerequisites

Install the following:

- Node.js.
- npm.
- Git.
- MongoDB Atlas account or local MongoDB.
- Cloudinary account.

Verify Node.js:

```bash
node --version
npm --version
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/PranayThombre/Job-Portel.git

cd Job-Portel
```

### Step 2: Backend Setup

Navigate to the backend:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `Backend` directory.

Configure the environment variables:

```env
PORT=4000

MONGO_URL=your_mongodb_connection_string

SECRET_KEY=your_jwt_secret_key

CLOUD_NAME=your_cloudinary_cloud_name

API_KEY=your_cloudinary_api_key

API_SECRET=your_cloudinary_api_secret
```

Start the backend development server:

```bash
npm run dev
```

The backend runs on:

```text
http://localhost:4000
```

### Step 3: Frontend Setup

Open a new terminal.

Navigate to the frontend directory:

```bash
cd Frontend/Job_Protel
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

The frontend normally runs on:

```text
http://localhost:5173
```

### Step 4: Open the Application

Open your browser:

```text
http://localhost:5173
```

You can now test the student and recruiter workflows.

---

## 13. Environment Configuration 🔧

The backend uses environment variables to manage sensitive application settings.

| Variable | Purpose |
|---|---|
| PORT | Backend server port |
| MONGO_URL | MongoDB connection string |
| SECRET_KEY | JWT signing and verification secret |
| CLOUD_NAME | Cloudinary cloud name |
| API_KEY | Cloudinary API key |
| API_SECRET | Cloudinary API secret |

**Security Best Practices:**

- Never upload `.env` files to GitHub.
- Never expose database credentials.
- Use strong JWT secrets.
- Keep Cloudinary credentials private.
- Use HTTPS in production.
- Configure allowed CORS origins carefully.
- Use test accounts when demonstrating application workflows.

The frontend and backend CORS configuration must allow the actual frontend origin. The current backend configuration includes localhost port 5173 and the deployed Vercel frontend origin.

---

## 14. Running and Verifying the Application 🧪

### Backend Verification

Open:

```text
http://localhost:4000/
```

Expected response:

```json
{
  "success": true,
  "message": "Backend is running"
}
```

### Frontend Verification

Open:

```text
http://localhost:5173/
```

Verify that the homepage loads correctly.

### Testing Checklist

| Test Case | Expected Result |
|---|---|
| Open homepage | Homepage loads |
| Student registration | Account is created |
| Recruiter registration | Recruiter account is created |
| Login | User is authenticated |
| Invalid login | Authentication is rejected |
| Profile update | Profile information is updated |
| Resume upload | Resume is uploaded to Cloudinary |
| Company registration | Company information is saved |
| Job creation | Job is stored in MongoDB |
| Browse jobs | Available jobs are displayed |
| Search jobs | Matching job listings are returned |
| Job details | Selected job information is displayed |
| Apply for job | Application is created |
| Duplicate application | Duplicate application is rejected |
| View applications | User's applications are retrieved |
| View applicants | Applicants are displayed |
| Update status | Application status is updated |
| Logout | Authentication cookie is cleared |

---

## 15. Security Implementation 🔐

The application implements several security mechanisms.

### JWT Authentication

JSON Web Tokens are used to authenticate users.

After successful login:

1. The backend creates a JWT.
2. The JWT contains the authenticated user ID.
3. The token is stored in an HTTP-only cookie.
4. Protected API requests use the cookie.
5. Authentication middleware verifies the token.
6. The authenticated user ID is attached to the request.

### Password Hashing

bcryptjs is used to hash passwords before storing them in MongoDB.

This prevents plain-text password storage.

### HTTP-Only Cookies

The authentication cookie is configured with:

- `httpOnly: true`
- `secure: true`
- `sameSite: "none"`

These settings support cross-site cookie authentication over HTTPS.

### Protected Backend APIs

Authentication middleware checks the JWT before allowing access to protected routes.

### File Upload Handling

Multer processes uploaded files, and Cloudinary stores the resulting media.

### CORS Configuration

The Express backend allows requests from configured frontend origins and enables credentials for cookie-based authentication.

---

## 16. Challenges and Solutions 🛠️

The following technical areas are important challenges to understand and discuss during interviews.

### Challenge 1: Frontend and Backend Communication

**Problem:** The React application needs to communicate with the Express backend while maintaining correct API URLs and CORS settings.

**Solution:**

- Created REST APIs using Express.
- Integrated Axios for HTTP communication.
- Configured CORS for the frontend origins.
- Enabled credentials for cookie-based authentication.

### Challenge 2: Authentication and Protected Routes

**Problem:** Some backend APIs should only be accessible to authenticated users.

**Solution:**

- Implemented JWT authentication.
- Stored the token in an HTTP-only cookie.
- Created `isAuthenticated` middleware.
- Used protected frontend routes.

### Challenge 3: Resume and Profile Image Uploads

**Problem:** User-uploaded files need to be handled and stored separately from the application database.

**Solution:**

- Implemented Multer middleware.
- Converted uploaded files into Data URIs.
- Integrated Cloudinary.
- Stored the resulting secure URLs in MongoDB.

### Challenge 4: Managing Job Applications

**Problem:** A student should not submit multiple applications for the same job.

**Solution:**

- Retrieved the authenticated user ID.
- Checked whether the job existed.
- Checked for an existing application.
- Created the application only when no duplicate was found.
- Updated the job's application references.

### Challenge 5: Database Relationships

**Problem:** Users, companies, jobs, and applications are related entities.

**Solution:**

- Created separate Mongoose models.
- Used ObjectId references.
- Used population to retrieve related company, job, and applicant information.

### Challenge 6: Cross-Origin Authentication

**Problem:** The frontend and backend run on different origins, so authentication cookies require suitable CORS and cookie settings.

**Solution:**

- Enabled credentials in the Express CORS configuration.
- Used HTTP-only cookies.
- Configured allowed frontend origins.
- Used secure cookie settings for HTTPS deployment.


---


## 17. Author 👨‍💻

**Pranay Thombre**

Cloud & DevOps Learner | Full-Stack Development Enthusiast

- GitHub: [PranayThombre](https://github.com/PranayThombre)
- Project Repository: [JobPortel](https://github.com/PranayThombre/Job-Portel)
- Live Application: [JobPortel Website](https://job-portel-one.vercel.app/)

---

⭐ If you find this project useful, consider giving the repository a star!
