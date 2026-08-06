# n8n Gmail AI Assistant

Personal n8n project by Sulaman Saif.

## Workflows

| File | Purpose |
|------|---------|
| `workflows/my-ai-gmail-buddy.json` | Chat AI: read Gmail, summarize, English drafts, send after confirm |
| `workflows/gmail-auto-acknowledgment.json` | Auto-reply on new emails: short acknowledgment, then you reply later |

## Requirements

- Docker + n8n (`localhost:5678`)
- Gmail OAuth connected in n8n
- Groq API key (free tier) for the AI Buddy chat model

## Import into n8n

1. Open http://localhost:5678
2. Menu → **Import from File**
3. Import each JSON from `workflows/`
4. Re-connect **Gmail** and **Groq** credentials on the nodes
5. **Publish / Active ON** both workflows

## How it works

1. Someone emails you → **Gmail Auto Acknowledgment** sends a short “received, will reply soon” message
2. Later you use **My AI Gmail Buddy** chat to summarize or send a proper English reply

## Notes

- Keep n8n (Docker) running for auto-replies to work
- Do not commit real API keys or OAuth tokens (credentials are not included in these JSON files)
- Auto-ack skips your own address and noreply senders

## Local path

Saved on this PC at:

`C:\Users\sulam\Documents\n8n-gmail-ai-assistant`
