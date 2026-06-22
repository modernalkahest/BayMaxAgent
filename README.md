# 🤖 Baymax Agent

An AI companion inspired by Baymax from *Big Hero 6*, designed to provide supportive, empathetic, and proactive assistance while preserving user privacy.

---

## Overview

Baymax Agent is a multi-agent AI system that combines memory, emotional understanding, planning, and external tools to create an experience that feels more like a caring companion than a traditional chatbot.

The system is designed around six pillars:

- 🧠 Personality
- 📚 Memory
- ❤️ Emotional Awareness
- 📝 Planning
- 🔧 Actions and Tools
- 🌎 Physical World Integration

---

# Features

## Conversational Personality

- Calm and supportive interactions
- Non-judgmental responses
- Encouraging tone
- Safety-focused behavior
- Context-aware conversations

---

## Long-Term Memory

Remembers:

- Preferences
- Goals
- Habits
- Important events
- Previous conversations

Supports:

- Short-term memory
- Long-term semantic memory
- Profile memory

---

## Emotional Understanding

Detects conversational signals such as:

- Stress
- Frustration
- Sadness
- Confidence
- Burnout

Adapts responses based on the user's emotional state.

---

## Multi-Agent Architecture

### Health Agent

Responsible for:

- Nutrition
- Sleep
- Exercise
- Symptom support

### Emotional Support Agent

Responsible for:

- Stress
- Burnout
- Mental well-being

### Knowledge Agent

Responsible for:

- Document retrieval
- Knowledge base access
- RAG workflows

### Scheduler Agent

Responsible for:

- Tasks
- Habits
- Reminders

### Action Agent

Responsible for:

- Calendar
- Email
- Notifications
- External APIs

---

## Proactive Support

Baymax Agent can provide suggestions based on:

- Sleep history
- User habits
- Emotional patterns
- Calendar events
- Wearable device data

Example:

> You slept only 5 hours last night. Would you like a lighter workout today?

---

## Voice Support

Future capabilities:

- Speech-to-text
- Real-time conversations
- Text-to-speech responses

---

## Vision Support

Future capabilities:

- Meal recognition
- Exercise posture analysis
- Medication label reading

---

## Physical Integration

Future hardware support:

- Raspberry Pi
- NVIDIA Jetson
- Cameras
- Microphones
- Smart home devices

---

# Architecture

```text
                     Baymax Agent
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
  Memory Engine     Emotion Engine     Planning Engine
        │                  │                  │
 Vector Store        Mood Detection      Task Manager
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                   Orchestrator Agent
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
 Health Agent        Knowledge Agent      Action Agent
      │                    │                    │
 Wearables               RAG           Calendar / Email
```

---

# Technology Stack

## Framework

- LangGraph

## Backend

- FastAPI

## Memory

- SQLite
- PostgreSQL
- pgvector
- FAISS

## LLMs

- GPT-5
- GPT-5-mini

## Structured Outputs

- Pydantic

## Observability

- LangSmith

## Voice

- OpenAI Realtime API
- ElevenLabs

## Vision

- OpenCV
- YOLO
- GPT-4o Vision

---

# System Pipeline

```text
User
 ↓
Speech/Text Input
 ↓
Emotion Detection
 ↓
Memory Retrieval
 ↓
Intent Routing
 ↓
Planner
 ↓
Agent Execution
 ↓
Response Generation
 ↓
Voice/Text Output
```

---

# Future Roadmap

## Phase 1

- [ ] Conversational personality
- [ ] Memory system
- [ ] Basic tool calling

## Phase 2

- [ ] Emotion detection
- [ ] Multi-agent orchestration
- [ ] Long-term memory

## Phase 3

- [ ] Voice conversations
- [ ] Proactive recommendations
- [ ] Calendar and email integration

## Phase 4

- [ ] Vision capabilities
- [ ] Wearable integrations
- [ ] Smart home support

## Phase 5

- [ ] Physical robot integration
- [ ] Raspberry Pi deployment
- [ ] Jetson-powered autonomous companion

---

# Guiding Principle

> "My function is to help people."

Baymax Agent aims to create an AI companion that prioritizes empathy, well-being, and trust while maintaining privacy and user control.

---

## License

MIT License