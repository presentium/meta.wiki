## Architecture Overview

![simplified-diagram](https://github.com/user-attachments/assets/74fbed2b-e369-413d-946a-ea5ad49bdd6d)

The reader devices will connect via WebSockets to the API, secured with Mutual TLS (mTLS). The frontend dashboard will connect to the backend via a simple REST API. Users are managed by Authentik, which acts as a central OIDC provider for the API and the dashboard.

A staging instance of the dashboard and the backend API are hosted on a dedicated subdomain, where the code is continuously delivered by GitHub Actions.

The project will be monitored using Prometheus with Grafana dashboards for internal usage. A status page is provided using Uptime Kuma.

## Technologies

### Frontend dashboard

Application stack:

- Nuxt + VueJS
- Nuxt UI Pro
- Tailwind CSS 

Testing:

- E2E with Cypress
- Unit testing with Jest

Deployment:

- Deployed on the edge with NuxtHub and Cloudflare Pages configured automatically from the repository

### Backend API

Technology stack:

- Spring Boot
- Spring Security/Session/JPA
- Spring Web/Webflux
- Hibernate
- Liquibase migrations
- PostgreSQL database

Testing:

- Unit/Integration testing with JUnit
- Mockito

Deployment:

- Packaging to the GitHub Container Registry
- Using the Google JIB toolkit
- Built by GitHub Actions
- Run with Kubernetes hosted on AWS

### Raspberry Client App

Technology stack:

- Python

Testing:

- pytest

Deployment:

- Packaging in DEB
- Built by GitHub Actions
- Run with a systemd service on debian

### Documentation & Landing Sites

Application stack:

- Nuxt + VueJS
- Nuxt UI Pro
- Tailwind CSS 

Deployment:

- Statically compiled to GitHub Pages
- Built and deployed by GitHub Actions

### Status page

Using Uptime Kuma deployed on our Kubernetes cluster hosted by AWS.

## Full Architecture

![full-diagram](https://github.com/user-attachments/assets/816da805-cc8a-4d3d-995a-9e22e7a95d96)