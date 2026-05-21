# HealthCare System

A comprehensive, microservices-based Health care management system built with Spring Boot

## Architecture Overview

This system follows a **microservices architecture** pattern with the following key characteristics:

- **Event-driven communication** via Apache Kafka
- **Synchronous communication** via REST APIs and gRPC
- **Containerized services** using Docker
- **Resilient design** with circuit breakers and retry mechanisms


### Patient Service Flow

1. **REST API** → API Gateway (JWT validation)
2. **API Gateway** → Patient Service
3. **Patient Service** → PostgreSQL (persistence)
4. **Patient Service** → Redis (caching)
5. **Patient Service** → Kafka (patient events)
6. **Patient Service** → Billing Service (gRPC)
7. **Analytics Service** ← Kafka (event consumption)

### Authentication Service Flow

1. **Login Request** → Auth Service
2. **Auth Service** → PostgreSQL (user validation)
3. **Auth Service** → JWT token generation
4. **API Requests** → API Gateway (JWT validation)
5. **API Gateway** → Target Service
