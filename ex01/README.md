# Exercise 01: Format as a Constraint

## Format Tests

### Format A — Labeled fields (ATS-friendly)
**System prompt:**
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

**Result:**
```text
PROFILE: Sophie Bernard is a customer support manager with three years of experience and a Bachelor in Business Administration.
STRENGTHS: Her key strengths include conflict resolution, CRM tools, and fluent English.
WATCH OUT: The profile does not specify the size of the team she managed.
```

### Format B — Bullet list
**System prompt:**
```text
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```

**Result:**
```text
- Sophie Bernard has three years of experience as a customer support manager.
- She holds a Bachelor in Business Administration.
- Her listed skills include conflict resolution, CRM tools, and fluent English.
- The profile does not specify the size of the team she managed or the specific CRM systems she has used.
```

### Format C — One-line verdict
**System prompt:**
```text
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```

**Result:**
```text
SHORTLIST: Sophie Bernard has three years of experience as a customer support manager, a Bachelor in Business Administration, and key skills in conflict resolution, CRM tools, and fluent English.
```

### Recommendation
I recommend **Format A (Labeled fields)** because consistent field labels make it straightforward for ATS software and scripts to parse and extract specific categories of information reliably. Unlike a variable-length bullet list or a single-sentence verdict, labeled fields ensure every summary contains the exact same structured sections without losing important gaps or details.