# PlacePrep Concept Guide
### A Companion Document to Help You Understand the Vibe-Coding Docs

This guide explains, in plain language, every concept referenced in the *PlacePrep — Vibe Coding Pre-Build Documents* file. Each entry tells you what the concept is in general, and then how it specifically shows up in the PlacePrep project, so you can read the original 6-document file and actually understand what it's describing — not just recognize the jargon.

Read this guide top to bottom once, then keep it next to the main doc as a reference while you read that one section by section.

---

## Part 1 — Product & Planning Concepts

### 1. Product Requirements Document (PRD)
A PRD is a document that answers "what are we building and for whom?" before anyone writes code. It covers the app's purpose, target users, the problems it solves, and the list of features — deliberately leaving out *how* it will be built (that's the TRD's job, see #Frontend/Backend sections). **In PlacePrep:** Document 1 is the PRD. It defines PlacePrep as an interview-prep platform for NST students, describes three types of users, and lists 15+ features per portal.

### 2. User personas and problem/solution fit
A persona is a semi-fictional profile representing a real category of user (e.g., "Aarav, 3rd-year CSE student, wants to crack Google in 12 weeks") used to keep design and feature decisions grounded in a real human's needs rather than abstract requirements. "Problem/solution fit" means checking that the thing you're building actually solves a real, validated pain point, not just a nice-to-have. **In PlacePrep:** Document 1 lists four personas (two students, one faculty, one admin) and a "Problem Statement" section explaining what students currently do without the app (scattered LeetCode/Telegram/WhatsApp groups) and why that's inadequate.

### 3. MVP scoping (must-have vs. nice-to-have features)
MVP means "Minimum Viable Product" — the smallest version of a product that still delivers real value. Scoping it means sorting every possible feature into tiers like "Must Have" (the app is broken without it), "Should Have" (important but not launch-blocking), and "Nice to Have" (can wait). This stops a small team from trying to build everything at once. **In PlacePrep:** Document 1's "Core Features" tables tag every feature per portal with a priority — e.g., the Onboarding Flow and Company Intelligence pages are "Must Have," while the Messages page is "Nice to Have" since it's just a UI shell today.

### 4. User stories
A lightweight way of describing a feature from the user's point of view: *"As a [role], I want to [action], so that [outcome]."* It keeps the focus on user value instead of technical implementation. **In PlacePrep:** Document 1 includes a block of these for students, faculty, and admins (e.g., "As a student, I want to add a company to my roadmap so that I get a personalized week-by-week plan").

### 5. Role-based permission models
This is the practice of defining a fixed set of user roles (e.g., Student, Faculty, Admin) and explicitly stating what each role can and cannot do in the system, instead of letting permissions be ad hoc. **In PlacePrep:** Document 1's "User Roles" table spells out exactly what a Student, Faculty member, and Admin can each access — and Document 2/6 build the actual technical enforcement (auth, middleware, RLS) around that same three-role model.

### 6. YAGNI ("You Aren't Gonna Need It")
A principle from Extreme Programming: don't build speculative complexity for a future need that hasn't actually shown up yet. Add it later, if and when it's really needed. **In PlacePrep:** Document 1 explicitly invokes YAGNI to justify *not* splitting "Faculty" into finer sub-roles like "Mentor" vs. "Professor" — there's no current feature that needs that distinction.

---

## Part 2 — Frontend Engineering

### 7. Next.js (App Router, server components, middleware, dynamic routes)
Next.js is a React framework that adds routing, server-side rendering, and backend-like capabilities (API routes, middleware) on top of plain React. The "App Router" is its newer file-system-based routing style (folders = routes) that supports **server components** (React components that render on the server, reducing the JavaScript sent to the browser) and **middleware** (code that runs before a request reaches a page — commonly used for auth checks and redirects). A **dynamic route** is a route with a variable segment, like `/companies/[name]`, that matches many URLs with one file. **In PlacePrep:** all three portals are built on Next.js 16 with the App Router. Middleware is exactly what's supposed to protect routes like `/dashboard` (Student) or the entire admin app — and the live audit found this middleware is disabled or missing in practice, which is why those portals are wide open today. `/companies/[name]` and `/students/[id]` are dynamic routes.

