# CICD-2 RabbitMQ Lab 8

This repository contains a RabbitMQ lab for the CICD-2 module.

---

## Lab 8 - Using Message Queues with RabbitMQ Part 2

This lab uses RabbitMQ, to see how a publish event can reach several queues, or only the queues interested in it.

---
## Repository Structure

```text
cicd2-lab7-rabbitmq/
│
├── app/
│   ├── __init__.py
│   ├── event_listener.py
│   ├── main.py
│   └── worker.py
│
├── .gitignore
├── README.md
├── compose.yaml
└── requirements.txt
```
---
## Lab 8 README Questions
### 1. What is the difference between two consumer sharing one queue and two subscriber queues bound to a fanout exchange.

With a fanout exchange, both queues get their own copy of the same message. While with two consumers sharing a queue, only one of them gets the message. 

### 2. When Analytics was stopped, what happened to its Ready count and to Notification processing?

The ready count increased for Analytics because there was no listener running. Notify had its own queue so it continued to process.

### 3. What is the difference between order.* and order.#? Give an example that matches one but not the other.

order.* matches exactly one, while order.# matches zero or more. For example, order.created.online matches order.# but not order.*

### 4. Why did the event_listener.py program work for different queues without new Python code?

The listener can take a queue name as a arguement, meaning you can just the queue name when running it.

### 5. What is a poison message, and why does dead lettering require a configured route?

A poison message is a message that keeps failing when its keep being processed. A dead letter is configured to know where to send expired messages, instead of continously processing them.

## Screenshots
### Fanout Queues
<img width="1863" height="922" alt="Screenshot 2026-12-04 135506" src="https://github.com/user-attachments/assets/d9b39c01-7bba-449e-8b64-48f9ed6dc6be" />

### Topic Bindings
<img width="1212" height="1457" alt="image" src="https://github.com/user-attachments/assets/d5972df2-3db7-44a0-b559-5a2a6b804f74" />
