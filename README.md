# MailMind AI

AI Email Classification & Smart Routing System built with n8n and Google Gemini as a learning project.

## Features
- Classifies customer emails into six categories: Complaint, Refund Request, Sales Inquiry, Technical Support, General Inquiry and Spam.
- Predicts department, priority, sentiment and estimated response time; generates a summary and suggested reply.
- Parses JSON using JavaScript and creates support ticket records.
- Full workflow logs records in Google Sheets and sends Telegram alerts when human attention is required.

## Workflows
- `demo-workflow.json`: manual trigger with synthetic email input; no Gmail, Sheets or Telegram connection required.
- `workflow.json`: Gmail-triggered integration with Sheets and Telegram.

## Setup
1. Install or open n8n and import the desired JSON file.
2. Configure your own Google Gemini credentials.
3. For the demo, execute manually and inspect the node outputs. Change the sample email in the code node named Gmail Trigger to test other categories.
4. For the full workflow, configure Gmail, Google Sheets and Telegram credentials. Select your spreadsheet and worksheet, and replace the Telegram chat ID placeholder. Create sheet headers matching the Save Email Record node mappings.
5. Test with non-sensitive sample data before activating the workflow.

## Limitations
The confidence score is model-generated, not calibrated. The demo has no connected notification action. Suggested replies are not automatically sent. The parser assumes valid JSON and processes the first input item. The full workflow requires configuration and integration testing before use. Do not publish credentials or real customer data.

## Technologies
n8n, Google Gemini, JavaScript, JSON, Gmail, Google Sheets, Telegram.
