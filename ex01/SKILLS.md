# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->


# Exercise 00: Two Layers, One AI

## System Prompt Observations

**Test A result (everything in one message):**
Candidate summary: Alice Martin

Alice Martin is a marketing professional with 5 years of experience, bringing skills in SEO, copywriting and project management. That mix suggests she could both create content and coordinate its delivery, which may suit roles such as Content Marketing Manager, SEO or Content Lead, or Marketing Project Manager.

To confirm at screening:
- Which roles and industries she has worked in, and how much responsibility she held
- Measurable results, such as organic traffic growth, rankings, conversions or campaign outcomes
- The size of the projects and teams she has managed, and which SEO and project tools she uses

**Test B result (with system prompt):**
Alice Martin has five years of experience in marketing. Her core competencies include SEO, copywriting, and project management.
---

## Format Tests
<!--
    Fill this in after Exercise 01.
    Document the 3 format experiments.
-->

**Format A — Labeled fields:**
System prompt used:
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields

Result:

PROFILE: Sophie Bernard is a customer support manager with three years of experience and a Bachelor in Business Administration.
STRENGTHS: Her key strengths include conflict resolution, CRM tools, and fluent English.
WATCH OUT: The profile does not specify the size of the team she managed.

**Format B — Bullet list:**
System prompt used:
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:

- Sophie Bernard has three years of experience as a customer support manager.
- She holds a Bachelor in Business Administration.
- Her listed skills include conflict resolution, CRM tools, and fluent English.
- The profile does not specify the size of the team she managed or the specific CRM systems she has used.

**Format C — One-line verdict:**
System prompt used:
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:

SHORTLIST: Sophie Bernard combines three years of customer support management experience with a Bachelor in Business Administration and relevant skills in conflict resolution, CRM tools, and fluent English.

**My recommendation to the hiring committee:**
I recommend Format A (Labeled fields) because consistent field labels make it straightforward for ATS software and scripts to parse and extract specific categories of information reliably. Unlike a variable-length bullet list or a single-sentence verdict, labeled fields ensure every summary contains the exact same structured sections without losing important gaps or details.

---

## First Card
<!--
    Fill this in after Exercise 02.
    Document the prompts you used in profile.py.
-->

**System prompt used in profile.py:**
(paste here)

**User prompt template used in profile.py:**
(paste here)

**What would happen without the system prompt:**
(2 sentences)

---

## Format Robustness
<!--
    Fill this in after Exercise 03.
    Document what you learned from processing all 3 candidates.
-->

**Which candidate broke my format:**
(describe what happened)

**How I handled the incomplete profile:**
(describe your fix)

**How I adapted for the prose version (plot twist):**
(describe the change in your system prompt)

**3 rules for writing a robust system prompt:**
1. (rule one)
2. (rule two)
3. (rule three)