# WhatsApp

## ElevenLabs voice notes for Fiona

Fiona can compare the lowest forecast balance on 30- and 60-day terms, correct a misheard term and ask again. This read-only tool returns the engine’s figures and their source records. Use the synthetic Larkhall pack and a team-controlled test account for the demo.

1. Import [the workflow](../n8n/elevenlabs-whatsapp.json) into n8n. On **Lookup request**, select a Header Auth credential with the header name `X-Larkhall-Tool-Key` and a generated secret. Publish the workflow and copy the webhook’s **Production URL**.
2. In the ElevenLabs agent, add a webhook tool named `lookup_larkhall_terms`. Set the method to POST, use the production URL and configure the same header as a secret. Add one required string body parameter, `terms`, with allowed values `30`, `60` and `both`. Describe it as the payment terms Fiona asked about.
3. Instruct the agent to call the tool for each forecast question and correction. Read the matching balance exactly, describe it as a forecast and cite a returned file and row where available. For a tool error or unavailable figure, ask Fiona to review. For an unsupported term, ask which supported term she wants. Keep approvals in Fiona’s review screen.
4. In ElevenLabs **Channels → WhatsApp**, import an eligible business number through a Meta business portfolio you administer. Assign the demo agent and enable messaging and audio message responses. The webhook secret authenticates the agent to n8n. Restrict the WhatsApp demo to team-controlled recipients before enabling replies. The Twilio allowlist below applies only to the Twilio routes.

**Demo check.** From a team test phone, ask “How low does cash go on 60-day terms?” Then say “Correction, I meant 30 days.” Check each answer against its figure in [deal.json](../web/public/data/deal.json) and its source records in the n8n execution. A request for 45 days should lead to clarification. Live audio delivery requires a connected account and a handset test.

[ElevenLabs WhatsApp setup](https://elevenlabs.io/docs/eleven-agents/whatsapp/getting-started) · [Webhook tool configuration](https://elevenlabs.io/docs/eleven-agents/customization/tools/webhook-tools) · [n8n webhook settings](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)

## Twilio Sandbox

The agent answers Maya on real WhatsApp through the Twilio WhatsApp Sandbox. It only talks to
team-controlled numbers: the sandbox only reaches numbers that joined it, and the app also
checks every number against `WHATSAPP_ALLOWED`. Every reply is built from `web/public/data/deal.json`
and must pass `checkDraft` (`web/lib/figureCheck.ts`); if it fails the reply is "I'll check with Fiona".

- `POST /api/whatsapp`: Twilio inbound webhook. "can I take it" gets the verdict headline and the
  Bluebell payment-hold alert; "what if 30 days" / "90 days" / "18%" gets the scenario answer
  (`web/lib/scenario.ts`, shared with `/api/voice`). Voice notes are transcribed with ElevenLabs
  (`web/lib/stt.ts`). Requests without a valid `X-Twilio-Signature` are rejected (403).
- `POST /api/whatsapp/send` `{to, body}`: sends via the Twilio REST API, `WHATSAPP_ALLOWED` numbers only.
- With no Twilio env set, both routes return `{"status": "whatsapp off"}`.

## Setup

1. **Join the sandbox.** Twilio Console → Messaging → Try it out → Send a WhatsApp message. From each
   team phone, send the shown `join <code>` message to +1 415 523 8886.
2. **Set the webhook.** In Sandbox settings, set "When a message comes in" to
   `https://larkhall-deal-check.vercel.app/api/whatsapp` (method POST).
3. **Set env vars in Vercel** (Project → Settings → Environment Variables), then redeploy:

| Variable | Value |
| --- | --- |
| `TWILIO_ACCOUNT_SID` | Twilio Account SID |
| `TWILIO_AUTH_TOKEN` | Twilio Auth Token (also used to check webhook signatures) |
| `TWILIO_WHATSAPP_FROM` | `whatsapp:+14155238886` |
| `WHATSAPP_ALLOWED` | Comma-separated team numbers, e.g. `+447700900001,+447700900002` |
| `ELEVENLABS_API_KEY` | For voice notes (optional; without it voice notes get "please type") |
| `TWILIO_WEBHOOK_URL` | Optional: exact webhook URL if signature checks fail behind a proxy |
