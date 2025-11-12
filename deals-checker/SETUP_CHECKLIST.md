# Setup Checklist

Use this checklist to ensure you've configured all required credentials and settings after importing the workflows.

## ✅ Credentials Setup

### 1. Telegram API
- [ ] Created bot via @BotFather
- [ ] Saved bot token
- [ ] Created Telegram API credential in n8n
- [ ] Applied credential to all Telegram nodes in both workflows

### 2. Google Sheets OAuth2
- [ ] Created Google Sheet with required columns
- [ ] Saved Google Sheets document ID
- [ ] Created Google Sheets OAuth2 credential in n8n
- [ ] Applied credential to all Google Sheets nodes in both workflows
- [ ] Updated document ID in all Google Sheets nodes

### 3. OpenAI API
- [ ] Created OpenAI account
- [ ] Generated API key
- [ ] Created OpenAI API credential in n8n
- [ ] Applied credential to OpenAI Chat Model node

## ✅ Workflow Configuration

### Telegram Command Handler
- [ ] Imported workflow successfully
- [ ] Configured 6 Telegram nodes with credentials
- [ ] Configured 3 Google Sheets nodes with credentials and document ID
- [ ] Activated workflow
- [ ] Tested with `/start` command

### Dealabs Monitor
- [ ] Imported workflow successfully
- [ ] Configured 2 Google Sheets nodes with credentials and document ID
- [ ] Configured 1 Telegram node with credentials
- [ ] Configured 1 OpenAI node with credentials
- [ ] Adjusted Schedule Trigger interval (if needed)
- [ ] Activated workflow
- [ ] Manually tested execution

## ✅ Testing
- [ ] Bot responds to `/start` command
- [ ] Can add product with `/add <product>`
- [ ] Can list products with `/list`
- [ ] Can remove product with `/remove <id>`
- [ ] Monitor workflow executes without errors
- [ ] Notifications are received when deals match

## 📝 Notes

### Nodes Requiring Credentials

**Telegram Command Handler:**
- Telegram Trigger1
- Send Start Message
- Send Error Message
- Send Add Confirmation
- Send List
- Send Remove Confirmation
- Save to Google Sheets
- Load User Checks
- Deactivate Check

**Dealabs Monitor:**
- Load All Active Checks
- Update Last Checked
- Send Telegram Notification
- OpenAI Chat Model

### Placeholders to Replace

All workflows use these placeholder values that must be configured:

- `YOUR_TELEGRAM_CREDENTIAL_ID` → Auto-generated when you create the credential
- `YOUR_TELEGRAM_CREDENTIAL_NAME` → Your chosen name
- `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` → Auto-generated when you create the credential
- `YOUR_GOOGLE_SHEETS_CREDENTIAL_NAME` → Your chosen name
- `YOUR_GOOGLE_SHEETS_DOCUMENT_ID` → Copy from your Google Sheets URL
- `YOUR_OPENAI_CREDENTIAL_ID` → Auto-generated when you create the credential
- `YOUR_OPENAI_CREDENTIAL_NAME` → Your chosen name

## 🎯 Quick Start

1. Import both workflows
2. Create all 3 credentials (Telegram, Google Sheets, OpenAI)
3. Update all nodes with credentials
4. Update Google Sheets document ID in 5 nodes total (3 in Command Handler, 2 in Monitor)
5. Activate both workflows
6. Test with Telegram bot

## 🚀 You're Ready!

Once all checkboxes are complete, your Dealabs monitoring system is fully operational!
