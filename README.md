# AI-Powered Learning Path Generator

## Project Overview
The AI-Powered Learning Path Generator is an automation-based application developed using n8n and Google Gemini AI. It helps users generate personalized learning paths based on their learning goals and interests.

## Technologies Used
- n8n – Workflow Automation
- Google Gemini AI – AI-powered learning path generation
- HTTP Request – API integration
- SerpAPI – Web search integration
- Google Docs – Document creation and updating
- Google Calendar – Event scheduling

## Workflow Features
- Accepts user input through a chat trigger.
- Uses Google Gemini AI to generate personalized learning paths.
- Integrates web search to retrieve relevant learning resources.
- Automatically creates learning documents in Google Docs.
- Updates existing learning documents.
- Creates learning schedule events in Google Calendar.

## Workflow Architecture
Chat Trigger → AI Agent → Google Gemini Chat Model → HTTP Request / Google Docs / Google Calendar

## How to Use
1. Download the workflow JSON file.
2. Import it into your n8n instance.
3. Configure the required Google Gemini, SerpAPI, Google Docs, and Google Calendar credentials.
4. Activate or publish the workflow as required.
5. Open the chat and enter your learning goal.

## Note
API credentials are not included. Users must configure their own credentials before running the workflow.
