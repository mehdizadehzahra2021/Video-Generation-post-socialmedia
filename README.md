Video Generation Automation with n8n, Telegram & Gemini
Overview
This project is an AI-powered video generation automation workflow built with n8n. It integrates Telegram with Google’s Gemini API to automate parts of the video creation process and support social media publishing workflows.

The goal is to create a streamlined workflow that reduces manual effort in content creation and helps prepare video content for social media platforms.

Features
• Telegram Bot Integration: Provides a Telegram-based interface for interacting with the workflow.
• AI Integration: Uses Google’s Gemini API for AI-powered content generation tasks.
• Workflow Automation: Connects multiple steps into an automated pipeline using n8n.
• Social Media Publishing: Designed to support content publishing workflows for platforms such as TikTok and Instagram, depending on API access and configuration.

Technologies Used
• n8n
• Telegram Bot API
• Google Gemini API
• JSON-based workflow configuration

Project Structure
Video Generation/
└── workflow.json
The JSON file contains the exported n8n workflow configuration.

Setup
1. Install or access an n8n instance.
2. Import the workflow JSON file into n8n.
3. Create and configure the required Telegram Bot credentials.
4. Configure the Google Gemini API credentials.
5. Review the workflow nodes and update any required parameters.
6. Configure any additional integrations needed for video generation and social media publishing.
7. Test the workflow before using it in production.

Security
API keys, bot tokens, and other credentials should be configured through n8n Credentials or secure environment variables. Never commit secrets to a public repository.

Notes
This repository contains the workflow configuration. Successful execution depends on the required credentials, external API access, node configuration, and the availability of the connected services. Social media publishing may require additional platform-specific API permissions.

Purpose
This project demonstrates practical AI workflow automation, API integration, and the orchestration of content creation tasks using n8n.
