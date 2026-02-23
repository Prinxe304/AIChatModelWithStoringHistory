# Spring AI Chat Backend

A Spring Boot REST API that integrates with Groq's LLaMA model via Spring AI, 
supporting multi-turn conversations with per-session chat history.

## Tech Stack

- Java 21
- Spring Boot 4
- Spring AI 2.0.0-M2
- Groq API (LLaMA 3.3 70B)

## Features

- Multi-turn conversation with memory
- Per-session chat history isolation
- REST API with CORS support
- System prompt configuration

## Endpoints

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| POST | `/ai/chat` | `{ "sessionId": "abc", "question": "Hi" }` | Send message |
| DELETE | `/ai/chat/{sessionId}` | — | Clear history |

## Setup

1. Clone the repo
2. Set your Groq API key:
```
   export API_KEY=your_groq_api_key
```
3. Run:
```
   ./mvnw spring-boot:run
```

## Example
```bash
curl -X POST http://localhost:8080/ai/chat \
  -H "Content-Type: application/json" \
  -d '{"sessionId": "user1", "question": "What is Spring Boot?"}'
```

Response:
```json
{
  "sessionId": "user1",
  "answer": "Spring Boot is a framework that simplifies..."
}
```
