# upi-offline-mesh
Secure offline payment simulator using mesh networking, encryption, and idempotent backend processing
# 🚀 UPI Offline Mesh — Secure Deferred Payment Simulator

A Spring Boot–based backend that simulates **offline UPI-style payments** using a **Bluetooth-like mesh network**.

This project demonstrates how transactions can be securely transmitted through **untrusted intermediaries** and settled later when connectivity is restored.

---

## 📌 Problem Statement

Traditional UPI systems require internet connectivity.
But what if users are in **low or zero network zones** (basements, rural areas, disasters)?

This project explores a solution:

> 💡 *Can payments be securely routed offline and settled later?*

---

## 🧠 Solution Overview

This system introduces a **mesh-based deferred payment model**:

1. 📤 Sender creates an encrypted transaction
2. 📡 Packet propagates across nearby devices (mesh network)
3. 🌐 A bridge node with internet uploads it
4. 🏦 Backend validates and settles the transaction

---

## 🏗️ Architecture

```
Sender Device (Offline)
        │
        ▼
Encrypted Payment Packet
        │
        ▼
Mesh Network (Device-to-Device Gossip)
        │
        ▼
Bridge Node (Gets Internet)
        │
        ▼
Spring Boot Backend
        │
        ▼
Decrypt → Validate → Deduplicate → Settle
```

---

## 🔐 Key Features

### 1. End-to-End Security

* Hybrid encryption:

  * **RSA-OAEP** → encrypts AES key
  * **AES-256-GCM** → encrypts payload
* Ensures:

  * Confidentiality
  * Integrity (tamper detection)

---

### 2. Idempotent Transaction Processing

* Prevents duplicate settlements
* Uses:

  * Atomic `putIfAbsent()` (ConcurrentHashMap)
* Guarantees:

  * ✅ Exactly-once processing
  * ❌ Duplicate packets dropped

---

### 3. Replay Attack Protection

* Timestamp validation (24-hour window)
* Unique nonce per transaction

---

### 4. Mesh Network Simulation

* Virtual devices simulate:

  * Bluetooth-style communication
  * Gossip protocol
* Packet TTL ensures controlled propagation

---

### 5. Concurrent-Safe Backend Pipeline

Processing flow:

```
Receive Packet
   ↓
SHA-256 Hash
   ↓
Idempotency Check
   ↓
Decrypt Payload
   ↓
Validate Freshness
   ↓
Settle Transaction
```

---

## 🛠️ Tech Stack

* **Backend:** Spring Boot (Java 17)
* **Database:** H2 (in-memory)
* **Concurrency:** Java ConcurrentHashMap
* **Security:** RSA + AES-GCM
* **Build Tool:** Maven Wrapper
* **Testing:** JUnit (Concurrency tests)

---

## ▶️ How to Run

### Prerequisites

* JDK 17+

### Start Application

**Windows:**

```
mvnw.cmd spring-boot:run
```

**Mac/Linux:**

```
./mvnw spring-boot:run
```

---

### Open Dashboard

```
http://localhost:8080
```

---

## 🎮 Demo Flow

1. **Inject Payment**

   * Simulates sender creating transaction

2. **Run Gossip**

   * Packet spreads across mesh

3. **Flush Bridges**

   * Internet-enabled node uploads packet

4. **Observe Settlement**

   * Check balances and transaction ledger

---

## 🧪 Testing

Run all tests:

```
mvnw.cmd test
```

### Key Test Cases

* ✅ Encryption/Decryption correctness
* ✅ Tampered packet rejection
* ✅ Concurrent duplicate handling

---

## 📡 API Endpoints

| Method | Endpoint             | Description              |
| ------ | -------------------- | ------------------------ |
| GET    | `/api/accounts`      | View balances            |
| GET    | `/api/transactions`  | Recent transactions      |
| POST   | `/api/demo/send`     | Inject payment           |
| POST   | `/api/mesh/gossip`   | Run mesh propagation     |
| POST   | `/api/mesh/flush`    | Upload via bridge        |
| POST   | `/api/bridge/ingest` | Production ingestion API |

---

## ⚠️ Limitations (Honest Discussion)

This is a **simulation**, not a production payment system.

* ❌ No real balance verification offline
* ❌ Possible double-spending before settlement
* ❌ Bluetooth constraints in real devices
* ❌ No real banking integration

---

## 🔮 Future Improvements

* Redis-based distributed idempotency
* PostgreSQL for persistent storage
* Docker + CI/CD pipeline
* Real BLE integration (Android)
* Integration with banking APIs

---



## 👨‍💻 Author

Rachita Chatterjee

---

## ⭐ Why This Project Matters

This project demonstrates:

* Distributed system thinking
* Secure system design
* Concurrency handling
* Real-world payment challenges

---


