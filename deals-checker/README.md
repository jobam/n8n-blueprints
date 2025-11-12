# Dealabs Monitor System - n8n Blueprints

This system consists of two n8n workflows that work together to monitor Dealabs for product deals and notify users via Telegram.

## Workflows

### 1. Telegram Command Handler
Manages user interactions through a Telegram bot interface.

### 2. Dealabs Monitor
Automatically checks Dealabs RSS feed for matching deals and sends notifications.

## Features

- `/start` - Welcome message with bot instructions
- `/add <product>` - Add a product to monitor
- `/list` - Show all active product checks
- `/remove <id>` - Remove a product check

## Prerequisites

1. **Telegram Bot Token**
   - Create a bot via [@BotFather](https://t.me/botfather) on Telegram
   - Save the bot token

2. **OpenAI API Key**
   - Sign up at [OpenAI](https://platform.openai.com/)
   - Create an API key for the AI-powered deal matching

3. **Google Sheets**
   - Create a new Google Sheet with the following columns:
     - `id`
     - `chat_id`
     - `product_name`
     - `keywords`
     - `created_at`
     - `last_checked`
     - `active`
     - `error`

4. **n8n Instance**
   - Self-hosted or cloud n8n instance (v1.0.0+)
   - LangChain nodes must be installed for the Dealabs Monitor workflow

## Setup Instructions

### 1. Import Both Workflows

1. Open your n8n instance
2. Click on "Workflows" → "Import from File"
3. Import **both** workflow files:
   - `Telegram Command Handler.json`
   - `Dealabs Monitor.json`
4. Both workflows will be imported with placeholder credentials

### 2. Configure Credentials

#### 2.1 Telegram API Credentials

1. Go to **Credentials** in n8n
2. Create a new **Telegram API** credential:
   - Name: `YOUR_TELEGRAM_CREDENTIAL_NAME` (e.g., "Dealabs Bot")
   - Access Token: Your bot token from BotFather
3. The credential ID will be automatically generated

#### 2.2 Google Sheets OAuth2 Credentials

1. Go to **Credentials** in n8n
2. Create a new **Google Sheets OAuth2 API** credential:
   - Name: `YOUR_GOOGLE_SHEETS_CREDENTIAL_NAME` (e.g., "Google Sheets")
   - Follow the OAuth2 setup process
3. The credential ID will be automatically generated

#### 2.3 OpenAI API Credentials

1. Go to **Credentials** in n8n
2. Create a new **OpenAI API** credential:
   - Name: `YOUR_OPENAI_CREDENTIAL_NAME` (e.g., "OpenAI")
   - API Key: Your OpenAI API key
3. The credential ID will be automatically generated

### 3. Configure Telegram Command Handler Workflow

After importing, configure the following nodes:

#### Telegram Nodes (6 nodes total)
- **Telegram Trigger1** - Set your Telegram credential
- **Send Start Message** - Set your Telegram credential
- **Send Error Message** - Set your Telegram credential
- **Send Add Confirmation** - Set your Telegram credential
- **Send List** - Set your Telegram credential
- **Send Remove Confirmation** - Set your Telegram credential

#### Google Sheets Nodes (3 nodes total)
- **Save to Google Sheets** - Set your Google Sheets credential and document ID
- **Load User Checks** - Set your Google Sheets credential and document ID
- **Deactivate Check** - Set your Google Sheets credential and document ID

### 4. Configure Dealabs Monitor Workflow

After importing, configure the following nodes:

#### Google Sheets Nodes (2 nodes total)
- **Load All Active Checks** - Set your Google Sheets credential and document ID
- **Update Last Checked** - Set your Google Sheets credential and document ID

#### Telegram Node (1 node)
- **Send Telegram Notification** - Set your Telegram credential

#### OpenAI Node (1 node)
- **OpenAI Chat Model** - Set your OpenAI credential

### 5. Get Your Google Sheets Document ID

1. Open your Google Sheet
2. Copy the ID from the URL: `https://docs.google.com/spreadsheets/d/YOUR_DOCUMENT_ID/edit`
3. Replace `YOUR_GOOGLE_SHEETS_DOCUMENT_ID` in all Google Sheets nodes in **both workflows**

### 6. Activate Both Workflows

1. Activate the **Telegram Command Handler** workflow first
   - The Telegram webhook will be automatically registered
2. Then activate the **Dealabs Monitor** workflow
   - It will run every 60 minutes by default (configurable in Schedule Trigger)

## Testing

### Test the Command Handler

1. Open Telegram and find your bot
2. Send `/start` to test the welcome message
3. Try adding a product: `/add Nintendo Switch 2`
4. List your checks: `/list`
5. Remove a check: `/remove <check_id>`

### Test the Monitor

1. Wait for the scheduled trigger (or manually execute the workflow)
2. The workflow will:
   - Load all active checks from Google Sheets
   - Fetch the latest deals from Dealabs RSS feed
   - Use AI to match deals with your product searches
   - Send Telegram notifications for matching deals
   - Update the last checked timestamp

## Workflow Structures

### Telegram Command Handler

```
Telegram Trigger
    ↓
Parse Command
    ↓
Command Router (Switch nodes)
    ├── /start → Send Welcome Message
    ├── /add → Validate → Save to Sheets → Confirm
    ├── /list → Load from Sheets → Format → Send List
    └── /remove → Validate → Deactivate in Sheets → Confirm
```

### Dealabs Monitor

```
Schedule Trigger (every 60 min)
    ↓
Load Active Checks from Google Sheets
    ↓
Has Active Checks? → Yes
    ↓
Loop Over Each Check
    ↓
Fetch Dealabs RSS Feed
    ↓
Merge Feed with Check Data
    ↓
Prepare Analysis Data
    ↓
AI Agent (OpenAI) - Match deals with keywords
    ↓
Parse LLM Response
    ↓
Deal Found? → Yes → Send Telegram Notification
    ↓
Update Last Checked in Google Sheets
    ↓
Continue Loop
```

## Troubleshooting

### Common Issues

- **Bot not responding**: 
  - Check if the Telegram Command Handler workflow is active
  - Verify Telegram credentials are correct
  - Check webhook registration in Telegram node

- **Google Sheets errors**: 
  - Verify the document ID is correct in all nodes
  - Ensure OAuth2 credentials have proper permissions
  - Check that the sheet has the correct column headers

- **Webhook issues**: 
  - Deactivate and reactivate the workflow to re-register the webhook

- **No notifications received**:
  - Check if the Dealabs Monitor workflow is active
  - Verify OpenAI credentials are valid and have available credits
  - Check the Schedule Trigger timing
  - Manually execute the workflow to test

- **AI not matching deals**:
  - Review the keywords in your product checks
  - Check the AI Agent prompt configuration
  - Verify OpenAI API is responding (check execution logs)

## Customization

### Telegram Command Handler
- Bot messages in the Telegram nodes
- Product validation logic in the Code nodes
- Sheet structure (update column mappings in Google Sheets nodes)
- Command names in the Switch nodes

### Dealabs Monitor
- **Schedule frequency**: Modify the Schedule Trigger interval (default: 60 minutes)
- **AI Model**: Change the OpenAI model in the OpenAI Chat Model node (default: gpt-5-nano)
- **AI Prompt**: Customize the matching logic in the AI Agent node
- **Notification format**: Edit the message template in Send Telegram Notification node
- **RSS Feed URL**: Change the Dealabs RSS feed URL in Fetch Dealabs RSS Feed node

## How It Works

1. **User adds a product** via Telegram bot → Saved to Google Sheets
2. **Monitor runs every 60 minutes** → Loads active checks from Google Sheets
3. **Fetches latest deals** from Dealabs RSS feed
4. **AI analyzes each deal** against product keywords using OpenAI
5. **Matching deals** trigger Telegram notifications to users
6. **Timestamp updated** in Google Sheets for tracking

## Cost Considerations

- **OpenAI API**: Each check uses API tokens. With 10 active checks running every 60 minutes, expect ~$5-10/month depending on deal volume
- **n8n**: Free for self-hosted, or use n8n cloud pricing
- **Google Sheets**: Free tier is sufficient for most use cases

## Support

For issues or questions:
- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
