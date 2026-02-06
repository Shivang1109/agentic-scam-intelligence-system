# Agentic Scam Intelligence System

An AI-powered agentic honeypot that autonomously engages with suspected scammers and extracts structured scam intelligence for cybercrime monitoring and public safety use cases.

This project was developed as a hackathon concept prototype focusing on proactive scam engagement, intelligence extraction, and risk scoring using an API-first architecture.

---

## 🎯 Problem

Scam attacks across chat, voice, and messaging platforms are increasing rapidly. Most existing systems are passive and only detect scams after damage occurs. There is a need for proactive systems that can safely engage scammers and extract actionable intelligence.

---

## 💡 Solution

The Agentic Scam Intelligence System simulates vulnerable personas and uses an agent state machine to converse with scammers. During interaction, it automatically:

- detects scam signals
- extracts key entities (phone numbers, payment IDs, URLs, fake organizations)
- classifies scam types
- calculates risk scores
- generates structured JSON intelligence reports

---

## 🧠 Core Capabilities

- Agentic scam honeypot conversations
- Persona simulation
- State-machine driven dialogue control
- NLP-based entity extraction
- Scam signal detection
- Scam type classification
- Risk scoring engine
- Structured intelligence report generation
- API-first backend design

---

## 🏗️ Architecture Overview

API Layer → Agent Controller → State Machine → NLP Extraction → Scam Classifier → Risk Scorer → Report Generator → Storage

Detailed architecture and component design are documented in:

- `requirements.md`
- `design.md`

(Generated using Kiro Spec → Design workflow as required by hackathon rules.)

---

## 📄 Included Specification Files

This repository contains the mandatory hackathon artefacts:

- requirements.md — structured functional and non-functional requirements
- design.md — system architecture and detailed design document

Both files were generated using Kiro.

---

## 🚀 Intended Users

- Cybercrime monitoring teams
- Telecom fraud detection units
- Messaging platforms
- Public safety agencies

---

## ⚠️ Status

Specification and design prototype for hackathon submission. Implementation scaffold can be built directly from the provided design document.
