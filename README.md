# Job Finder — Intelligent Job Recruitment Platform

**Bachelor's Graduation Project — Tishreen University, Faculty of Informatics Engineering**
**Department of Software and Information Systems — Academic Year 2020–2021**
**Grade: 91/100**

**Authors:** Gibran Fahed & Daniel Fayez Qasem
**Supervisor:** Dr. Basel Hassan

---

## Overview

Job Finder is a full-stack job recruitment platform (web + mobile) that connects job seekers with employers. Unlike traditional job boards, it features an **AI-powered recommendation engine** that matches candidates to relevant job postings using NLP and cosine similarity, and a built-in **interview scheduling system** that automates the entire hiring workflow.

## Key Features

### For Job Seekers
- Browse and search jobs with advanced full-text search (search across job title, skills, and category in one box)
- Receive AI-powered job recommendations based on profile and preferences
- Apply to jobs with uploaded or profile-generated CV (PDF export)
- Book interview slots from a real-time dashboard
- Get email and push notifications for matching jobs and interview updates
- Manage multiple CVs, profile, education, work experience, skills, and languages

### For Companies
- Post job listings with required skills, salary range, location, and category
- Review applications (approve/reject/pending) with access to candidate CVs
- Schedule interviews with automated time slot management
- Real-time interview dashboard with calendar view
- Email notifications to accepted candidates with booking links

### For Administrators
- Approve or reject job postings before publication
- Monitor platform activity

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Laravel 8 (PHP), RESTful API (JSON:API format) |
| **Frontend** | Vue.js |
| **Mobile** | NativeScript-Vue (cross-platform) |
| **Database** | MySQL (with Full-Text Search indexes) |
| **AI/ML** | Python, scikit-learn (TF-IDF Vectorizer, Cosine Similarity) |
| **Auth** | Spatie-Permission (role-based access control) |
| **Development** | Test Driven Development (TDD), Composer, Artisan CLI |

## System Architecture

### Three-Tier Architecture
```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   Vue.js Web     │     │    Laravel 8     │     │     MySQL        │
│   NativeScript   │────▶│   REST API       │────▶│   Full-Text      │
│   Mobile App     │     │   (JSON:API)     │     │   Search         │
└──────────────────┘     └───────┬──────────┘     └──────────────────┘
                                 │
                         ┌───────▼──────────┐
                         │  Python ML       │
                         │  Recommender     │
                         │  (TF-IDF/Cosine) │
                         └──────────────────┘
```

### User Roles
- **Job Seeker** — search, apply, manage profile/CV, book interviews
- **Company** — post jobs, review applicants, schedule interviews
- **Admin** — approve/reject job postings

## AI Recommendation Engine

The recommendation system uses **NLP Content-Based Filtering** to match jobs with candidates:

1. **Text Preprocessing:**
   - Remove stop words (the, is, at, etc.)
   - Remove special characters
   - Lemmatization (studies → study, running → run)
   - Merge job title + category + required skills into corpus text

2. **Feature Extraction:**
   - TF-IDF Vectorization using `sklearn.feature_extraction.text.TfidfVectorizer`
   - Transforms text into numerical feature vectors

3. **Similarity Computation:**
   - Cosine similarity between user profile vector and job vectors
   - Higher cosine = better match (e.g., "Machine Learning Engineer" ↔ "Data Scientist" = high similarity)
   - Low cosine = poor match (e.g., "Data Scientist" ↔ "Bartender" = low similarity)

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

tfidf_vectorizer = TfidfVectorizer()
tfidf_jobid = tfidf_vectorizer.fit_transform(df_all['text'])

user_tfidf = tfidf_vectorizer.transform(user_q['text'])
cos_similarity = map(lambda x: cosine_similarity(user_tfidf, x), tfidf_jobid)
```

## Full-Text Search

MySQL full-text search with Boolean mode across multiple tables:

- **skills** table → matches required skills
- **categories** table → matches job category
- **jobs** table → matches job title

Results are combined using UNION, grouped by job, and ranked by total relevance score (TF-IDF based).

```php
// Combines matches from title, category, and skills
$matchedJobs = $jobsByJobTitle
    ->unionAll($jobsByCategoryName)
    ->unionAll($jobsBySkillName);

return DB::query()->fromSub($matchedJobs, 'subquery')
    ->groupBy(DB::raw($allColumns))
    ->selectRaw('sum(score) AS all_score')
    ->orderByDesc('all_score');
```

## Interview Scheduling System

Automated interview scheduling workflow:

1. Company sets interview **duration** and **break time** between interviews
2. Company selects available **days** on a calendar
3. Company sets **time slots** (start/end) for each day
4. System calculates maximum possible interviews per slot
5. System validates: available slots ≥ accepted applicants
6. Accepted candidates receive email with link to **real-time booking dashboard**
7. Candidates book preferred slot (real-time — booked slots are instantly disabled for others)
8. Company receives final schedule with candidate details and communication method (Skype, etc.)

## Screenshots

### Mobile App
- Job search with filters (location, salary, job type, category)
- Job application with CV upload
- Push notifications for matching jobs

### Web Platform
- Advanced search with full-text search across all fields
- Company dashboard for managing jobs, applications, and interviews
- CV generator with real-time preview and PDF export
- Interview scheduling calendar with time slot management
- Real-time interview booking dashboard

*(See full documentation with all screenshots in `docs/` folder)*

## UML Diagrams

The project documentation includes:
- **Use Case Diagram** — all actor interactions
- **Class Diagram** — entity relationships (User, JobSeeker, Company, Job, Interview, etc.)
- **Sequence Diagrams** — interview scheduling flow, job posting flow

## Documentation

- [English Translation (PDF)](docs/Graduation_Project_English.pdf) — full English translation of the project documentation
- [Original Documentation (Arabic PDF)](docs/التوثيق_النهائي_مشروع_التخرج.pdf) — original documentation with all diagrams, screenshots, and UML charts

## Project Structure

```
job-finder/
├── backend/          # Laravel 8 REST API
│   ├── app/
│   │   ├── Models/   # User, JobSeeker, Company, Job, Interview, etc.
│   │   ├── Http/     # Controllers, Resources (JSON:API)
│   │   └── ...
│   ├── tests/        # TDD test suite
│   └── ...
├── frontend/         # Vue.js web application
├── mobile/           # NativeScript-Vue mobile app
├── recommender/      # Python ML recommendation engine
└── docs/             # Project documentation
```

## Authors

- **Gibran Fahed** — Backend architecture, API design, AI recommendation engine, database design, interview scheduling system, system integration
- **Daniel Fayez Qasem** — Frontend development, mobile app, UI/UX design

## License

This project was developed as a graduation project at Tishreen University, Faculty of Informatics Engineering.
