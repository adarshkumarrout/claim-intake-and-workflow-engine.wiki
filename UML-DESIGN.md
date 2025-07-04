🧭 High-Level UML System Architecture

Users:

Customer → interacts with API Gateway (via web or mobile)

Internal Users (Adjusters/Admins) → interact via internal UI

API Gateway:

Routes requests to appropriate microservices

Microservices:

Claims Service

Handles claim submission, retrieval, updates, and deletion

Communicates with Workflow Service

Workflow Service

Uses Drools rules engine

Manages claim status transitions and validation logic

Notification Service

Listens for status changes

Sends Email (default) and optional SMS notifications

Data Layer:

MySQL database (shared or per-service schemas)

Stores claims, workflow status, user info, audit trails

Observability Layer:

Prometheus + Grafana: metrics (e.g., claim volume, latency)

ELK Stack (Elasticsearch, Logstash, Kibana): log aggregation

Spring Boot Actuator: service health endpoints

CI/CD:

Jenkins or GitHub Actions

Docker-based builds

Infrastructure as Code (Terraform, Ansible)

🔁 Data/Service Flow:
Customer → API Gateway → Claims Service → Workflow Service → Notification Service → MySQL
↔ Internal Users interact with Claims + Workflow Services via API/UI
↔ Observability services monitor all microservices