# 🚀 TeenNova MVP Product Requirements

**Project:** TeenNova  
**Tagline:** *Where teenagers build the future.*

TeenNova is a **global platform for teenagers (13–19)** to **learn tech skills, earn money from digital services, collaborate on projects, and compete in innovation challenges**.

The MVP focuses on **4 core features only** to launch quickly.

---

## 🎯 MVP Goal

Build a **simple but functional platform** where teens can:

1. Create accounts
2. Learn skills (courses)
3. Offer freelance services
4. Join tech challenges

Everything else can be added later.

---

## 🧱 Core MVP Features

### 1) Authentication System

Users must create accounts.

#### User Roles

- Teen User
- Admin

#### Features

- Sign up
- Login
- Logout
- Password reset
- Email verification

#### Data Fields

**User**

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
```

---

### 2) Teen Profile System

Each user has a **public profile**.

#### Profile Features

- Profile picture
- Skills
- Portfolio
- Bio
- Services offered
- Ratings (future feature)

#### Profile Page Displays

- Username
- Skills
- Projects
- Services

---

### 3) Learning Platform (Courses)

Teens can learn tech skills.

#### MVP Course Content

Admin uploads courses.

```txt
Course
 ├ Title
 ├ Description
 ├ Category
 ├ Instructor
 ├ Lessons
 └ Difficulty level
```

#### Lesson Structure

```txt
Lesson
 ├ Video URL
 ├ Text explanation
 └ Resources
```

#### Course Categories

- Coding
- AI
- Cybersecurity
- Game Development
- Digital Marketing

Inspired by platforms like Coursera.

---

### 4) Freelance Marketplace

Teenagers can sell digital services.

Similar idea to Fiverr but for teens.

#### Service Listing

```txt
Service
 ├ Title
 ├ Description
 ├ Price
 ├ Category
 ├ Delivery time
 ├ Seller ID
```

#### Categories

- Video Editing
- Logo Design
- Website Development
- Coding Help
- Social Media Management

#### Marketplace Features

- Browse services
- Search services
- View seller profile

---

### 5) Tech Challenges System

Weekly competitions.

#### Example Challenges

- Build a website
- AI chatbot challenge
- Startup pitch contest

#### Challenge Structure

```txt
Challenge
 ├ Title
 ├ Description
 ├ Start Date
 ├ End Date
 ├ Prize
 └ Category
```

#### Submission System

```txt
Submission
 ├ user_id
 ├ challenge_id
 ├ project_link
 ├ description
 └ submitted_at
```

Inspired by platforms like Kaggle.

---

## 🧠 Database Structure

Tables:

```txt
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

Recommended:

- React
- Next.js
- TailwindCSS

Features:

- Responsive design
- Dashboard UI
- Profile pages
- Course viewer
- Marketplace pages

### Backend

Recommended:

- Node.js
- Express API

Features:

- Authentication
- Database management
- Course API
- Service listings
- Challenge submissions

### Database

Recommended:

- PostgreSQL

### Authentication

Use:

- JWT authentication
- Secure password hashing (bcrypt)

---

## 📱 Core Pages (MVP)

### Public Pages

- Home
- Explore Courses
- Explore Services
- Challenges
- Login
- Signup

### User Dashboard

After login:

```txt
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

Since users are teens:

- Email verification required
- Age validation (13–19)
- Report user feature
- Content moderation

---

## 📈 MVP Success Metrics

After launch measure:

- Number of registered users
- Course enrollments
- Services listed
- Challenge participation

Goal for first 3 months:

```txt
1,000 users
100 services listed
10 courses
5 challenges
```

---

## 🚀 Future Features (Post MVP)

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

## 🧠 API Structure

Example endpoints:

```txt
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

## 👑 Long-Term Vision

TeenNova could become the **largest youth innovation platform in the world**, similar in scale to companies like:

- YouTube
- TikTok
- LinkedIn

But focused entirely on **teen creators and tech builders**.
