# AI Marketing Content Engine (n8n + OpenAI)

## Overview
This workflow automatically generates marketing content using AI.  
It reads topics from Google Sheets and generates content such as LinkedIn posts, Twitter posts, Instagram captions, and hashtags.

## Tools Used
- n8n
- OpenAI API
- Google Sheets

## Workflow
Topic from Google Sheets → AI Content Generation → Save Generated Content in Google Sheets

## How It Works
1. Marketing topics are stored in a Google Sheet.
2. The workflow reads the topics.
3. OpenAI generates marketing content for each topic.
4. Generated content is saved back into Google Sheets.

## Setup
1. Import the `workflow.json` file into n8n.
2. Configure OpenAI and Google Sheets credentials.
3. Activate the workflow.

## Note
API keys are not included in this repository for security reasons.
