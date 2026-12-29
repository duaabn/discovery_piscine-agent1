# SKILLS.md — HR Recruiter


## Chosen Approach

Moving the role and formatting rules into a dedicated system prompt stopped the AI from adding unrequested headers, role suggestions, and follow-up bullet lists, restricting the output to two plain sentences. Separating persistent instructions from the variable candidate data ensures that every profile is processed under the exact same constraints. This consistency is essential when automating summaries across dozens of applications so the hiring committee receives a uniform, predictable format every time.
s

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
(paste here)

Result:
(paste here)

**Format B — Bullet list:**
System prompt used:
(paste here)

Result:
(paste here)

**Format C — One-line verdict:**
System prompt used:
(paste here)

Result:
(paste here)

**My recommendation to the hiring committee:**
(2 sentences on which format you would choose and why)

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