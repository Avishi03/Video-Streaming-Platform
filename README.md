# 🎬 Scalable Video Streaming Platform

A scalable video streaming backend inspired by modern platforms like YouTube, built using **FastAPI, PostgreSQL, Redis, and AWS**.

This project demonstrates a production-style architecture supporting video uploads, authentication, asynchronous processing, adaptive bitrate streaming, and CDN-based content delivery.

---

## 🚀 Architecture Overview

The system follows a scalable, service-oriented backend architecture:

1. **Authentication Service**
   - AWS Cognito-based authentication
   - Access & Refresh token management
   - Secure HMAC-SHA256 secret hash generation

2. **API Backend (FastAPI)**
   - User management
   - Video metadata management
   - Presigned URL generation for secure uploads
   - Paginated video retrieval
   - Redis caching for performance optimization

3. **Storage & Processing**
   - AWS S3 for object storage
   - S3 Event Notifications
   - SQS queue for asynchronous processing
   - Consumer microservice polling SQS
   - FFmpeg-based transcoding service
   - Adaptive bitrate streaming (HLS / MPEG-DASH)

4. **Deployment & Delivery**
   - Dockerized services
   - AWS ECR for image storage
   - AWS ECS for container orchestration
   - CloudFront CDN for global content delivery

---

## 🛠 Tech Stack

### Backend
| Technology | Role |
|---|---|
| FastAPI | REST API framework |
| SQLAlchemy | ORM |
| PostgreSQL | Primary database |
| Redis | Caching layer |

### Cloud & Infrastructure
| Service | Role |
|---|---|
| AWS S3 | Object storage |
| AWS SQS | Async messaging queue |
| AWS ECS | Container orchestration |
| AWS ECR | Container image registry |
| AWS Cognito | Authentication |
| AWS CloudFront | CDN / content delivery |

### DevOps & Video Processing
| Tool | Role |
|---|---|
| Docker / Docker Compose | Local & cloud containerization |
| FFmpeg | Video transcoding |
| HLS / MPEG-DASH | Adaptive streaming protocols |

---

## 🔐 Authentication Flow

- User signup & login via AWS Cognito
- HMAC-SHA256-based Secret Hash validation
- Access & Refresh token handling
- Auth state persistence using secure cookies
- Token-based API protection

---

## 📦 Core Backend Features

### 1️⃣ Video Upload Flow

1. API generates a **Presigned S3 URL**
2. Client uploads video directly to S3 (bypasses backend)
3. Metadata stored in PostgreSQL
4. S3 event triggers SQS notification
5. Consumer service picks up and processes the video

### 2️⃣ Asynchronous Processing

- SQS queue decouples upload from processing
- Consumer microservice continuously polls SQS
- FFmpeg transcodes video into multiple resolutions
- HLS/DASH segments and manifests generated
- Processing status updated in the database

### 3️⃣ Adaptive Bitrate Streaming

- Multiple bitrate versions generated per video
- HLS/DASH manifests created for client-side adaptation
- CloudFront serves optimized content with low latency globally

### 4️⃣ Caching Layer

- Redis caches frequently accessed video metadata
- Reduces direct database hits
- Improves API response latency at scale

---

## 🗄 Database Design

PostgreSQL schema covers:
- **Users** — identity and authentication metadata
- **Videos** — titles, descriptions, upload status, S3 references
- **Processing Status** — transcoding progress per video
- **View Tracking** — view counts and engagement data

Indexes applied on Video ID, User ID, and Creation Timestamps for efficient feed retrieval and search.

---

## ⚡ Scalability Design Decisions

| Decision | Benefit |
|---|---|
| Stateless REST APIs | Enables horizontal scaling |
| Presigned URL uploads | Reduces backend bandwidth load |
| Async SQS processing | Decouples upload from transcoding |
| Containerized ECS deployment | Scalable, portable, cloud-native |
| CloudFront CDN | Global low-latency delivery |
| Redis caching | Reduces DB load for hot data |

---

## 🐳 Running Locally

### Prerequisites

- Docker & Docker Compose
- PostgreSQL (via Docker)
- Redis (via Docker)

### Start the Backend

```bash
docker-compose up --build
```

Backend available at: `http://localhost:8000`

---

## ☁️ Deployment (AWS)

1. Push Docker image to **ECR**
2. Deploy service via **ECS**
3. Configure **S3** bucket policies
4. Set up **SQS** queue & event notifications
5. Configure **CloudFront** distribution

---

## 📊 Key Engineering Concepts Demonstrated

- REST API Design
- Token-based Authentication (Cognito + HMAC-SHA256)
- Microservice Communication via SQS
- Asynchronous Video Processing
- Adaptive Bitrate Streaming (HLS/MPEG-DASH)
- CDN Integration for Global Delivery
- Caching & Performance Optimization
- Containerized Cloud Deployment (Docker + ECS)

---

## 🎯 Future Improvements

- Monitoring & observability (Prometheus / Grafana)
- Auto-scaling ECS tasks based on queue depth
- Advanced video recommendation system
- Video analytics dashboard

---

## 👤 Author

**Avishi Agrawal**  
B.Tech — Data Science & Artificial Intelligence  
IIIT Dharwad
