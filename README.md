# TO-BE_Brazil-Top-Three-Bank_Planned-Pipeline_SDLC
BobLucena Team: TO-BE Brazil-Top-Three-Bank DevOps Planned Pipeline Workflow SDLC

Prototype developed for the **IBM Code Hackathon**, presenting the **TO-BE** (future state) design of the SDLC workflow for the mainframe deployment pipeline of one of Brazil's top three banks, focused on the **Planned Pipeline**.

## 💡 Motivation

The **AS-IS** pipeline (current state) is highly error-prone: it relies on 13+ manual transitions, multiple human approvers, a rigid AUDIT + FREEZE cycle, and fully manual conflict-resolution steps — resulting in a slow, failure-prone process.

This prototype demonstrates how a **TO-BE** redesign, driven by maximum automation, shift-left quality, and policy-driven error handling, can reduce delivery cycle time by roughly **60%**, with only **3 human actions** across the entire flow.

## 🎯 What the prototype solves

- Eliminates manual environment promotions by automating all state transitions through quality gates.
- Replaces the manual AUDIT + FREEZE mechanism with an automated immutability lock service.
- Automates CHG (TRACK) validation and non-breaking conflict resolution.
- Moves the quality check (Hexavision) to the start of the process (pre-commit), before any package enters the pipeline.
- Logs structured pass/fail events to Jira for full traceability and audit.

## 🛠️ Technology used

- **IBM Bob** — Agentic AI used to generate, review, and refine the TO-BE workflow prototype (architecture, documentation, and visual artifacts).

## 🎥 Demo

This repository contains a **video demonstration** showing how the prototype was built with IBM Bob, from mapping the AS-IS flow to the final TO-BE design.

> 📹 *[Video link to be added here]*

## 📂 Repository contents

- AS-IS flow diagram
- TO-BE flow diagram (Planned Pipeline)
- TO-BE SDLC specification
- Summary of new software packages / integrations required for the TO-BE state
- Video demonstration of the prototype's creation

## 👤 Author

Roberto — COBOL/mainframe developer, individual submission to the IBM Code Hackathon.

---
*Prototype built with the support of IBM Bob.*
