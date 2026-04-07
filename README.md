# Patient Management System (Microservices)

A high-performance, event-driven healthcare management system built with a microservices architecture. This system streamlines patient lifecycle management, real-time billing, and distributed analytics through seamless inter-service communication.

---

## 🏗️ Architecture Overview

The project is designed with a **Microservices Architecture** to ensure scalability, fault tolerance, and clear domain separation. It features both synchronous (gRPC) and asynchronous (Kafka) communication patterns.

### 🧩 Services
1.  **Patient Service**:
    *   Core service for managing patient records (CRUD) and lifecycle.
    *   Orchestrates cross-service workflows: triggers billing account creation and analytics events.
2.  **Billing Service**:
    *   Handles financial accounts and billing operations.
    *   Exposes a high-performance **gRPC server** for internal service requests.
3.  **Analytics Service**:
    *   Consumes domain events via **Kafka** for real-time reporting and distributed log tracking.

---

## 🛠️ Technology Stack

| Category | Technology |
| :--- | :--- |
| **Language** | Java 21 |
| **Framework** | Spring Boot 3.x |
| **Inter-Service Sync** | gRPC / Protocol Buffers (Protobuf) |
| **Inter-Service Async** | Apache Kafka |
| **Persistence** | PostgreSQL (with Spring Data JPA) |
| **API Documentation** | Swagger UI / SpringDoc OpenAPI |
| **Build Tool** | Maven 3.x |
| **Utilities** | Lombok, MapStruct |

---

## 🚀 Getting Started

### 1️⃣ Prerequisites
- **JDK 21** installed.
- **Maven 3.x** installed.
- **PostgreSQL** instance running.
- **Apache Kafka** & Zookeeper (or KRaft) running.

### 2️⃣ Database Setup
Create the required databases in your PostgreSQL instance:
```sql
CREATE DATABASE patient_db;
CREATE DATABASE billing_db;
```

### 3️⃣ Generating gRPC Stubs
Navigate to each service directory and run:
```bash
mvn compile
```
*This generates the Java classes from `.proto` files located in the `src/main/proto` directory.*

### 4️⃣ Running the Services
Start each service independently from their respective directories:
```bash
# In patient-service, billing-service, and analytics-service
mvn spring-boot:run
```

---

## 🔌 API Testing

Each service provides built-in API documentation and test samples:
- **Swagger UI**: Access via `http://localhost:<port>/swagger-ui/index.html` (port 8081 for patient-service).
- **HTTP Client**: Sample requests are provided in the `/api-request/` folder for IntelliJ or VS Code HTTP clients.

---

## 📁 Project Structure

```text
Patient-management/
├── patient-service/       # Patient lifecycle, appointments & Kafka producer
├── billing-service/       # gRPC server for financial operations
├── analytics-service/     # Kafka consumer for event tracking
├── grpc-requests/         # Proto definitions & gRPC test captures
└── api-request/           # Raw .http files for manual testing
```

## 🎯 Key Workflows

### Patient Registration Flow:
1.  **REST Request**: Client sends a JSON request to `PatientController`.
2.  **JPA Persistence**: Patient info is saved to PostgreSQL.
3.  **gRPC Call**: `PatientService` calls `BillingService` via gRPC to instantly create a synchronized billing account.
4.  **Kafka Event**: A `PATIENT_CREATED` event is dispatched to the Kafka cluster for the `AnalyticsService` to process.

---

## 🛡️ License
Distributed under the MIT License. See `LICENSE` for more information.