### 8. React (including React 19)
React is a JavaScript library for building user interfaces out of reusable, composable "components" that manage their own state and re-render when that state changes. React 19 is a recent major version with performance improvements and deeper support for server components. **In PlacePrep:** the entire UI of all three portals — buttons, cards, tables, forms — is built as React components, and the doc names React 19 explicitly as part of the stack.

### 9. TypeScript
TypeScript is JavaScript with an added type system: you declare what shape your data is supposed to have (e.g., a `Student` object always has a `name: string` and `xp: number`), and the compiler catches mismatches before the code ever runs, instead of failing at runtime. **In PlacePrep:** the codebase's `lib/types.ts` files define these shapes for entities like students, companies, and questions — this is also why Document 5's schema could be "derived directly... from its TypeScript interfaces": the mock data's types already describe what the real database tables need to look like.

### 10. Tailwind CSS
A utility-first CSS framework: instead of writing custom CSS classes, you compose small pre-defined utility classes directly in your markup (e.g., `class="rounded-xl bg-blue-600 px-4 py-2"` instead of writing a new `.my-button {}` rule). This speeds up UI development and keeps styling consistent. **In PlacePrep:** Document 4's entire "Component Style" section is really just a catalog of which Tailwind utility classes are used for each component type (buttons, cards, inputs, etc.) — e.g., primary buttons use `rounded-xl`, `bg-blue-600`, `hover:bg-blue-700`.

### 11. Component libraries (e.g., shadcn/ui)
Rather than building every UI element (dropdowns, modals, date pickers) from scratch, teams often use a component library — a set of pre-built, customizable components. shadcn/ui specifically gives you the *source code* for components (built on Tailwind) that you copy into your own project and can freely modify, rather than installing a black-box package. **In PlacePrep:** the Faculty Portal uses shadcn/ui (plus helper libraries like `class-variance-authority` and `clsx` for managing conditional styling); the Student Portal instead uses raw Tailwind without this layer — one of several small inconsistencies between the three portals that Document 6 flags for reconciliation.

### 12. Client-side vs. server-side rendering
Server-side rendering (SSR) means the HTML for a page is generated on the server and sent already-populated to the browser — good for speed and for content that search engines or non-JavaScript tools (like a simple HTTP fetch) can read immediately. Client-side rendering (CSR) means the browser downloads a mostly-empty HTML shell plus JavaScript, and the JavaScript builds the actual content after the page loads — this requires a real browser with JavaScript enabled to see anything. **In PlacePrep:** this distinction mattered directly during the live audit — pages like the Student `/dashboard` and Admin `/manage-faculty` render their real content server-side (a plain HTTP fetch showed full data), while others like `/roadmap` or the Admin `/overview` widgets are client-rendered and only showed a loading shell without an actual browser session.

