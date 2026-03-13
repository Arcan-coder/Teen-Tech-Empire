# 🚀 TeenNova MVP Product Requirements

**Project:** TeenNova  
**Tagline:** *Where teenagers build the future.*

TeenNova is a global platform for teenagers (**13–19**) to learn tech skills, earn money from digital services, collaborate on projects, and compete in innovation challenges.

This MVP focuses on launching quickly with a small, practical scope.

---

## 🎯 MVP Goal

Build a simple but functional platform where teens can:

1. Create accounts
2. Learn skills (courses)
3. Offer freelance services
4. Join tech challenges

---

## 🧱 Core MVP Features

### 1) Authentication System

Users must be able to create and access accounts.

**User roles**
- Teen User
- Admin

**Required features**
- Sign up
- Login
- Logout
- Password reset
- Email verification

**User fields**
```text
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
```

### 2) Teen Profile System

Each user has a public profile.

**Profile features**
- Profile picture
- Skills
- Portfolio
- Bio
- Services offered
- Ratings (future)

**Profile page displays**
- Username
- Skills
- Projects
- Services

### 3) Learning Platform (Courses)

Admins upload courses. Teens browse and learn.

**Course structure**
```text
Course
 ├ Title
 ├ Description
 ├ Category
 ├ Instructor
 ├ Lessons
 └ Difficulty level
```

**Lesson structure**
```text
Lesson
 ├ Video URL
 ├ Text explanation
 └ Resources
```

**Initial course categories**
- Coding
- AI
- Cybersecurity
- Game Development
- Digital Marketing

### 4) Freelance Marketplace

Teenagers can sell digital services.

**Service listing structure**
```text
Service
 ├ Title
 ├ Description
 ├ Price
 ├ Category
 ├ Delivery time
 ├ Seller ID
```

**Initial categories**
- Video Editing
- Logo Design
- Website Development
- Coding Help
- Social Media Management

**Marketplace features**
- Browse services
- Search services
- View seller profile

### 5) Tech Challenges System

Weekly competitions with submissions.

**Challenge structure**
```text
Challenge
 ├ Title
 ├ Description
 ├ Start Date
 ├ End Date
 ├ Prize
 └ Category
```

**Submission structure**
```text
Submission
 ├ user_id
 ├ challenge_id
 ├ project_link
 ├ description
 └ submitted_at
```

**Example challenge types**
- Build a website
- AI chatbot challenge
- Startup pitch contest

---

## 🧠 Database Structure

MVP tables:

```text
users
profiles
courses
lessons
services
challenges
submissions
```

---

## 💻 Technology Stack

### Frontend
- React
- Next.js
- TailwindCSS

**Frontend requirements**
- Responsive design
- Dashboard UI
- Profile pages
- Course viewer
- Marketplace pages

### Backend
- Node.js
- Express API

**Backend responsibilities**
- Authentication
- Database management
- Course API
- Service listings
- Challenge submissions

### Database
- PostgreSQL

### Authentication
- JWT authentication
- Secure password hashing (bcrypt)

---

## 📱 Core Pages (MVP)

**Public pages**
- Home
- Explore Courses
- Explore Services
- Challenges
- Login
- Signup

**User dashboard sections**
```text
Dashboard
 ├ My Profile
 ├ My Courses
 ├ My Services
 ├ My Challenge Submissions
```

---

## 🎨 UI Structure

### Home Page Sections
1. Hero section
2. Trending courses
3. Featured services
4. Active challenges
5. Join community

---

## 🔐 Security Requirements

Because users are teenagers, include:
- Email verification
- Age validation (13–19)
- Report user feature
- Content moderation

---

## 📈 MVP Success Metrics

Track after launch:
- Number of registered users
- Course enrollments
- Services listed
- Challenge participation

**3-month target**
```text
1,000 users
100 services listed
10 courses
5 challenges
```

---

## 🚀 Future Features (Post-MVP)

### Phase 2
- Messaging system
- Payments
- Team collaboration
- AI project builder

### Phase 3
- Mobile app
- Startup incubator
- Teen venture capital

---

## 🧠 API Structure (Example)

```http
POST /api/auth/register
POST /api/auth/login

GET /api/courses
GET /api/courses/:id

GET /api/services
POST /api/services

GET /api/challenges
POST /api/challenges/submit
```

---

## 📊 Project Structure

```text
teennova/
│
├ frontend/
│ ├ pages/
│ ├ components/
│ ├ styles/
│
├ backend/
│ ├ routes/
│ ├ controllers/
│ ├ models/
│ ├ middleware/
│
└ database/
  └ schema.sql
```

---

## 👑 Long-Term Vision

TeenNova aims to become the world’s largest youth innovation platform—focused entirely on teen creators and tech builders.
