# Exercise 03: Three Profiles, One Format

## Multi-Candidate & Dual-Format Comparison

Running `profile.py` across all three profiles in `candidates.txt` generated six cards in `index.html` comparing the **Labeled Format** and **Plain Prose Format** side by side:

1. **Candidate 1 (`Sophie Bernard`) & Candidate 2 (`Dr. Amina Osei`):**
   - **Labeled Format:** Extracted name, role, top three skills, and a clear `SHORTLIST` verdict in a uniform scannable layout suitable for automated ATS parsing.
   - **Plain Prose Format:** Conveyed the exact same qualifications and hiring recommendation in a natural 3–4 sentence paragraph without field labels, bullets, or Markdown syntax.
2. **Candidate 3 (`Unknown` / Incomplete Profile):**
   - **Labeled Format:** Displayed `Unknown — Role not provided`, `- Not provided`, and `PASS: Insufficient information to assess suitability.` without inventing missing details.
   - **Plain Prose Format:** Stated clearly in plain sentences that essential profile information was missing and recommended holding the application until complete details are provided.

### Key Takeaway
Explicit fallback rules in the system prompt keep the model grounded across incomplete inputs, while separating formatting rules into distinct system prompts allows the same candidate pipeline to switch between machine-parsable labels and compliance-friendly prose without changing application logic.