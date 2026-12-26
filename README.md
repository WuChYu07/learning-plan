# Backend & Cloud Learning Plan

[繁體中文](README.zh-TW.md)

An 11-week plan (Dec 2026 – Feb 2027) toward backend / cloud engineering, with AI agents as everyday tools. About 24–33 hours a week.

## Daily routine (from January)

| Block | Time | What |
|---|---|---|
| Coding problems | 1 h | LeetCode (Python) and SQL: 20 minutes on my own first, then rewrite later |
| Interview prep | 1 h | Explain one project or topic out loud without notes |
| Komorebi / applications | 1 h | Evaluating word links, applying for jobs |
| Building skills | 1–2 h | Learn one chapter, then add it to a project the same day |

Each week ends with something I can show.

## Projects

- **Komorebi**: a Japanese learning app I built for my own study (FastAPI, React, Supabase, Gemini). It uses embeddings to find related words, but cannot tell "close in meaning" from "interchangeable". I am building a small evaluation set to measure this, then adding a second step that classifies each pair.
- **komorebi-links**: a small service I am writing myself. Given a word, it returns related words, the type of relation and how they differ (FastAPI, PostgreSQL, React, TypeScript, Docker).

## Progress

### Week 1 — Arrays and hashing
- [x] LeetCode 1, 217, 242, 49, 347
- [x] LeetCode 238, 36, 128
- [x] JavaScript: intro, core syntax, common patterns, async
- [x] Komorebi: vocabulary database schema design

### Week 2 — Two pointers, sliding window, testing
- [x] LeetCode 125, 167, 15, 3
- [ ] LeetCode 11, 121
- [x] SQL 1757, 584, 595, 175
- [ ] SQL 181, 183
- [x] pytest (assert, fixtures)

### Week 3 — Stack and binary search
- [ ] LeetCode 20, 155, 704 · SQL 182, 596
- [ ] FastAPI basics, path/query parameters, Pydantic, response models
- [ ] Komorebi architecture diagram

### Week 4 — FastAPI in depth
- [ ] LeetCode 739, 150, 74, 875, 153, 206, 21, 141, 19, 143 · SQL 570, 176, 184
- [ ] Error handling, dependency injection, SQLAlchemy, JWT, API tests (parametrize, mock)
- [ ] **Result:** a CRUD service with login and tests

### Week 5 — AI integration and evaluation
- [ ] LeetCode 56, 57, 226, 104, 100, 572, 102 · SQL 1141, 178, 180
- [ ] Project structure, AI API integration, agent basics, async
- [ ] **Result:** an LLM classifies how two words relate, measured against labelled pairs

### Week 6 — React
- [ ] LeetCode 98, 230, 200, 53, 70 · SQL 197, 1378, 626
- [ ] Closures; React state, effects, routing; CORS
- [ ] **Result:** a page for browsing words and their links

### Week 7 — Google × Kaggle AI evaluation course
- [ ] Timed problems, mock interviews
- [ ] **Result:** one reusable agent skill

### Week 8 — TypeScript
- [ ] LeetCode 424, 567, 435, 198, 322 · SQL 185
- [ ] TypeScript basics, generics, use with React; React performance
- [ ] **Result:** the front end in TypeScript and a short demo video

### Week 9 — CI, Docker, AWS
- [ ] GitHub Actions, Docker, Docker Compose
- [ ] IAM, budget alerts, S3, EC2, RDS
- [ ] **Result:** a container deployed on AWS

### Week 10 — Node.js and serverless
- [ ] Node.js basics, Express
- [ ] AWS Lambda, API Gateway, CloudWatch
- [ ] **Result:** one serverless endpoint

### Week 11 — Wrap up
- [ ] Cloud Practitioner (CLF-C02) topics
- [ ] **Result:** a project README with trade-offs and limits
