<div align="center">

# Youssef Zenhom

**SOFTWARE ENGINEERING · BACKEND · FULL-STACK · MOBILE**

Software engineering student at AASTMT. I build applications with a focus on architecture, reliable data flows, security boundaries, automated testing, and reproducible delivery.

[LinkedIn](https://www.linkedin.com/in/yossef-zanhome-081b1732b) &nbsp;·&nbsp; [Email](mailto:yossefzanhome@gmail.com)

![Python](https://img.shields.io/badge/Python-342820?style=flat-square&logo=python&logoColor=E9D8B6)
![Java](https://img.shields.io/badge/Java-342820?style=flat-square&logo=openjdk&logoColor=E9D8B6)
![TypeScript](https://img.shields.io/badge/TypeScript-342820?style=flat-square&logo=typescript&logoColor=E9D8B6)
![Dart](https://img.shields.io/badge/Dart-342820?style=flat-square&logo=dart&logoColor=E9D8B6)

</div>

---

## Technical stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, Java, TypeScript, JavaScript, Dart, PHP |
| **Backend** | Django, FastAPI, Spring Boot, Spring Security, REST APIs |
| **Web & mobile** | Next.js, Flutter, Thymeleaf, Leaflet, Streamlit |
| **Data & infrastructure** | PostgreSQL, PostGIS, Redis, SQLite, MySQL, Firebase, Cloudflare Workers |
| **Quality & delivery** | pytest, MockMvc, Flutter tests, Playwright, GitHub Actions, Docker, Git, Linux |
| **Applied ML** | scikit-learn, pandas, reproducible inference pipelines |

## Selected engineering work

<p align="center">
  <a href="https://github.com/youssef-011/noire"><img src="https://raw.githubusercontent.com/youssef-011/noire/main/docs/portfolio/gallery/assets/01-home-desktop.jpg" height="125" alt="NOIRÉ storefront"></a>
  <a href="https://github.com/youssef-011/cafe-finder"><img src="https://raw.githubusercontent.com/youssef-011/cafe-finder/main/docs/portfolio/discovery.webp" height="125" alt="Cafe Finder map and catalogue"></a>
  <a href="https://github.com/youssef-011/watchvault-portfolio"><img src="https://raw.githubusercontent.com/youssef-011/watchvault-portfolio/main/docs/media/avengers-desktop.webp" height="125" alt="WatchVault Cinema Archive interface"></a>
</p>

### [NOIRÉ](https://github.com/youssef-011/noire) — Transactional Commerce

A fictional fragrance house expressed as an editorial storefront, a transactional commerce engine, and a configurable management Studio.

**Engineering evidence:** 41 regression tests documented in hosted CI, covering inventory concurrency, checkout idempotency, rollback, order privacy, and permission boundaries. Payments are simulated in the portfolio edition.

`Python` · `Django` · `SQLite` · `GitHub Actions`

[Showcase](https://github.com/youssef-011/noire#readme) · [Release](https://github.com/youssef-011/noire/releases/tag/v1.0.0) · [CI](https://github.com/youssef-011/noire/actions/workflows/portfolio-regression.yml)

### [Cafe Finder](https://github.com/youssef-011/cafe-finder) — Geospatial Full-stack Platform

A Cairo café discovery application combining a map and searchable catalogue with account-based favorites and reviews.

**Engineering evidence:** 221 distinct test cases in the documented release verification. The API and web workflows passed on the portfolio release. Spatial queries use PostGIS; service resilience and request limits use Redis.

`TypeScript` · `Next.js` · `FastAPI` · `PostgreSQL/PostGIS` · `Redis`

[Showcase](https://github.com/youssef-011/cafe-finder#readme) · [API CI](https://github.com/youssef-011/cafe-finder/actions/workflows/api-ci.yml) · [Web CI](https://github.com/youssef-011/cafe-finder/actions/workflows/web-ci.yml)

### [WatchVault — Cinema Archive](https://github.com/youssef-011/watchvault-portfolio) — Responsive Mobile & Web

A film and series watch journal with catalog discovery, personal libraries, half-star ratings, account isolation, and offline recovery. The public source includes a credential-free demo; live catalog and account services are optional.

**Engineering evidence:** 109 Flutter tests and 7 Worker tests documented in passing hosted CI. The design separates the catalog relay from Firebase identity and owner-scoped data.

`Flutter` · `Dart` · `Firebase Auth` · `Firestore` · `Cloudflare Workers`

[Desktop & mobile showcase](https://github.com/youssef-011/watchvault-portfolio#readme) · [Architecture](https://github.com/youssef-011/watchvault-portfolio/blob/main/docs/ARCHITECTURE.md) · [CI](https://github.com/youssef-011/watchvault-portfolio/actions/workflows/verify.yml)

### [Customer Churn Prediction](https://github.com/youssef-011/Customer-Churn-Prediction) — Applied Machine Learning

A reproducible classification study with a reusable preprocessing and inference pipeline, interactive dashboard, and Windows desktop launcher.

**Engineering evidence:** 0.8487 held-out ROC-AUC for the selected logistic regression model in the documented academic evaluation, with limitations reported alongside the results.

`Python` · `scikit-learn` · `pandas` · `Streamlit`

[Project & model evaluation](https://github.com/youssef-011/Customer-Churn-Prediction#model-results)

### [FIXNOW](https://github.com/youssef-011/FIXNOW-Advanced-Programming-Project) — Role-based Service Management

A Java web application for customers, technicians, and administrators, with request assignment, job status, reviews, and role-aware access controls.

**Engineering evidence:** 15 defined Spring Boot tests, including MockMvc checks for authentication, authorization, password handling, job constraints, chat, and review ownership.

`Java` · `Spring Boot` · `Spring Security` · `Spring Data JPA` · `Thymeleaf`

[Project](https://github.com/youssef-011/FIXNOW-Advanced-Programming-Project#readme) · [Test suite](https://github.com/youssef-011/FIXNOW-Advanced-Programming-Project/blob/main/src/test/java/com/fix/fixnow/FixnowApplicationTests.java)

---

## How I approach engineering

- Define the requirements and service boundaries before implementation.
- Build for correctness, not just the happy path: validate inputs, isolate accounts, handle failures, and test important state transitions.
- Document what was actually measured, including constraints and known limitations.
- Keep credentials and private environments separate from public examples.

These portfolio projects have local or recorded demonstrations; public production hosting is not claimed. The WatchVault preview includes archived catalog imagery subject to [third-party notices](https://github.com/youssef-011/watchvault-portfolio/blob/main/docs/THIRD_PARTY_NOTICES.md).

