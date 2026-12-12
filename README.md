# ForwardMailTo for Gemini CLI

**Send and receive email using your own domain.**

Give customers an address like hello@yourdomain.com. Their messages arrive in your inbox, Slack, or Telegram, where you or your team can reply from your business address.

Use Gemini CLI to check whether a domain can receive mail, see where an alias forwards, or prepare a routing change.

## Install and connect

```sh
gemini extensions install https://github.com/ForwardMailTo/forwardmailto-gemini
```

Start a new Gemini CLI session. Run `/mcp auth forwardmailto` and sign in to ForwardMailTo in the browser as a workspace admin. Select your workspace. Choose read access for domain and delivery checks, or include setup access to prepare routing changes. Back in Gemini CLI, run `/mcp list` to see the connected tools.

## Try it with your domain

- **Before launch:** “Can customers reach hello@example.com yet? Show me any DNS records I still need to add at my domain provider.” Replace the example with an address on your domain.
- **When a customer reports a missing email:** “Show me recent delivery outcomes for my support alias.” The connector can report times and outcomes. Email subjects, bodies, and sender addresses stay private.
- **When your team takes over support:** “Keep my inbox and add our connected Slack channel. Show me the full destination list before applying anything.” Review the proposed list in ForwardMailTo. Applying the change requires the workspace owner's approval.

Inbox forwarding is available on Free. Chat delivery and multiple destinations require ForwardMailTo Pro. Connect your Slack channel or Telegram chat in ForwardMailTo before selecting it as a destination.

Published by SALLULU TECHNOLOGIES INC. Contact support@forwardmail.to for help.

[ForwardMailTo](https://forwardmail.to) · [Privacy policy](https://forwardmail.to/privacy) · [Terms](https://forwardmail.to/terms)
