# MongoDB Architecture & Full-Stack Implementation Guide

**FSD-23 · Course Enrollment Management System**

> **Assignment ID:** FSD-23 | **Duration:** 3 hours | **User roles:** `STUDENT`, `INSTRUCTOR`  
> **Critical business rule:** Reject every enrollment attempt made after the course start date.

## 1. What You Will Be Working On

1. **Accounts and access.** Both roles can register and log in. Express verifies the JWT on protected requests, and React limits each dashboard to the matching role.
2. **Course management.** An instructor creates courses with start dates, edits their course details, and sees who enrolled.
3. **Student enrollment.** A student browses open courses, enrolls, and checks the result under My Enrollments.
4. **Persistence.** MongoDB stores the accounts, courses, and rosters. The dashboards read course lists and enrollment status through the API.
5. **Submission.** The GitHub repository includes both apps, a clear commit history, and a root `README.md` with the live frontend and backend links.

## 2. Recommended Tech Stack & Project Structure

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| Database | MongoDB locally and MongoDB Atlas for deployment | Persist users, courses, and enrollments |
| Backend | Node.js, Express, Mongoose | HTTP routes, models, and database queries |
| Authentication | `jsonwebtoken`, `bcryptjs` | Signed JWTs and password hashing |
| Frontend | React, Vite, React Router | Auth pages and role-based dashboards |

```text
course-enrollment-system/
├── doc/mongodb.md
├── backend/
│   ├── config/db.js
│   ├── models/                  # User.js, Course.js
│   ├── middleware/              # JWT authentication and role checks
│   ├── routes/                  # Auth, courses, enrollment queries
│   ├── controllers/             # Course management and enrollment
│   └── server.js
├── frontend/
│   └── src/                     # Auth, API client, dashboards
├── .gitignore
└── README.md
```

`backend/config/db.js` connects to MongoDB before Express starts listening. The backend reads `MONGODB_URI`, `JWT_SECRET`, `CLIENT_URL`, and `PORT` from its environment. The React app reads its backend URL from `VITE_API_URL`. Keep local `.env` files out of Git.

<div class="page-break" style="break-before: page; page-break-before: always;"></div>

## 3. MongoDB Database & Schema Design

### Collection 1 · `users`

Both roles share the `users` collection. Mongoose records when each account is created and updated.

| Field | MongoDB type | Constraints and use |
| :--- | :--- | :--- |
| `_id` | ObjectId | Generated user identifier |
| `name` | String | Required, trimmed display name |
| `email` | String | Required, trimmed, lowercase, unique |
| `passwordHash` | String | Required, excluded from ordinary queries |
| `role` | String | Required enum with `STUDENT` and `INSTRUCTOR` |

Hash the password with bcrypt during registration and select the hash only when checking a login. Create a unique index on `{ email: 1 }` before opening registration. If the email is already in use, return `409 Conflict`.

### Collection 2 · `courses`

For a class-sized roster, store the students in the course document's `enrollments` array. MongoDB can then check the deadline and add the student in one write. [MongoDB guidance on atomic data models](https://www.mongodb.com/docs/manual/tutorial/model-data-for-atomic-operations/)

| Field | MongoDB type | Constraints and use |
| :--- | :--- | :--- |
| `_id` | ObjectId | Generated course identifier |
| `title`, `description` | String | Required title and optional description |
| `instructorId` | ObjectId | Required reference to the creating instructor |
| `startDate` | Date | Required, stored at midnight UTC for the selected day |
| `enrollmentClosesAt` | Date | Required, computed as the following midnight UTC |
| `enrollments` | Array | Defaults to `[]`. Holds student references and status |
| `createdAt`, `updatedAt` | Date | Mongoose timestamps |

Each enrollment stores a `studentId` reference to `users`, the time of enrollment in `enrolledAt`, and the status `ENROLLED`.

### Indexes & Query Patterns

```js
courseSchema.index({ instructorId: 1, startDate: 1 });
courseSchema.index({ "enrollments.studentId": 1, startDate: 1 });
```

- **Instructor course list.** Filter by `instructorId` and sort by `startDate`.
- **My Enrollments.** Find courses by the signed-in student's ID and return their entry from each course.
- **Available Courses.** Filter by the cutoff and return course summaries. The roster is available through the instructor endpoint.

<div class="page-break" style="break-before: page; page-break-before: always;"></div>

## 4. Critical Business Rule & Enrollment Write

Enrollment stays open through the course start date. With dates handled in UTC, a course starting on **10 December 2026** closes at **00:00 UTC on 11 December**.

| Database time (UTC) | Expected result for a new enrollment |
| :--- | :--- |
| `2026-12-09T12:00:00.000Z` | Accept |
| `2026-12-10T23:59:59.999Z` | Accept |
| `2026-12-11T00:00:00.000Z` | Reject |

Accept a real calendar date in `YYYY-MM-DD` format and calculate both BSON dates on the server. When the instructor changes the start date, save the new date and cutoff together. Display the dates in UTC so the browser and the API show the same day.

### Atomic MongoDB Update

