# Sujeth AI 🤖

A personal AI assistant built with Java, Spring Boot and Spring AI, running a local Llama model through Ollama. No paid API needed.

## Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 3, Spring AI
- **LLM runtime:** Ollama (Llama 3.2, runs locally)
- **Database:** PostgreSQL + pgvector (planned)
- **Security:** Spring Security + JWT (planned)
- **DevOps:** Docker, Docker Compose (planned)

## Roadmap

- [x] **Step 1:** Project setup (Spring Boot, Ollama, GitHub)
- [ ] **Step 2:** Basic chat API with validation and error handling
- [ ] **Step 3:** Streaming responses (SSE) and chat UI
- [ ] **Step 4:** Conversation memory
- [ ] **Step 5:** Save chats in PostgreSQL
- [ ] **Step 6:** Document chat with RAG (PDF upload, embeddings, citations)
- [ ] **Step 7:** Tool calling (calculator, date/time, web search, reminders)
- [ ] **Step 8:** Login and security (JWT)
- [ ] **Step 9:** Tests, logging and usage dashboard
- [ ] **Step 10:** Docker setup, architecture diagram and demo video

## Prerequisites

- JDK 21
- [Ollama](https://ollama.com) installed
- Maven (or use the included `mvnw` wrapper)

## Getting Started

1. Pull the model:
   ```bash
   ollama pull llama3.2
   ```
2. Clone this repo:
   ```bash
   git clone https://github.com/Sujeth12/sujeth-ai.git
   cd sujeth-ai
   ```
3. Run the app:
   ```bash
   ./mvnw spring-boot:run
   ```

## Author

**Sujeth**: [GitHub](https://github.com/Sujeth12)