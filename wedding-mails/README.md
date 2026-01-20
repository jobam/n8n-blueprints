# Wedding-Mails n8n Workflow

Automatically process incoming emails to classify wedding-related messages and translate Bulgarian emails to French.

## Features

- **Email Monitoring**: Polls Gmail every 5 minutes for new unread emails
- **LLM Classification**: Uses OpenAI GPT-4o-mini to analyze email content
- **Wedding Detection**: Identifies wedding-related emails and applies a "Wedding" label
- **Bulgarian Translation**: Detects Bulgarian language emails and sends French translation

## Workflow Diagram

```
Gmail Trigger → Prepare Email Data → AI Agent (Analyze) → Parse Response
                                                              ↓
                                        ┌─────────────────────┴─────────────────────┐
                                        ↓                                           ↓
                                   Is Wedding?                               Is Bulgarian?
                                   ↓         ↓                               ↓           ↓
                              [true]      [false]                       [true]       [false]
                                 ↓           ↓                             ↓             ↓
                         Add Wedding    No Action                   DeepL Translate  No Action
                           Label                                          ↓
                                                                  Send Translation
                                                                      Email
```

## Prerequisites

### 1. Gmail Setup

1. Create a "Wedding" label in Gmail:
   - Go to Gmail → Settings → Labels → Create new label
   - Name it exactly: `Wedding`

2. Enable Gmail API in Google Cloud Console

### 2. Required Credentials in n8n

| Credential | Purpose |
|------------|---------|
| Gmail OAuth2 | Read emails, add labels, send emails |
| OpenAI API | LLM classification (GPT-4o-mini) |
| DeepL API | Bulgarian to French translation |

## Installation

### Option 1: Import via n8n UI

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `src/Wedding-Mails.json`
4. Update credential placeholders (see Configuration)

### Option 2: Copy to existing workflow

If you already have an empty "Wedding-Mails" workflow:
1. Open the workflow in n8n
2. Delete any existing nodes
3. Import the JSON content from `src/Wedding-Mails.json`

## Configuration

After importing, update these credential placeholders:

### Gmail Credentials
Replace in nodes: `Gmail Trigger`, `Add Wedding Label`, `Send Translation Email`
```
YOUR_GMAIL_CREDENTIAL_ID → Your actual Gmail OAuth2 credential ID
YOUR_GMAIL_CREDENTIAL_NAME → Your credential name
```

### OpenAI Credentials
Replace in node: `OpenAI Chat Model`
```
YOUR_OPENAI_CREDENTIAL_ID → Your OpenAI API credential ID
YOUR_OPENAI_CREDENTIAL_NAME → Your credential name
```

### DeepL Credentials
Replace in node: `DeepL Translate to French`
```
YOUR_DEEPL_CREDENTIAL_ID → Your DeepL API credential ID
YOUR_DEEPL_CREDENTIAL_NAME → Your credential name
```

## How It Works

### 1. Email Trigger
- Polls Gmail every 5 minutes
- Filters: unread emails only
- Extracts: subject, body, sender, message ID

### 2. LLM Analysis
The AI Agent analyzes each email for:
- **Wedding keywords**: wedding, marriage, bride, groom, ceremony, invitation, RSVP, venue, etc.
- **Language detection**: Specifically checks for Bulgarian (Cyrillic text)

Returns JSON:
```json
{
  "isWedding": true/false,
  "language": "English/Bulgarian/French/etc",
  "confidence": 0.0-1.0,
  "reason": "explanation"
}
```

### 3. Conditional Processing
- **Wedding emails**: Add "Wedding" label to organize in Gmail
- **Bulgarian emails**: Translate to French via DeepL and send translation email

### 4. Both conditions can apply
An email can be both wedding-related AND in Bulgarian - both actions will execute independently.

## Customization

### Change polling frequency
Edit `Gmail Trigger` node → `pollTimes` → adjust minutes

### Add more labels
Modify `Add Wedding Label` node → add additional labels to the array

### Change translation target
Edit `DeepL Translate to French` node → change `translateTo` from "FR" to another language code

### Modify wedding keywords
Edit `AI Agent - Analyze Email` node → update the prompt with additional keywords

## Troubleshooting

### Emails not being processed
- Check Gmail OAuth2 credentials are valid
- Verify the workflow is activated
- Check n8n execution logs for errors

### Labels not appearing
- Ensure "Wedding" label exists in Gmail (exact spelling)
- Check Gmail API permissions include label modification

### Translation not working
- Verify DeepL API key is valid
- Check DeepL API quota

## Cost Considerations

- **OpenAI**: ~$0.0001-0.0003 per email (GPT-4o-mini)
- **DeepL**: Free tier: 500,000 chars/month, then paid
- **n8n**: Depends on your hosting (self-hosted or cloud)

## License

MIT
