## Online Course Platform (Node.js + Express + MongoDB + JWT)

### Run
1) Copy `env.example` to `.env` and adjust.
2) `npm install`
3) `npm run dev` or `npm start`
4) Visit `http://localhost:5000/`

### API (Base: /api)
- Auth: `POST /auth/register`, `POST /auth/login`, `GET /auth/me`
- Courses: `GET /courses`, `GET /courses/:id`, `GET /courses/:id/content`, `POST /courses`, `PATCH /courses/:id`, `DELETE /courses/:id`
- Enroll: `POST /enroll/:courseId`, `GET /enroll/me`, `GET /enroll/course/:courseId/students`