After checking the JWT and student role, cast the course ID to an ObjectId and use the authenticated account's ObjectId as `studentId`. The update matches only while MongoDB's clock is before the cutoff and the student is absent from the roster. [MongoDB write atomicity](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/) · [MongoDB system variables](https://www.mongodb.com/docs/manual/reference/aggregation-variables/)

```js
const result = await Course.collection.updateOne(
  {
    _id: courseId,
    "enrollments.studentId": { $ne: studentId },
    $expr: { $lt: ["$$NOW", "$enrollmentClosesAt"] }
  },
  [{
    $set: {
      enrollments: {
        $concatArrays: ["$enrollments", [{
          studentId, enrolledAt: "$$NOW", status: "ENROLLED"
        }]]
      },
      updatedAt: "$$NOW"
    }
  }]
);
```

- **Student added.** If `modifiedCount` is 1, return `201 Created` with the course ID and `ENROLLED` status.
- **Update rejected.** Return `404 Not Found` if the course is missing. For an existing course, return `409 Conflict` with `ALREADY_ENROLLED` if the student is on the roster or `ENROLLMENT_CLOSED` if the deadline has passed.
- **Two requests from the same student.** Once the first write adds the student ID, the second request fails the filter.

<div class="page-break" style="break-before: page; page-break-before: always;"></div>

## 5. Authentication & Role-Based Access Control

Login returns a signed JWT with an expiry and the account ID in `sub`. Protected routes verify it and load the account before checking its role. Use that account ID when creating a course, checking ownership, or enrolling a student.

| Permission | `STUDENT` | `INSTRUCTOR` |
| :--- | :---: | :---: |
| Register, log in, load own profile | Yes | Yes |
| Browse available courses | Yes | No |
| Enroll and view own enrollment status | Yes | No |
| Create, list, and edit owned courses | No | Yes |
| View roster for an owned course | No | Yes |

When an instructor opens a course or edits it, filter by both `_id` and `instructorId`. Use `401` for missing or invalid authentication, `403` for the wrong role, `404` when the instructor has no matching course, and `400` for an invalid ID or course input.

## 6. REST API & MongoDB Operations

| Endpoint | Access | Database operation and result |
| :--- | :--- | :--- |
| `POST /api/auth/register` | Public | Create user with hashed password |
| `POST /api/auth/login` | Public | Look up email, verify password, issue JWT |
| `GET /api/auth/me` | Both roles | Return authenticated profile |
| `GET /api/courses` | Student | Find courses still open and return course summaries |
| `POST /api/courses` | Instructor | Insert a course with the authenticated owner and derived cutoff |
| `GET /api/instructor/courses` | Instructor | List courses owned by this instructor |
| `PATCH /api/courses/:id` | Instructor | Update allowed fields on an owned course |
| `GET /api/courses/:id/enrollments` | Instructor | Read the owned roster and select student names and emails |
| `POST /api/courses/:id/enroll` | Student | Run the guarded write in Section 4 |
| `GET /api/enrollments/me` | Student | Return each enrolled course and the caller's status |

## 7. Frontend Integration Points

- **Login and registration.** The registration form takes a name, email, password, and role. After login, send the bearer token with protected requests and open the dashboard for that role.
- **Student dashboard.** Show Available Courses and My Enrollments. Refresh the status after a successful enrollment. If it fails, tell the student whether the course closed or they already enrolled.
- **Instructor dashboard.** Show the instructor's courses, a form for creating or editing them, and a roster view. Refresh the list after saving a course.

<div class="page-break" style="break-before: page; page-break-before: always;"></div>

## 8. MongoDB Atlas & Live Deployment

1. Create the application database in MongoDB Atlas. Give the backend a database user scoped to that database and allow the host through Atlas network access.
2. Store `MONGODB_URI` and `JWT_SECRET` in the backend host's environment. Deploy Express and check that it connects and creates the indexes.
3. Configure `CLIENT_URL` with the live frontend origin and build React with the live API origin in `VITE_API_URL`.
4. Create a course as an instructor, enroll as a student, then restart the backend. Confirm the course, roster, and enrollment status still load.

## 9. Verification & Evaluation Checklist

- **Login.** Both roles can register and log in. A request to a protected endpoint without a valid token returns `401`.
- **Permissions.** A student receives `403` for course creation and roster access. An instructor receives `403` for student enrollment. A second instructor receives `404` when requesting the first instructor's roster.
- **Deadline.** Enrollment succeeds before and on the start date. At the cutoff, the API rejects the request and leaves the roster unchanged.
- **Duplicate request.** Two requests sent at the same time for the same student and course leave one enrollment in MongoDB.
- **Dashboard and persistence.** After a backend restart, the student still sees their own status and the instructor still sees that student on the roster.

The evaluation focuses on **date validation, role permissions, and a working flow from the dashboard to MongoDB**.

## 10. Suggested 3-Hour Execution Plan & Submission

| Time | Work |
| :--- | :--- |
| 0:00–0:30 | Initialize the repo and connect MongoDB |
| 0:30–1:05 | Define models and implement registration, login, and role checks |
| 1:05–1:50 | Build course routes and the atomic enrollment write |
| 1:50–2:30 | Connect both dashboard flows and verify the deadline cases |
| 2:30–3:00 | Deploy both apps, run the live checks, and finish the README |

**Required root `README.md`.** Include the project overview, tech stack, role permissions, API endpoints, MongoDB collections, local setup steps, and both live deployment links.
