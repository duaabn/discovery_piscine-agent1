# Exercise 02: First Card in Code

## Automated Card Generation

Connecting the system prompt to `profile.py` with `temperature = 0.3` produced a structured plain-text summary for the first candidate (`Sophie Bernard`) that injected cleanly into `index.html`:

```text
CANDIDATE: Sophie Bernard — Customer Support Manager
SKILLS:
- conflict resolution
- team coordination
- CRM tools (Zendesk, HubSpot)
VERDICT: SHORTLIST: Strong managerial experience and relevant skills align with a strategic responsibility role.
```

Restricting the model to plain text without Markdown symbols ensured that each line rendered properly inside `<p>` tags in the HR Dashboard card layout.