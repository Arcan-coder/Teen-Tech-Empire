# TeenNova MVP Product Requirements

**Project:** TeenNova  
**Tagline:** *Where teenagers build the future.*

TeenNova is a global platform for teenagers (13–19) to **learn tech skills, earn money from digital services, collaborate on projects, and compete in innovation challenges**.

This MVP intentionally focuses on a small, launch-ready scope.

---

## 1) MVP Goal

Build a simple, functional product where teens can:

1. Create accounts
2. Learn skills through courses
3. Offer freelance services
4. Join tech challenges

---

## 2) In-Scope Features

### 2.1 Authentication System

#### Roles
- Teen User
- Admin

#### Functional Requirements
- User sign-up
- User login/logout
- Password reset via email token
- Email verification before full account activation
- JWT-based session auth

#### Validation Requirements
- Date of birth required
- Age must be between 13 and 19 years at registration
- Unique username and email
- Password securely hashed (bcrypt)

#### User Data Model
```txt
id
username
email
password_hash
date_of_birth
country
skills
bio
profile_picture
role
created_at
updated_at
email_verified_at
```

---

### 2.2 Teen Profile System

Each user has a public profile.

#### Profile Fields
- Profile picture
- Skills
- Portfolio (project links and descriptions)
- Bio
- Services offered
- Ratings (placeholder for future implementation)

#### Profile Page Must Show
- Username
- Skills
- Projects
- Services

---

### 2.3 Learning Platform (Courses)

#### Management
- Admin can create/edit/publish courses
- Teen users can browse and view published courses

#### Course Structure
```txt
Course
 ├ id
 ├ title
 ├ description
 ├ category
 ├ instructor
 ├ difficulty_level
 ├ is_published
 ├ created_at
 └ updated_at
```

#### Lesson Structure
```txt
Lesson
 ├ id
 ├ course_id
 ├ title
 ├ video_url
 ├ text_explanation
 ├ resources (JSON array or text)
 ├ sort_order
 └ created_at
```

#### Allowed Categories
- Coding
- AI
- Cybersecurity
- Game Development
- Digital Marketing

---

### 2.4 Freelance Marketplace

Teenagers can list and sell digital services.

#### Service Structure
```txt
Service
 ├ id
 ├ title
 ├ description
 ├ price
 ├ category
 ├ delivery_time_days
 ├ seller_id
 ├ is_active
 ├ created_at
 └ updated_at
```

#### Categories
- Video Editing
- Logo Design
- Website Development
- Coding Help
- Social Media Management

#### Marketplace Requirements
- Browse active services
- Search services by keyword/category
- View seller profile

---

### 2.5 Tech Challenges System

Weekly competitions with public listing and submission support.

#### Challenge Structure
```txt
Challenge
 ├ id
 ├ title
 ├ description
 ├ start_date
 ├ end_date
 ├ prize
 ├ category
 ├ is_active
 ├ created_at
 └ updated_at
```

#### Submission Structure
```txt
Submission
 ├ id
 ├ user_id
 ├ challenge_id
 ├ project_link
 ├ description
 ├ submitted_at
 └ status
```

#### Requirements
- List active and upcoming challenges
- Authenticated teens can submit entries
- One submission per user per challenge in MVP

---

## 3) Database Schema (MVP)

Required tables:

```txt
users
profiles
courses
lessons
services
challenges
submissions
```

Recommended supporting tables for production readiness:

```txt
course_enrollments
password_reset_tokens
email_verification_tokens
reports
```

---

## 4) Technology Stack

### Frontend
- React
- Next.js
- TailwindCSS

### Backend
- Node.js
- Express
- REST API

### Database
- PostgreSQL

### Authentication / Security
- JWT authentication
- bcrypt password hashing
- Email verification flow

---

## 5) Core Pages

### Public
- Home
- Explore Courses
- Explore Services
- Challenges
- Login
- Signup

### Authenticated Dashboard
```txt
Dashboard
 ├ My Profile
 ├ My Courses
 ├ My Services
 └ My Challenge Submissions
```

---

## 6) Home Page Layout

1. Hero section
2. Trending courses
3. Featured services
4. Active challenges
5. Join community CTA

---

## 7) API Design (MVP)

### Auth
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`
- `POST /api/auth/verify-email`

### Profiles
- `GET /api/profiles/:username`
- `PATCH /api/profiles/me`

### Courses
- `GET /api/courses`
- `GET /api/courses/:id`
- `POST /api/admin/courses` (admin)
- `PATCH /api/admin/courses/:id` (admin)

### Services
- `GET /api/services`
- `GET /api/services/:id`
- `POST /api/services`
- `PATCH /api/services/:id`
- `DELETE /api/services/:id`

### Challenges
- `GET /api/challenges`
- `GET /api/challenges/:id`
- `POST /api/challenges/:id/submissions`
- `GET /api/me/submissions`

---

## 8) Security & Trust Requirements

Because users are minors:

- Email verification required
- Age validation (13–19)
- Report user/content feature (MVP basic)
- Basic content moderation rules (admin review queue)
- Store minimal personal data
- Rate-limit auth endpoints

---

## 9) Success Metrics (First 3 Months)

Track:
- Registered users
- Course enrollments
- Services listed
- Challenge participation

Target:
```txt
1,000 users
100 services listed
10 courses
5 challenges
```

---

## 10) Proposed Project Structure

```txt
teennova/
│
├ frontend/
│  ├ pages/
│  ├ components/
│  ├ styles/
│
├ backend/
│  ├ routes/
│  ├ controllers/
│  ├ models/
│  ├ middleware/
│
└ database/
   └ schema.sql
```

---

## 11) Post-MVP Roadmap

### Phase 2
- Messaging system
- Payments
- Team collaboration
- AI project builder

### Phase 3
- Mobile app
- Startup incubator
- Teen venture capital network

---

## 12) Long-Term Vision

TeenNova aims to become the largest global youth innovation platform—similar in scale ambition to major creator/professional platforms, but focused entirely on teen creators and tech builders.
