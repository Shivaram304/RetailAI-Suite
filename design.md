# Technical Design Document: RetailAI Suite

## 1. System Philosophy: "Reliable AI for Bharat"
RetailAI Suite follows a **Decoupled Backend-for-Frontend (BFF)** architecture, designed for high availability and low-latency performance in the diverse Indian digital landscape.

## 2. System Architecture Overview

The RetailAI Suite is built on a **Modular Micro-Services Layer** pattern designed for horizontal scalability and high reliability:

1.  **Frontend (Client Layer)**: A high-performance **React (Vite)** dashboard utilizing **Tailwind CSS** for a responsive, "Bharat-first" mobile-optimized experience. Secure communication is managed via **Axios** with **JWT-based stateless authentication**.

2.  **API Gateway (Application Layer)**: A robust **Flask (Python)** gateway that orchestrates requests between modular intelligence services:
    *   **Intelligence Core**: Dedicated engines for **Regional Trend Discovery**, **Saree/Demand Prediction**, and **Sentiment Analysis**.
    *   **Generation Core**: A multimodal pipeline that synthesizes text, images, and cinema-quality videos.
    *   **Social Controller**: A unified interface that manages platform-specific payload requirements and media sanitization.

3.  **AI Orchestration & Reliability**: A custom **Fail-Safe Orchestrator** manages diverse AI providers (Google Gemini, Groq/Llama 3, PixVerse). It implements intelligent load-balancing and real-time fallbacks to ensure the platform remains online during high-traffic retail events.

4.  **Data & Integration (External Layer)**: Uses an **SQLAlchemy ORM** to manage user data across **SQLite** (development) or **PostgreSQL** (production). Integration with the global **Ayrshare Hub** enables seamless one-click publishing to Twitter, LinkedIn, and Instagram.

## 3. Core Technical Innovations:

### 3.1 The "Fail-Safe" Orchestration Pattern
To ensure the platform never fails during high-traffic events (e.g., Diwali shopping peaks), we implemented a multi-provider fallback system:
* **Primary Path**: High-reasoning requests routed to **Google Gemini**.
* **Fallback Path**: If rate limits or latencies are detected, the system reroutes to **Groq (Llama 3)**.
* **Result**: Enterprise-grade reliability for small retailers with zero technical overhead.

### 3.2 Production-Ready Media Sanitization
Social media APIs (like Ayrshare/LinkedIn) are hypersensitive to media formats. Our `Media Sanitization` layer:
* Handles relative-to-absolute URL conversion dynamically.
* Validates public accessibility of AI-generated videos/images before payload submission.
* Implements public sample fallbacks to prevent platform-level "Blockers" for retailers.

### 3.3 ONDC Readiness & Scalability
* **Modular Services**: Each intelligence and generation module is decoupled, allowing the suite to serve as a plug-and-play marketing layer for **ONDC** (Open Network for Digital Commerce) sellers.
* **Stateless Auth**: Uses JWT for scalable, secure user sessions across EC2/ECS clusters.

## 4. Data Security & Ethics
* **Multi-Tenant Isolation**: Retailers' sales data and insights are strictly isolated per `user_id`.
* **Safety Filters**: Mandatory system-prompt wrappers ensure AI content remains culturally sensitive and "Brand Safe" for the Indian context.
* **Human-in-the-Loop**: The design prioritizes human final approval, ensuring the AI remains a partner, not a replacement.

## 5. Deployment Strategy
* **Media Assets**: Hosted on **AWS S3** with secure, temporary signed URLs.
* **Database**: Evolution from SQLite to **AWS RDS (PostgreSQL)** for production scaling.
* **API Security**: Flask-Limiter and custom rate-balancing at the orchestrator level.
