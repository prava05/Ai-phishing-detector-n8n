# AI-Driven Phishing Detection & Attachment Enrichment (n8n)

## Overview
This project demonstrates an end-to-end SOAR-style phishing detection workflow built using **n8n** and **local LLM (Ollama)**.

The automation:
- Monitors unread Gmail messages
- Uses an AI agent to classify phishing
- Extracts and hashes email attachments
- Enriches hashes via VirusTotal
- Applies risk-based decisioning
- Sends automated notifications

## Architecture
- **Email Source:** Gmail (Unread messages)
- **AI Engine:** Ollama (Local LLM)
- **SOAR Platform:** n8n
- **Threat Intel:** VirusTotal API
- **Hashing:** SHA-256

## Workflow Logic
1. Fetch unread Gmail emails
2. Clean and normalize email data
3. AI Agent classifies email as phishing or benign
4. If phishing:
   - Fetch full message
   - Download attachment
   - Generate SHA-256 hash
   - Enrich hash using VirusTotal
5. Risk-based branching:
   - High risk → Quarantine & notify
   - Low risk → Alert only
6. Workflow ends with clear execution paths

## Key Features
- AI-assisted phishing detection
- Attachment hash extraction
- Threat intelligence enrichment
- Conditional branching (SOAR logic)
- Fully automated response

## Screenshots
See `/screenshots` folder.

## How to Import
1. Open n8n
2. Import workflow JSON
3. Configure Gmail & VirusTotal credentials
4. Start workflow

## Disclaimer
For learning and demonstration purposes only.
