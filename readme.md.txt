# Slack Recipe Bot using n8n

## Overview

This project was built as part of the Gen AI Architect Program – Assignment 8.

The workflow listens for recipe names posted in a Slack channel, uses an AI model to generate the required ingredients, and automatically replies in the same Slack channel.

## Workflow

Slack Trigger
→ Edit Fields
→ Basic LLM Chain
→ Code
→ Slack Send Message

## Technologies

- n8n
- Slack API
- OpenAI
- JavaScript

## Features

- Listens to Slack messages
- Extracts recipe name
- AI generates ingredients with approximate quantities
- Posts response back into the same Slack channel

## Example

User:
Paneer Butter Masala

Bot:
• Paneer – 250g
• Tomatoes – 3
• Onion – 1
• Butter – 3 tbsp
• Cream – 4 tbsp
• Cashews – 10
• Ginger Garlic Paste – 1 tsp
• Garam Masala – 1 tsp

## Security

Slack credentials and API keys are securely stored in n8n Credentials and are not included in the repository.