# AI Lead Follow-Up & CRM Agent

## Overview
An n8n AI agent demo designed to qualify business inquiries, prioritize sales leads and support personalized follow-up using Google Gemini and Google Sheets.

## Features
- Extract lead details from supplied inquiry text.
- Classify leads as Hot, Warm or Cold based on budget, urgency and project clarity.
- Generate personalized follow-up drafts for Hot and Warm leads.
- Maintain Master Leads and Cold Leads lists in Google Sheets.
- Return structured qualification results, including score, reasoning and reply requirements.

## Technology Stack
- n8n AI Agent and n8n Chat
- Google Gemini 2.5 Flash
- Google Sheets (two append tools)
- Gmail (demo send tool)

## Intended Agent Flow
1. Submit a sample business inquiry through chat.
2. Analyze and classify the lead.
3. Generate structured qualification results and a reply draft where appropriate.
4. Record lead details in the relevant CRM sheet.

## Setup
1. Import the agent configuration into a compatible n8n agent environment.
2. Connect your own model, Gmail and Google Sheets credentials.
3. Create a spreadsheet with Master Leads and Cold Leads tabs and select it in both tools.
4. Configure column mappings to match the agent output and sheet headers.
5. Replace the placeholder Gmail recipient with an authorized test address and review the fixed demo subject and message before enabling sends.
6. Test using fictional lead data.

## Current Scope and Limitations
This is a portfolio demo, not a production deployment. The export includes chat input, a fixed-message Gmail send tool and two Google Sheets append tools. Automatic incoming email ingestion, dynamic email sending, Slack notifications and Calendly booking links are not configured in this export, although some are described in the agent instructions. Sheet mappings and routing require testing. No live execution or import verification has been performed on the public copy.

## Business Value
Designed to reduce manual lead review, organize sales inquiries and support consistent follow-up prioritization.

## Privacy
Account-specific credential references, private spreadsheet links and the original recipient address have been removed or replaced in the public configuration. Use fictional data in public demos.
