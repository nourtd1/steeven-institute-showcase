<div align="center">

<img src="assets/steeven-logo.jpg" width="96" alt="Steeven Institute logo">

# Steeven Institute

**Bilingual learning platform for a language and ICT school in Gisenyi, Rwanda.**
Public website, student portal, teacher space, admin back office, live virtual classes and Mobile Money payments in one product.

[![Website](https://img.shields.io/badge/Website-Live-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://www.steeveninstitute.org/en)

**Status:** 🟢 Live at [steeveninstitute.org](https://www.steeveninstitute.org/en) · French and English

</div>

## Screenshots

<img src="assets/steeven-home.jpg" width="440" alt="Home page: founder, departments and promotion banner"> <img src="assets/steeven-admissions.jpg" width="440" alt="Admissions page: schedule, levels and location at a glance">

<img src="assets/steeven-corporate.jpg" width="440" alt="Corporate training page for institutions and teams"> <img src="assets/steeven-mobile-home.jpg" width="160" alt="Home page on mobile"> <img src="assets/steeven-mobile-admissions.jpg" width="160" alt="Admissions page on mobile">

## The problem

Steeven Institute Training Center teaches English (7 levels), ICT and leadership, on campus and online. Before the platform, admissions ran through WhatsApp and paper, levels were assigned by hand, payments were tracked manually, and online classes depended on scattered meeting links. Students in Rwanda pay with Mobile Money; students abroad pay in dollars, often in instalments.

## The solution

One platform with four surfaces under one brand:

| Surface | Who | What it does |
|---|---|---|
| Public site | Visitors | Programs, admissions, corporate training, translation services, FR/EN |
| Student portal | Students | Placement test, level dashboard, courses, progress, live classes, community chat |
| Teacher space | Teachers | Courses and modules, student list, files, virtual classroom |
| Admin | Staff | Students, teachers, payments, promotions, announcements, statistics |

| Pages | Database migrations | Languages | User roles |
|:---:|:---:|:---:|:---:|
| **57** | **18** | **FR / EN** | **4** |

## Features

- **Placement test** that scores answers on the server and places the student on the CEFR scale (A1 to C2)
- **Level dashboards** with courses, lessons, resources and progress tracking
- **Live virtual classroom** on LiveKit, with tokens issued by the server only to signed-in users for an open room, and a shared course document beside the video
- **Payments** with MTN and Airtel Mobile Money (Paypack) in RWF and Pesapal in USD, as a full payment or in instalments
- **Automatic instalment follow-up:** a nightly job blocks access when a balance is overdue and restores it when the balance is paid
- **Real-time community chat and notifications** on Supabase Realtime
- **Admin back office:** student and teacher accounts, password resets, drag-and-drop course ordering, promotions with a site banner, announcements, image of the day, payment history and statistics
- Email verification at sign-up, French and English with equal weight, mobile-first layouts

## Architecture

```mermaid
flowchart LR
    U[Students · Teachers · Admins<br/>mobile-first web] --> N[Next.js App Router<br/>FR / EN with next-intl]
    N --> DB[(Supabase<br/>PostgreSQL + RLS<br/>Auth · Realtime · Storage)]
    N -->|room token| LK[LiveKit<br/>virtual classroom]
    N -->|initiate / verify| PP[Paypack<br/>Mobile Money RWF]
    N -->|initiate / verify| PS[Pesapal<br/>USD]
    PP -->|webhook| N
    PS -->|webhook| N
    CR[Vercel Cron<br/>daily] -->|overdue instalments| N
```

## Engineering decisions

- **Payment webhooks are never trusted on their own.** When Paypack reports a successful payment, the server fetches the transaction from the Paypack API and only then grants access. A webhook for a payment that is already complete is ignored, so retries cannot grant access twice.
- **Access is granted by the database.** A single `SECURITY DEFINER` function records the amount due, the amount paid and the instalment deadline; the remaining balance is a generated column, so the app cannot compute it wrong.
- **Row Level Security on every table**, plus explicit grants. The admin area is checked on the server in its layout and on every admin API route, not only in middleware.
- **Security audit and fixes.** I audited the admin area, found that the auth middleware never ran and that admin pages read data with the service key, then fixed it: a server-side admin guard, a closed IDOR on teacher profiles, RLS on the remaining tables, Zod validation on API input and an audit log for sensitive actions.
- **Scoring on the server.** The placement test sends only answers; correct options never reach the browser, and the level is computed on the server.
- **Tested logic:** placement scoring and email verification are covered by Vitest; strict TypeScript across the codebase.

## Tech stack

TypeScript · Next.js · React · Tailwind CSS · Framer Motion · next-intl · Supabase · PostgreSQL · LiveKit · Paypack · Pesapal · Resend · Zod · React Hook Form · Vitest · Vercel

## My role

CTO of Steeven Institute. I designed and built the platform: product scope, database and security model, payments, virtual classroom, public site, portals and deployment.

## Next steps

- Stacked card layout for admin tables on mobile
- Server-side pagination for large student lists
- Email-only password reset flow

---

> Source code is private. Contact me for a technical walkthrough: **nourdevtd@gmail.com** · [Portfolio](https://nourdevtd.chariinfo.com/)
