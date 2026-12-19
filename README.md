# Hi, I'm Mahadev Jangid

**Java Backend & Full-Stack Developer** · Spring Boot · React · PostgreSQL · GenAI

MCA student at NMIET, Pune (expected 2028). I build full-stack apps end to end: REST APIs, authentication and data modelling in Spring Boot and PostgreSQL, interfaces in React, and LLM features with the Google Gemini API.

[LinkedIn](https://www.linkedin.com/in/mahadev-jangid) · [Email](mailto:Mahadevjangid21@gmail.com) · [PrepMate live demo](https://prepmate-snowy.vercel.app/)

> **Open to** full-time developer roles and paid internships (Pune or remote).

---

## Featured project: PrepMate

An AI-assisted interview preparation platform for software engineers. Users generate personalised study roadmaps, run mock interviews with scored feedback, and get an ATS audit of their resume.

[**Live demo**](https://prepmate-snowy.vercel.app/) · [Source code](https://github.com/Mahadevj21/Prepmate)

<!-- Add a screenshot or short GIF here, e.g. ![PrepMate dashboard](docs/images/prepmate-dashboard.png) -->

*The demo runs on free-tier hosting, so the first load can take 30 to 60 seconds while the services wake up.*

**What I built**

- **Resume audit:** PDF upload, text extraction with Apache PDFBox, then Gemini feedback on ATS compatibility, action verbs, layout and keywords.
- **Resilient AI layer:** a single `GenAiService` handles every Gemini call. It retries with exponential backoff, rotates to a backup key on quota errors, and caches responses for 60 minutes to cut repeat calls.
- **Auth:** stateless JWT with small tokens. Roles are looked up from the database on each request, so permission changes apply immediately.
- **Deployment:** React on Vercel, Spring Boot on Render, PostgreSQL on Supabase through its transaction pooler (needed for Render's IPv4-only network).

```mermaid
flowchart LR
  A["React 19 + Vite (Vercel)"] -->|REST + JWT| B["Spring Boot 3 API (Render)"]
  B --> C[("PostgreSQL (Supabase)")]
  B --> D["GenAiService: retries, key rotation, 60 min cache"]
  D --> E["Google Gemini API"]
  B --> F["Apache PDFBox: resume text extraction"]
```

**Stack:** Java 17 · Spring Boot 3 · Spring Security · Spring Data JPA · JJWT · PostgreSQL · React 19 · Vite · Tailwind CSS 4 · Gemini API · Apache PDFBox

---

## More projects

### PropManage: role-based real estate platform
Three roles (buyer, seller, admin) with an admin approval step before listings go public. Purchases use a deal flow: a buyer requests, the seller accepts, and the transactional `finalizeDeal` service moves money between internal wallet balances and records each transaction. Includes map-based property search and dashboards.

**Stack:** Java 17 · Spring Boot 3 · Spring Security · JPA/Hibernate · PostgreSQL · React · React Leaflet · Recharts
[Source code and README](https://github.com/Mahadevj21/RealEstate) · *runs locally*

### JobTracker: job search tracker
Track applications and interview rounds in one place. Features JWT authentication, filtered and paginated application lists, a per-user status analytics endpoint, and a follow-up email that is sent when an application is marked cold.

**Stack:** Java 17 · Spring Boot · Spring Security · Spring Mail · PostgreSQL · React 18 · Vite · Tailwind CSS · Recharts
[Source code and README](https://github.com/Mahadevj21/REPLACE-WITH-REPO-NAME) · *runs locally*

---

## Skills

| | |
|---|---|
| **Languages** | Java, JavaScript |
| **Backend** | Spring Boot, Spring Security, Spring Data JPA / Hibernate, REST APIs, JWT |
| **Frontend** | React, Vite, Tailwind CSS, React Router |
| **Data** | PostgreSQL, Supabase |
| **AI** | Google Gemini API, prompt design, response caching |
| **Deploy & tools** | Vercel, Render, Git, GitHub, Postman, Maven |

## Education

**MCA**, NMIET, Pune, expected 2028
JPMorgan Chase Software Engineering virtual experience program (Forage), enterprise Java

## Currently working on

- Data structures and algorithms practice
- Backend testing and system design
- Hardening my projects for deployment

---

📧 [Mahadevjangid21@gmail.com](mailto:Mahadevjangid21@gmail.com) · 💼 [linkedin.com/in/mahadev-jangid](https://www.linkedin.com/in/mahadev-jangid)
