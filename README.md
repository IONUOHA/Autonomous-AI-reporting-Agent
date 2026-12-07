# Autonomous-AI-reporting-Agent
# Autonomous AI Workflow & Reporting Agent

A self-hosted, containerized AI agent built with **n8n**, **Docker**, and **Google Gemini** that automates real-time data retrieval, natural-language synthesis, and multi-recipient email reporting.

![Workflow Architecture](architecture.png)

## Overview
Designed to eliminate repetitive manual lookups and reporting tasks, this workflow combines scheduled triggers with conversational AI memory and external REST APIs to deliver structured, actionable briefings on demand or on an automated daily schedule.

## Key Capabilities
- **Dual-Trigger Execution:** Supports both automated daily cron scheduling and interactive natural-language chat queries.
- **Autonomous Tool Orchestration:** Uses an LLM-powered agent (`Google Gemini`) to dynamically parse user intent, fetch live external API data, and populate email parameters (`To`, `Subject`, `Body`) without hard-coded templates.
- **Conversational Memory:** Maintains session-level context across multi-turn interactions.
- **Containerized Deployment:** Self-hosted locally via Docker with persistent volume storage (`n8n_data`) for workflow durability.

## Tech Stack
- **Orchestration Engine:** n8n (Self-Hosted)
- **Containerization:** Docker & Docker Volumes
- **LLM:** Google Gemini API
- **Integrations:** OpenWeatherMap REST API, Gmail OAuth2 API

## How to Import
1. Download `ai-weather-reporting-agent.json` from this repository.
2. In your n8n instance, open a new workflow, click **`...`** -> **Import from File**, and select the JSON file.
3. Attach your own **Google Gemini**, **OpenWeatherMap**, and **Gmail OAuth2** credentials to the respective nodes.
