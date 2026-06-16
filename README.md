# RabbitMQ + C# Learning Project

## Overview

This project is a simple learning exercise designed to understand how **RabbitMQ** works in a **.NET Minimal API** application.

The goal is to build a small event-driven system where an API publishes messages to RabbitMQ and a background worker consumes and processes those messages asynchronously.

This project focuses on the core concepts that are commonly used in real-world applications:

* Message publishing
* Message consumption
* Queue management
* JSON serialization
* Dependency Injection
* Background processing
* Manual acknowledgements (ACK)

---

## Technologies

* .NET 8 (or latest stable version)
* ASP.NET Core Minimal API
* RabbitMQ
* RabbitMQ Management UI
* Docker & Docker Compose
* C#

---

## Architecture

```text
+------------------+
|    Minimal API   |
+------------------+
          |
          | Publish
          v
+------------------+
|     RabbitMQ     |
+------------------+
          |
          | Consume
          v
+------------------+
|  Worker Service  |
+------------------+
```

---

## Project Structure

```text
RabbitMqLearning/
│
├── Api/
│   ├── Endpoints
│   ├── Services
│   └── Models
│
├── Worker/
│   ├── Consumers
│   └── Services
│
└── docker-compose.yml
```

---

## Functional Requirements

### 1. RabbitMQ Setup

Create a Docker Compose configuration that runs:

* RabbitMQ
* RabbitMQ Management UI

Required ports:

```text
5672  -> RabbitMQ
15672 -> Management UI
```

The management dashboard should be accessible through:

```text
http://localhost:15672
```

---

### 2. Create a Minimal API

The API must expose an endpoint:

```http
POST /messages
```

Request body:

```json
{
  "text": "Hello RabbitMQ"
}
```

Responsibilities:

* Validate the request.
* Serialize the payload to JSON.
* Publish the message to RabbitMQ.
* Return HTTP 202 Accepted.

Expected response:

```json
{
  "message": "Message queued successfully"
}
```

---

### 3. Define the Message Contract

Create a shared contract:

```csharp
public record MessageDto(string Text);
```

This contract must be used by both:

* Publisher (API)
* Consumer (Worker)

---

### 4. Create a Worker Service

The worker must:

* Connect to RabbitMQ.
* Listen to the configured queue.
* Deserialize incoming messages.
* Log the received message to the console.

Example output:

```text
[INFO] Message received:
Hello RabbitMQ
```

---

### 5. Implement Manual ACK

The consumer must:

1. Receive the message.
2. Process it.
3. Send a manual acknowledgement.

Flow:

```text
Receive Message
       |
       v
Process Message
       |
       v
Send ACK
```

Expected behavior:

* If processing succeeds → ACK is sent.
* If processing fails → ACK is not sent.
* RabbitMQ should be able to redeliver the message.

---

## Bonus Requirements

### 6. Order Processing Scenario

Replace the simple text message with an order event.

Contract:

```csharp
public record OrderCreated(
    Guid Id,
    string Product,
    int Quantity);
```

New endpoint:

```http
POST /orders
```

Request:

```json
{
  "product": "Laptop",
  "quantity": 2
}
```

Worker output:

```text
Processing Order

Order Id: 123...
Product: Laptop
Quantity: 2
```

---

### 7. Logging

Add structured logging for:

* Published messages
* Consumed messages
* Processing errors

---

### 8. Error Handling

Implement basic error handling:

* Invalid payloads
* RabbitMQ connection failures
* Deserialization errors

---

### 9. Configuration

Store RabbitMQ settings in configuration files.

Example:

```json
{
  "RabbitMq": {
    "Host": "localhost",
    "Port": 5672,
    "UserName": "guest",
    "Password": "guest",
    "QueueName": "messages"
  }
}
```

---

## Learning Objectives

After completing this project, you should understand:

* What RabbitMQ is and when to use it.
* The difference between synchronous and asynchronous communication.
* How producers and consumers interact.
* How queues work.
* Why acknowledgements are important.
* How to build a simple event-driven architecture using .NET.

---

## Success Criteria

The project is considered complete when:

* RabbitMQ runs successfully in Docker.
* The API publishes messages to a queue.
* The Worker consumes messages from the queue.
* Messages are acknowledged manually.
* Messages are visible in RabbitMQ Management UI.
* The Worker logs processed messages to the console.

---

## Future Improvements

Once the basic implementation is complete, consider adding:

* Multiple consumers
* Exchanges (Direct, Fanout, Topic)
* Dead Letter Queues (DLQ)
* Retry policies
* Distributed tracing
* Message versioning
* Integration tests
* Containerized deployment with Docker Compose

This project intentionally keeps the scope small to focus on understanding RabbitMQ fundamentals before moving to more advanced messaging patterns.
