# Presentation : RetourMarche E-Commerce Platform


### Slide 1: Title & Introduction
- **Content**: Project Name: **RetourMarche**. Subtitle: A Sustainable E-Commerce Platform for Refurbished Smartphones.
- **Speaker Notes**: Introduce the team. Explain that RetourMarche aims to reduce electronic waste by providing a premium platform for buying and selling refurbished smartphones and accessories with grading systems and insurance.

### Slide 2: Application Architecture
- **Content**: 
    - **Frontend**: Thymeleaf (Server-side rendering) + Bootstrap 5.
    - **Backend**: Spring Boot 3 (Java 17).
    - **Database**: PostgreSQL (Persistence).
    - **Reverse Proxy**: Nginx.
- **Rationale**: 
    - **MVC Pattern**: Clear separation of concerns.
    - **Spring Boot**: Industrial-standard for reliability and security.
    - **PostgreSQL**: Robust RDMS compared to in-memory H2, essential for transactional consistency in e-commerce.

### Slide 3: Deployment Strategy
- **Content**:
    - **Platform**: Render.com (Cloud) + Docker Compose (Local/VM).
    - **CI/CD**: GitHub Actions for security scans and Render auto-deploy.
    - **Automation**: Fully automated deployment on `git push`.
- **Diagram**: (See Deployment Diagram Section below).

### Slide 4: Interactive Demo (Let them play!)
- **Content**: QR Code or URL to the live app on Render.
- **Task for Audience**: "Create an account, add a smartphone to your cart, and use promo code 'WELCOME10'."
- **Speaker Notes**: Explain how the app handles concurrent sessions.

### Slide 5: Security & Scanning
- **Content**: 
    - **Authentication**: Spring Security with BCrypt password hashing.
    - **Traffic**: HTTPS enforced on Render.
    - **Security Scans**: 
        - **Trivy**: Container vulnerability scanning.
        - **OWASP Dependency Check**: Vulnerabilities in libraries.
        - **SpotBugs & PMD**: Static analysis for security bugs.
        - **Checkstyle**: Code quality and standards.

### Slide 6: Monitoring & Observability
- **Content**: 
    - **Metrics**: Prometheus scraping `/actuator/prometheus`.
    - **Visuals**: Grafana Dashboards showing HTTP request latency, CPU/RAM usage.
    - **Alerts**: Configured for high error rates or database connection drops.
- **Speaker Notes**: Point out how we monitor database writes during high load.

### Slide 7: Centralized Logging
- **Content**: 
    - **Tool**: Dozzle (Real-time log viewer).
    - **Format**: Structured JSON logs (Logback).
    - **Key Events**: "User login failed from IP 192.168.x.x", "Order #123 placed for €599".
- **Speaker Notes**: Demonstrate how structured logs help in debugging production issues without SSHing into servers.

### Slide 8: Scalability
- **Content**: 
    - **Horizontal Scaling**: Adding more instances of the `app` container.
    - **Statelessness**: No session data stored on the filesystem; all state is in PostgreSQL.
    - **Database**: Use of connection pooling (HikariCP) and indexing for fast lookups.

### Slide 9: Lessons Learned
- **Content**: 
    - Migrating from H2 to PostgreSQL taught us about dialect differences and data types.
    - Setting up the "Observability Stack" (Grafana/Prometheus) was a challenge but provided immense value for debugging.
    - Modern web apps are not just code; they are "Code + Infrastructure".

---

## 3. Deployment Diagram (Mermaid)

```mermaid
graph TD
    User((User/Student)) -->|HTTPS| Nginx[Nginx Reverse Proxy]
    subgraph Docker_Network [shop-network]
        Nginx -->|Proxy| App[Spring Boot Application]
        App -->|JDBC| DB[(PostgreSQL Database)]
        Prometheus[Prometheus] -->|Scrape Metrics| App
        Grafana[Grafana] -->|Query| Prometheus
        Dozzle[Dozzle] -->|Read Logs| App
    end
    GitHub[GitHub Actions] -->|Auto Deploy| Render[Render.com Cloud]
```

---

## 4. Technical FAQ (Prepare for these!)

1.  **Why Nginx?** 
    - *Answer*: It acts as a Gateway. It handles SSL termination, static asset caching, and protects the application from direct exposure.
2.  **How do you handle secrets?** 
    - *Answer*: We use environment variables in Render and Docker Compose (loaded from `.env` but not committed to Git).
3.  **What happens if the database goes down?** 
    - *Answer*: We implemented the **Circuit Breaker** pattern (Resilience4j) to prevent the application from crashing and to show a graceful error message.
4.  **How do you scale the database?** 
    - *Answer*: While the app scales horizontally, the database would require vertical scaling or a managed service with read replicas in a high-traffic production scenario.

---

## 5. Live Demo Guide

To make the demo successful:
1.  **Local Access**: Start the services with `docker compose up -d`.
2.  **URLs**:
    - **App**: http://localhost:8081
    - **Logs**: http://localhost:8888
    - **Metrics**: http://localhost:3000
3.  **Scenario**: Perform a "Failed Login" and show it immediately appearing in **Dozzle** in JSON format.