### 13. Loading/empty/error UI states
Good UI design accounts for every state a screen can be in, not just the "happy path" where data is present: **loading** (data hasn't arrived yet — show a skeleton or spinner), **empty** (the request succeeded but there's genuinely nothing to show — e.g., "no companies found"), and **error** (something went wrong — show a retry option instead of a blank page or a crash). **In PlacePrep:** Document 3 has an entire section cataloging these three states for every major screen, and it explicitly flags which portals/pages are missing them (e.g., only the Admin Portal has a real route-level error boundary; Student and Faculty portals mostly don't).

### 14. Responsive design (breakpoints, mobile-first layout)
Responsive design means a UI adapts its layout depending on the screen size it's viewed on. A "breakpoint" is the screen-width threshold where the layout changes (e.g., "below 1024px, hide the sidebar and show a hamburger menu instead"). **In PlacePrep:** Document 4's "Responsive Behavior" table defines exactly this — below the `lg` breakpoint (1024px) the fixed sidebar becomes a slide-in drawer; at `lg` and above, the full desktop layout with a persistent sidebar shows.

### 15. Charting libraries (Recharts, Chart.js)
These are JavaScript libraries that turn raw data into visual charts (bar charts, pie charts, line graphs) inside a React app, without you having to draw graphics by hand. **In PlacePrep:** Recharts is used across all three portals for things like topic-frequency bar charts and difficulty pie charts on company pages; Chart.js is used specifically in the Faculty Portal for heatmap-style visualizations comparing industry demand against curriculum coverage.

### 16. Data-fetching patterns (SWR, polling, revalidation)
SWR ("stale-while-revalidate") is a data-fetching library/pattern: it shows you cached ("stale") data immediately while quietly re-fetching fresh data in the background, then updates the UI once the fresh data arrives — this makes apps feel fast even when data is a few seconds old. "Polling" means automatically re-fetching data on a timer (e.g., every 30 seconds) to keep it fresh without the user refreshing the page. **In PlacePrep:** the Admin Portal is the only one that actually uses SWR today (with a 30-second polling interval), which is exactly why Document 6 recommends wiring the Admin Portal to a real backend *first* — its data-fetching layer is already built for it, unlike the other two portals, which still read directly from a local mock-data file.

### 17. Design systems (color tokens, typography, spacing)
A design system is a shared set of reusable design decisions — a fixed color palette (with named "tokens" like Primary/Secondary/Error rather than raw hex codes scattered everywhere), a type scale (which font sizes/weights are used for headings vs. body text), and a spacing scale (a consistent set of margin/padding values) — so a product looks and feels coherent across many screens and, in this case, three separate apps. **In PlacePrep:** Document 4 documents exactly this: a shared blue/gray palette, Inter as the single font family at defined weights/sizes, and Tailwind's default 4px spacing scale, deliberately kept identical across Student, Faculty, and Admin so they "feel like one connected product" despite being three separate codebases.

---

## Part 3 — Backend & Databases

### 18. PostgreSQL
PostgreSQL ("Postgres") is a mature, open-source relational database — it stores data in structured tables with defined columns and types, and supports powerful querying, relationships between tables, and advanced features like full-text search. **In PlacePrep:** PostgreSQL (via Supabase) is the chosen database for the entire project — but as of the live audit, no database has actually been created yet; the schema exists only as written-but-never-run migration files.

### 19. Relational schema design (keys, constraints, normalization)
Designing a relational schema means deciding what tables you need, what columns each has, and how tables relate to each other. A **primary key** uniquely identifies each row in a table. A **foreign key** is a column in one table that points to a primary key in another, creating a relationship (e.g., a `questions` row points to the `companies` row it belongs to). **Constraints** are rules the database enforces automatically (e.g., "this column can never be empty," or "this value must be one of these five options"). **Normalization** means splitting data into separate, non-redundant tables (e.g., a separate `topics` table rather than re-typing topic names into every question row) so updates only need to happen in one place. **In PlacePrep:** Document 5 is entirely this — ~27 tables like `users`, `companies`, `questions`, `topics`, and `question_topics` (a join table connecting many questions to many topics), full of primary/foreign keys and `CHECK` constraints (e.g., `role` must be `'student'`, `'faculty'`, or `'admin'`).

### 20. Supabase (backend-as-a-service)
Supabase is a platform that bundles together a managed PostgreSQL database, an authentication system, file storage, and auto-generated APIs — so a small team gets a production-grade backend without standing up and maintaining all those pieces separately. **In PlacePrep:** Supabase is the intended home for the database, for Faculty Portal auth, and for file storage (like profile avatars) — though as of the audit, no Supabase project has actually been created yet.

### 21. Row-Level Security (RLS)
RLS is a PostgreSQL feature that lets you write rules directly into the database saying "a given user can only see/edit rows that belong to them," so even if application code has a bug, the database itself refuses to leak other people's data. **In PlacePrep:** Document 5 includes RLS policies like "a student can only view/update their own profile" (`auth.uid() = id`) — but these policies are only *written*, not yet applied to a live database, since no database exists yet.

### 22. Database indexes
An index is a special data structure the database maintains alongside a table so that looking up rows by a specific column (e.g., "find all questions for company X") is fast, instead of the database having to scan every row every time. **In PlacePrep:** Document 5/6 list specific indexes to create, like one on `(company_id, role_id)` in the `questions` table — because the entire product's core feature (company intelligence pages) depends on that exact lookup being fast.

### 23. Full-text search (tsvector, pg_trgm)
This is PostgreSQL's built-in way to search text content for matching words or phrases (rather than only exact matches), similar in spirit to a basic search engine. `tsvector` is the special indexed format Postgres converts text into for fast searching; `pg_trgm` is an extension that helps match text even with typos or partial words. **In PlacePrep:** this powers the Student Portal's global search bar (searching across companies, questions, and topics) and is called out in Document 5 as sufficient for V1, with a note that it could be upgraded to a dedicated search engine (like Meilisearch) later if needed.

### 24. JSONB columns
A JSONB column lets you store flexible, semi-structured data (like a nested JSON object) inside a single database column, instead of forcing every possible field into its own rigid column — useful when the shape of the data varies or isn't fully known upfront. **In PlacePrep:** the `student_onboarding` table stores each student's topic self-ratings as a JSONB map (e.g., `{"arrays": 7, "dp": 3}`) since the exact set of topics varies per student based on what they selected earlier in onboarding.

### 25. Database triggers
A trigger is a piece of logic the database runs automatically when a certain event happens (like a new row being inserted), without the application code needing to remember to do it manually. **In PlacePrep:** Document 6 calls for a trigger that automatically creates a `student_profiles` row the moment a new user signs up — so the app doesn't have to coordinate two separate writes every time someone registers.

### 26. ORMs (Prisma)
An ORM (Object-Relational Mapper) lets you interact with a database using your programming language's normal objects and functions instead of writing raw SQL by hand — and it usually generates type-safe code, so your editor can warn you if you try to access a column that doesn't exist. Prisma is a popular TypeScript ORM. **In PlacePrep:** Document 5 names Prisma as the primary ORM, specifically because its auto-generated types can flow directly into the same TypeScript interfaces the frontend already uses.

### 27. FastAPI (Python)
FastAPI is a modern Python web framework for building APIs quickly, with built-in support for async (non-blocking) request handling and automatic data validation. **In PlacePrep:** FastAPI is the planned backend for the shared, read-heavy endpoints like `/api/companies` and `/api/questions` that all three portals will eventually call — chosen specifically because Python is also what the data-scraping pipeline is written in.

### 28. REST API design
REST is a common convention for designing web APIs: resources (like "a company" or "a question") get predictable URLs, and standard HTTP methods (GET to read, POST to create, PATCH to update, DELETE to remove) describe what action you're taking on that resource. **In PlacePrep:** Document 6 lists out the actual planned endpoints this way — e.g., `GET /api/companies`, `GET /api/companies/:slug`, `POST /api/doubts` — none of which exist yet, since there's no `/api` directory in any of the three apps today.

---

## Part 4 — Authentication & Security

### 29. Session-based auth vs. JWTs
"Session-based" auth means the server keeps track of who's logged in (usually via a database or in-memory store) and just hands the browser a small reference token (often in a cookie) to look that session up. A JWT (JSON Web Token) is a different approach: the token itself contains the user's identity/claims in a signed, tamper-proof format, so the server can verify who someone is just by checking the token's signature, without needing to look anything up in a database. **In PlacePrep:** Clerk (Student Portal) issues JWTs; the Faculty Portal instead uses a simple cookie that's checked for presence only (not a verified token) — one of the "half-built" auth mechanisms Document 6 flags for consolidation.

### 30. OAuth (Google sign-in)
OAuth is a standard protocol that lets a user log into your app using their existing account at another provider (like Google) instead of creating a new password — your app never sees their Google password, it just receives a confirmation that they successfully authenticated there. **In PlacePrep:** Students sign in via "Sign in with Google," restricted to `@newtonschool.co` email addresses only, so only actual NST students can register.

### 31. Clerk auth (including satellite domains for SSO)
Clerk is a third-party authentication service that handles sign-in, sign-up, session management, and OAuth integrations for you, so you don't build all of that from scratch. "Satellite domains" is a specific Clerk feature: one app is the "primary" identity provider, and other apps on different subdomains of the same root domain can be registered as "satellites" that share the same login session — meaning a user only has to sign in once to be recognized across all of them. **In PlacePrep:** Clerk already runs the Student Portal today. The new "Unified Role-Based Login" design added to Document 2 proposes making the Student Portal the Clerk *primary* app and the Faculty/Admin portals *satellites*, so one login works across all three — which is the actual mechanism behind your "single login, routed by role" request.

### 32. Cookie-based auth
A simpler, more manual approach to keeping someone logged in: the server sets a small piece of data (a cookie) in the user's browser after login, and every subsequent request includes that cookie so the server can check it. **In PlacePrep:** the Faculty Portal sets a `faculty_authed` cookie after a (currently fake) login — no real password is checked against a backend today, but the presence of that cookie is what your app's middleware currently uses to decide whether to let someone through.

### 33. Middleware-based route protection
This is the practice of writing a single piece of code that runs before *any* matching request reaches its actual page, checking things like "is this user logged in?" and redirecting them (e.g., to `/login`) if not — rather than repeating that check inside every individual page. **In PlacePrep:** each portal has a `middleware.ts` file meant to do exactly this. The live audit found Student and Admin portals' checks are disabled/removed (so nothing is actually protected), while Faculty's does work — unauthenticated requests to protected Faculty routes really do get redirected to `/login`.

### 34. Role-based access control (RBAC)
RBAC means permissions in the system are tied to a small set of named roles (Student, Faculty, Admin) rather than being configured per individual user — you check "what role is this person?" and grant/deny access accordingly. **In PlacePrep:** this is the whole permission model of the app (see #5), and it's meant to be enforced both by the database (RLS policies keyed on a `role` column) and by each portal's middleware.

### 35. CSRF protection
CSRF (Cross-Site Request Forgery) is an attack where a malicious website tricks your browser into submitting a request to a different site you're logged into (like your bank), using your existing session without your knowledge. CSRF protection is a set of techniques (like unique per-form tokens) that block this. **In PlacePrep:** Document 2's Security Requirements list this as still needed, especially for the Faculty Portal's custom cookie-based auth, which doesn't get CSRF protection "for free" the way some frameworks' built-in auth does.

### 36. Rate limiting
Rate limiting means capping how many requests a given user or IP address can make in a given time window, to prevent abuse — most commonly applied to login endpoints, to stop someone from rapidly guessing passwords. **In PlacePrep:** Clerk provides this automatically for the Student Portal; Document 2 notes it still needs to be custom-built for the Faculty and Admin portals once they get real auth.

### 37. Environment variable/secrets management
Environment variables are configuration values (API keys, database URLs, secrets) kept outside your actual code — usually in a `.env` file that's excluded from version control — so sensitive credentials never get committed to a public/shared repository, and different environments (development vs. production) can use different values. **In PlacePrep:** Document 2 lists every environment variable the project needs (Supabase keys, Clerk keys, the Anthropic API key, portal URLs) — and the live audit found none of the three portals currently even have a `.env.local` file set up.

---

## Part 5 — Data Pipeline & AI

### 38. Web scraping (BeautifulSoup, Selenium/Playwright)
Web scraping is programmatically extracting data from websites that don't offer a formal API. BeautifulSoup is a Python library for parsing plain HTML pages. Selenium and Playwright are tools that drive a real, automated browser — needed for sites where content is loaded dynamically via JavaScript and a simple HTML fetch wouldn't see it (this is the same client-side-rendering issue from #12). **In PlacePrep:** the data pipeline is designed to scrape 35+ sources (GeeksforGeeks, LeetCode, AmbitionBox, Glassdoor, etc.) — using BeautifulSoup for static pages and Selenium/Playwright for the JavaScript-heavy ones — but as of the audit, none of these scrapers have actually been written yet.

### 39. ETL pipelines (ingest, dedupe, transform, classify, load)
ETL stands for Extract, Transform, Load — a standard pattern for turning messy raw data into clean, structured, database-ready records. PlacePrep's version adds a **dedupe** step (removing near-identical duplicate questions scraped from multiple sources) and a **classify** step (tagging each item with structured metadata). **In PlacePrep:** the planned pipeline is scrape → ingest → deduplicate (matching on company + round type + problem text similarity) → transform (cleaning/normalizing text) → classify (see #40) → load into PostgreSQL. Document 6 recommends building and testing this end-to-end with just *one* scraper first, to validate the whole chain before building all the rest.

### 40. Using an LLM (Claude API) for data classification
Instead of manually tagging thousands of scraped interview questions with topic/difficulty/round-type labels, you can send the raw text to a large language model and have it return structured labels automatically. **In PlacePrep:** the pipeline's `classify.py` step calls the Anthropic Claude API to tag each scraped question with its topic, difficulty, round type, and which university syllabus topic it maps to — this is what eventually powers the "curriculum gap" feature for faculty.

### 41. Scheduled/batch data jobs
Some computations are too expensive to run live on every page load, so they're pre-computed on a schedule (e.g., nightly) and the results are cached for fast reads. **In PlacePrep:** things like "what % of Google's interview questions are about Dynamic Programming" (the `company_topic_frequency` table) are meant to be recomputed by a scheduled job, not calculated fresh every time a student loads a company page.

---

## Part 6 — Architecture & DevOps

### 42. Monorepo architecture
A monorepo is a single Git repository that contains multiple, otherwise-independent projects/apps, rather than splitting each into its own separate repository. **In PlacePrep:** the Student, Faculty, and Admin portals — three completely separate Next.js apps — all live inside one GitHub repository, alongside the data pipeline and schema code, so the team has one shared history and one place to coordinate changes.

### 43. Multi-app/microservices-style deployment
This is the practice of deploying several independent applications that talk to each other (via APIs) or share a backend, rather than building one giant single application. **In PlacePrep:** the three portals are deployed as three entirely separate applications, each with their own URL, that will eventually all call the same shared FastAPI backend and Supabase database.

### 44. Vercel deployment and custom domains
Vercel is a hosting platform built especially for frontend frameworks like Next.js — you connect a Git repository and it automatically builds and deploys your app, giving you a URL like `your-app.vercel.app` by default, or a custom domain if you configure one. **In PlacePrep:** all three portals are already live on Vercel's free default subdomains (e.g., `nst-prepportal-frontend.vercel.app`) — moving them to real subdomains of one custom domain is a specific prerequisite for the Unified Login design (#31), since Clerk's satellite-domain feature requires that.

### 45. CI/CD basics
CI/CD (Continuous Integration / Continuous Deployment) is the practice of automatically building, testing, and deploying code every time changes are pushed, instead of doing all of that manually. **In PlacePrep:** Vercel's Git integration already gives the project a basic version of this "for free" (every push triggers an automatic build/deploy) — more advanced CI (like running automated tests before deploy) isn't set up yet, tracked under the Testing phase.

### 46. Performance metrics (Lighthouse, Time to Interactive)
These are standardized ways of measuring how fast and usable a web page feels. Lighthouse is a Google tool that scores a page (0–100) across categories like performance and accessibility. "Time to Interactive" measures how long until a page is not just visible but actually usable (buttons clickable, etc.). **In PlacePrep:** Document 2 sets a target of a Lighthouse score above 80 and a Time to Interactive under 3 seconds — none of which has been formally measured yet, since it's listed under the not-yet-started Testing phase.

### 47. Phased/incremental build planning
Rather than trying to build an entire application at once, this approach breaks the work into ordered phases, each with its own checklist and a "test before moving on" gate — reducing the risk of one big, unstable, half-finished build. **In PlacePrep:** this is exactly what Document 6 is — Phase 0 through Phase 10, each phase depending on the last, with explicit "Build Rules" like "do not build Phase N+1 until Phase N is tested and confirmed working."

---

## Part 7 — Testing & Quality

### 48. End-to-end testing of user journeys
End-to-end (E2E) testing means testing a complete real-world flow through the app from start to finish (e.g., "sign up → complete onboarding → add a company → solve a question"), rather than only testing small isolated pieces of code. **In PlacePrep:** Document 3's 15 "User Journeys" are essentially the exact list of flows that should eventually become E2E tests — and Document 6's Testing phase notes that zero automated tests currently exist anywhere in the project.

### 49. Error monitoring/analytics tooling (Sentry, PostHog)
Once an app is live, you need visibility into what's actually happening: Sentry is a tool that automatically captures and reports errors/crashes happening in production so developers find out about bugs before users have to report them manually; PostHog (or similar tools) tracks how real users behave in the app (which features get used, where they drop off), which product decisions can then be based on. **In PlacePrep:** neither is set up in any of the three portals yet — both are listed as deployment-phase items still to do.

---

## How to use this alongside the main document

Read Document 1 (PRD) and Document 3 (App Flow) first — they describe *what* the product is and does, in plain terms, and don't require any of the technical background above. Then read Document 2 (TRD) and Document 5 (Backend Schema) together, using Parts 2–4 of this guide as your reference for anything unfamiliar. Document 4 (UI/UX) is the easiest to skim once you understand Tailwind/design-system basics (#10, #17). Save Document 6 (Implementation Plan) for last — it assumes you already understand everything that came before it, since every phase references specific gaps in the other five documents.
