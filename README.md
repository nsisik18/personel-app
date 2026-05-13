# Hemen Personel — Multi-Platform Job-Matching Marketplace

> A production multi-tenant HR / job-matching platform with a **Spring Boot** backend, a **Flutter** mobile app (iOS + Android), a **React** customer web app, and a **React** back-office admin panel. Built end-to-end as a full-stack engineer: API design, data modeling, auth, geo-search, file pipelines, CI/CD, and two distinct UI clients.

> ⚠️ **Source code is intentionally not published.** The implementation is the intellectual property of the previous employer and cannot be open-sourced. This repository documents the architecture, design decisions, and tech stack of work I delivered on the project. Live demos and code walkthroughs are available on request.

---

## Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.2-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Hibernate%20Spatial-336791?logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-Migrations-CC0200?logo=flyway&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-JPA-59666C?logo=hibernate&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)

**Mobile**

![Flutter](https://img.shields.io/badge/Flutter-3.5-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.5-0175C2?logo=dart&logoColor=white)
![Provider](https://img.shields.io/badge/Provider-State%20Mgmt-4FC3F7)
![get_it](https://img.shields.io/badge/get__it-DI-009688)
![Dio](https://img.shields.io/badge/Dio-HTTP-1565C0)

**Web & Admin**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Ant Design](https://img.shields.io/badge/Ant%20Design-5-0170FE?logo=antdesign&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-v5-FF4154?logo=reactquery&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-v6%20%2F%20v7-CA4245?logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-HTTP-5A29E4?logo=axios&logoColor=white)

**Cloud, DevOps & Integrations**

![AWS](https://img.shields.io/badge/AWS-Elastic%20Beanstalk-FF9900?logo=amazonwebservices&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-Media%20Storage-569A31?logo=amazons3&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Reverse%20Proxy-009639?logo=nginx&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FCM%20%2F%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Google Maps](https://img.shields.io/badge/Google%20Maps-Platform-4285F4?logo=googlemaps&logoColor=white)
![Google OAuth](https://img.shields.io/badge/Google-OAuth%202.0-4285F4?logo=google&logoColor=white)
![Bitbucket Pipelines](https://img.shields.io/badge/Bitbucket-Pipelines-0052CC?logo=bitbucket&logoColor=white)
![Swagger](https://img.shields.io/badge/OpenAPI-Swagger%20UI-85EA2D?logo=swagger&logoColor=black)
![Slack](https://img.shields.io/badge/Slack-Deploy%20Alerts-4A154B?logo=slack&logoColor=white)

---

## Product Overview

**Hemen Personel** is a two-sided HR marketplace that connects **firms** posting short-notice and long-term staffing adverts with **personnel** looking for work. The platform supports the full lifecycle: account onboarding (with phone OTP and Google sign-in), profile/CV building, geo-aware advert discovery, job application & assignment workflows, accounting/payouts, in-app and push notifications, and a back-office for operations staff.

The system serves three distinct user roles, each with its own authentication context, permission set, and product surface:

| Role | Surface | Purpose |
| --- | --- | --- |
| **Personnel** | Mobile app, Web | Browse adverts on a map, build CV, apply, track applications |
| **Firm** | Mobile app, Web | Post adverts, manage drafts, review applicants, handle accounting |
| **Back-office (Admin / Super-Admin)** | Admin panel | Moderate users, manage adverts/firms, review documents, payouts |

---

## System Architecture

<p align="center">
  <img src="docs/architecture.svg" alt="Hemen Personel — system architecture: three role-scoped clients, NGINX edge, Spring Boot 3.2 REST API, PostgreSQL + S3, Firebase / Maps / SMS integrations" width="100%"/>
</p>

<details>
<summary><em>Mermaid source (for editing — GitHub renders this natively)</em></summary>

```mermaid
flowchart LR
    subgraph Clients
        M[Flutter Mobile App<br/>iOS · Android]
        W[React Web App<br/>Customer-facing]
        A[React Admin Panel<br/>Back-office]
    end

    subgraph Edge
        N[NGINX Reverse Proxy<br/>TLS Termination]
    end

    subgraph Application
        API[Spring Boot 3.2 REST API<br/>Java 17 · JWT Auth<br/>Role-scoped routes:<br/>/personnel · /firm · /backoffice · /common]
    end

    subgraph Data
        PG[(PostgreSQL<br/>Hibernate Spatial<br/>Flyway migrations)]
        S3[(AWS S3<br/>Images · PDFs · CVs)]
    end

    subgraph ThirdParty[Third-party Services]
        FCM[Firebase Cloud Messaging<br/>Push Notifications]
        FS[(Firestore<br/>Realtime channels)]
        GMAPS[Google Maps Platform<br/>Geocoding · Maps SDK]
        GAUTH[Google OAuth 2.0]
        SMS[BizimSMS Gateway<br/>OTP delivery]
    end

    M -->|HTTPS / JSON| N
    W -->|HTTPS / JSON| N
    A -->|HTTPS / JSON| N
    N --> API

    API -->|JPA / Spatial SQL| PG
    API -->|AWS SDK| S3
    API -->|Firebase Admin SDK<br/>Topic + token push| FCM
    API -->|REST| SMS
    API -->|OAuth verify| GAUTH

    M -.->|Realtime listen| FS
    M -.->|Map tiles| GMAPS
    W -.->|Map tiles| GMAPS

    classDef store fill:#FFF7E6,stroke:#FA8C16,color:#000
    classDef ext fill:#F0F5FF,stroke:#2F54EB,color:#000
    classDef app fill:#F6FFED,stroke:#52C41A,color:#000
    class PG,S3 store
    class FCM,FS,GMAPS,GAUTH,SMS ext
    class API,N app
```

</details>

The API is deployed to **AWS Elastic Beanstalk** behind NGINX, with environment-specific configurations (`uat` / `prod`) injected at deploy time via a custom `deploy.sh` script and the EB CLI. Each merge to `main` triggers a **Bitbucket Pipelines** build that posts deployment status to **Slack**.

---

## Backend — Spring Boot REST API

A monolithic-but-modular Spring Boot 3 service that exposes 60+ controllers grouped by audience (`backoffice`, `firm`, `personnel`, `common`), backed by 60+ services and 70+ JPA entities mapped to a PostgreSQL schema.

**Highlights**

- **Role-scoped multi-tenant API.** A single Spring Security filter chain enforces JWT authentication and an authority hierarchy (`SUPER_ADMIN`, `ADMIN`, `FIRM`, `PERSONNEL`). Route groups (`/backoffice/**`, `/firm/**`, `/personnel/**`) are wired to role-specific authorities so the same domain (e.g. `Advert`) can be exposed with three different read/write surfaces without duplicating business logic.
- **Geospatial job search.** `hibernate-spatial` + the JTS Topology Suite let personnel discover adverts on a map within a radius. Coordinate types are persisted natively in PostgreSQL and queried with spatial predicates.
- **Dynamic filtering via JPA Specifications.** A reusable specification layer (`AdvertFilter*Service`, `SpecificationJoinList`) builds typed dynamic queries from REST filter payloads — supports multiple operators, joins, and sort orders without N+1 hot paths.
- **JWT + refresh-token auth.** Stateless authentication with separate access (24 h) and refresh (7 d) tokens, an `ExceptionHandlerFilter` for clean error mapping, and a Spring `LogoutHandler` for token revocation.
- **OTP + SMS verification.** Phone numbers are verified via OTP delivered through a Turkish SMS gateway (BizimSMS); Google OAuth is wired through `google-api-client` for social login.
- **Firebase Cloud Messaging.** Server-side fan-out via Firebase Admin SDK — supports per-device tokens and topic broadcasts (`firm`, `personnel`) for targeted in-app notifications.
- **Media pipeline on S3.** A dedicated `S3Service` handles uploads for advert images, firm logos, personnel photos, banks, sliders, references and certificates. Image variants are tracked separately (`AdvertImageVariant`) so the API can return the right size per surface.
- **Server-side PDF generation.** Personnel CVs are rendered server-side: Thymeleaf templates → jsoup post-processing → `openhtmltopdf` → S3, then streamed back to mobile and web clients (`react-pdf` / `flutter_pdfview`).
- **Flyway-managed schema.** Initial schema (70+ tables) is version-controlled and applied via Flyway 10 on startup.
- **AOP for cross-cutting concerns.** `LoggerAspect` captures structured request/response logs; `ResponseWrappingAspect` enforces a single response envelope shape across every controller.
- **Auditing.** A reusable `BaseEntity` + `HistoryService` + `*HistoryController` set provides created/updated tracking and historical snapshots for adverts and user records.
- **OpenAPI / Swagger UI** at `/v3/api-docs` and `/swagger-ui` for contract-first integration with mobile and web teams.
- **Spring Boot Actuator** exposed under a custom base path, locked down to `ADMIN` / `SUPER_ADMIN`, used for health and operational metrics.
- **Validation** with `spring-boot-starter-validation` and custom validator annotations.

**Scale (LOC)**

| | Count |
| --- | ---: |
| Java source files | **609** |
| Java lines of code | **~29,500** |
| Controllers | **60+** |
| Service classes | **60+** |
| JPA entities | **70+** |
| Database tables | **70** |

---

## Mobile App — Flutter (iOS + Android)

A single Flutter codebase shipping **two distinct product flows** (personnel + firm) on iOS and Android, structured as an MVVM application with explicit DI.

**Highlights**

- **MVVM + DI.** `Provider` for reactive UI state and `get_it` as a service locator, with a clean layering: `view → viewmodel → repository → service`. Seven viewmodels (advert, application, firm, personnel, firm-personnel, geocoding, enums) back the entire app.
- **Multi-environment builds.** Compile-time flavors for `local`, `uat`, and `prod`; environment changes auto-flush local storage to prevent cross-env data leaks.
- **Networking with Dio + interceptors.** Centralized HTTP client (`network_service.dart`) with bearer-token injection and a custom error model parsed into typed responses.
- **Firebase stack.** `firebase_core`, `cloud_firestore`, `firebase_messaging`, and `flutter_local_notifications` for push + in-app channels; topic subscriptions matched to the backend's `FirebaseTopic` enum.
- **Google Maps + geocoding.** Personnel see adverts on a map filtered by their current location; firms set advert/coverage areas via map picker. Geocoding is round-tripped through the backend so the same provider key is used everywhere.
- **OAuth & OTP.** `google_sign_in` for one-tap auth, `pinput` + `flutter_verification_code` for OTP entry, `intl_phone_number_input` + `country_picker` for international phone capture.
- **Rich media handling.** `image_picker` + `image_cropper`, `file_picker`, `cached_network_image`, `flutter_pdfview`, `webview_flutter`, `flutter_image_slideshow`, and `flutter_widget_from_html` for rendering server-side HTML.
- **i18n.** `flutter_localization` with `tr_TR` locale data initialized at boot; custom typography (Figtree, Allroundgothic) registered via `pubspec.yaml`.
- **Production polish.** Adaptive launcher icons, portrait-locked orientation, Lottie-powered onboarding, `flutter_advanced_drawer` navigation, animated transitions via `animate_do` and `flutter_animate`.

**Scale (LOC)**

| | Count |
| --- | ---: |
| Dart source files | **261** |
| Dart lines of code | **~47,400** |
| Viewmodels | **7** |
| Repositories | **8** |
| Domain models | **~30** |

---

## Web App — React (Customer-Facing)

Public-facing storefront for both personnel and firms — discovery, listings, CV preview, applications, and document flows.

**Highlights**

- **React 18 + Create React App** with route-level code splitting through React Router v6.
- **TanStack Query v5** for server state, cache invalidation, and optimistic updates — paired with a custom Axios client and a centralized success/error hook (`hooks/successErrorModal`).
- **Ant Design 5** for accessible, themable enterprise UI components; `react-slick` + `slick-carousel` for marketing surfaces.
- **`@react-oauth/google`** for Google sign-in, plumbed through to the same backend Google verifier as mobile.
- **`@react-pdf/renderer` + `react-pdf`** for both rendering server-generated CV PDFs and producing client-side documents.
- **Google Maps via `google-map-react`** for location-aware advert listings.
- **Structured folders** under `pages/` (Home, Agreements, Firms, Listings, Personnel, Result, auth) with shared `components/`, `hooks/`, `models/`, `services/`, and `api/` layers.

**Scale:** 131 JavaScript/JSX source files.

---

## Admin Panel — React (Back-office)

Operations console for moderators and super-admins.

**Highlights**

- **React 18 + Ant Design 5 + React Router v7** — a leaner build aimed at the internal team.
- **TanStack Query v5** for live operational data with seamless refetching as the team works through queues.
- **Domain pages**: `Adverts`, `Firms`, `FirmDetail`, `Personnels`, `DocumentManagement` — covering moderation, document verification, accounting reviews, and advert curation.
- **`google-map-react`** for geo-context on advert detail screens.
- Auth-aware `RootLayout` with role gating against the backend's `ADMIN` / `SUPER_ADMIN` authorities.

**Scale:** 67 JavaScript/JSX source files.

---

## Engineering Highlights I'd Call Out in an Interview

1. **One codebase, three audiences, zero copy-paste.** Designing `personnel`, `firm`, and `backoffice` as parallel API namespaces — sharing entities and services but with role-scoped DTOs, validators, and filters — kept the surface area maintainable as it grew to 60+ controllers.
2. **Spatial search done properly.** Switching from naive bounding-box lat/long math to PostGIS + Hibernate Spatial via JTS made map-based advert search both faster and correct at the meridian/poles.
3. **Reusable dynamic-filter layer.** Writing the JPA Specification + filter-operator enum once meant every list endpoint (across three audiences) got server-side sortable, multi-field filtering for free.
4. **Server-rendered CV PDFs.** Thymeleaf → jsoup → openhtmltopdf → S3 → signed URL — gave both mobile and web a single source of truth for CV layout, with no client-side rendering drift.
5. **Push notifications you can target.** Combining FCM **topics** (`firm`, `personnel`) for broadcasts with per-token sends for transactional messages kept the notification logic on the server, not in two separate clients.
6. **MVVM in Flutter without overhead.** `Provider` + `get_it` gave us a testable MVVM layout in 47k LOC without pulling in a heavyweight framework (no Bloc, no Riverpod) — easy onboarding for new mobile devs.
7. **Deploy-time configuration injection.** The `deploy.sh` + `.ebextensions` pattern lets the same artifact ship to UAT and prod with environment-specific configs swapped in at deploy, while keeping secrets out of the repo.

---

## Screenshots

> Screenshots are stored under `/docs/screenshots`. Swap in your own captures here.

**Mobile (Personnel flow)**

| Onboarding | Map discovery | Application |
| --- | --- | --- |
| ![placeholder](docs/screenshots/mobile-onboarding.png) | ![placeholder](docs/screenshots/mobile-map.png) | ![placeholder](docs/screenshots/mobile-application.png) |

**Mobile (Firm flow)**

| Dashboard | Post advert | Applicants |
| --- | --- | --- |
| ![placeholder](docs/screenshots/mobile-firm-dashboard.png) | ![placeholder](docs/screenshots/mobile-firm-post.png) | ![placeholder](docs/screenshots/mobile-firm-applicants.png) |

**Web**

| Listings | Firm detail | CV preview |
| --- | --- | --- |
| ![placeholder](docs/screenshots/web-listings.png) | ![placeholder](docs/screenshots/web-firm.png) | ![placeholder](docs/screenshots/web-cv.png) |

**Admin Panel**

| Adverts queue | Firm review | Document management |
| --- | --- | --- |
| ![placeholder](docs/screenshots/admin-adverts.png) | ![placeholder](docs/screenshots/admin-firm.png) | ![placeholder](docs/screenshots/admin-docs.png) |

---

## Why this repo is documentation, not code

The source code for Hemen Personel is proprietary to my previous employer and remains under their commercial rights. Publishing it would breach those rights, so this repository instead captures the **shape** of the system: architecture, services, integrations, and the engineering decisions behind them.

I'm happy to walk through any layer in detail — over a call, with sanitized snippets, or by pair-programming on a similar problem from scratch. Reach out and let's talk.

---

## Contact

- **GitHub:** [your-github-handle](https://github.com/your-github-handle)
- **LinkedIn:** [your-linkedin](https://linkedin.com/in/your-linkedin)
- **Email:** your.email@example.com
