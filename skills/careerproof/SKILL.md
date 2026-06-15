---
name: careerproof
description: Use when a user wants to turn resumes, project notes, slides, papers, GitHub repositories, or job descriptions into an evidence-backed career vault, truthful job-fit analysis, tailored resume bullets, interview talking points, or privacy-safe career positioning. Trigger for resume tailoring, job matching, career evidence extraction, PhD/research project translation, confidentiality-aware metrics, and gap analysis.
metadata:
  short-description: Evidence-backed resume and job-fit tailoring
---

# CareerProof

CareerProof turns a person's real experience into evidence-backed career fit. It is not an auto-apply bot. It helps an agent extract project evidence, match it to job descriptions, and generate truthful application materials.

## Core Rules

1. Never invent employers, tools, dates, metrics, ownership, publications, credentials, or domain experience.
2. Preserve confidentiality boundaries. Use public metrics only when the vault marks them public.
3. Separate direct evidence, transferable evidence, and unsupported gaps.
4. Prefer project evidence over keyword stuffing.
5. Ask targeted follow-up questions only when a missing fact changes the recommendation or would prevent truthful tailoring.
6. Do not submit applications unless the user explicitly asks for that and the environment supports it.

## Workflow

1. **Collect inputs**
   - Existing resumes, project notes, papers, slide summaries, GitHub repos, public profiles, or job descriptions.
   - If files are available locally, inspect them before drafting.
   - If a live job posting or public profile is referenced, browse or otherwise verify current information.

2. **Build or update the career vault**
   - Extract projects, roles, dates, skills, metrics, ownership, evidence sources, and confidentiality level.
   - Use the schema in `references/schemas.md`.
   - Mark every project claim as direct, transferable, or unsupported.

3. **Analyze target role**
   - Identify must-have skills, nice-to-have skills, domain signals, seniority, location, sponsorship, and risk factors.
   - Score fit only after mapping requirements to evidence.

4. **Generate outputs**
   - Fit report: apply / maybe / skip.
   - Evidence matrix: JD requirement to project evidence.
   - Tailored summary and resume bullets.
   - Gap analysis and interview talking points.
   - Optional DOCX/Markdown resume if document tools are available.

5. **Quality gate**
   - Remove unsupported claims.
   - Check dates, metrics, and ownership.
   - Keep confidential data out of public outputs.
   - Prefer concise, quantified bullets grounded in evidence.

## Output Pattern

For job matching, include:

```text
Fit: Apply / Maybe / Skip
Score: 0-100
Best evidence:
- ...
Transferable evidence:
- ...
Gaps / risks:
- ...
Recommended resume positioning:
- ...
```

For resume tailoring, include:

```text
Target headline:
Summary:
Selected projects:
Bullets:
Gaps not claimed:
Interview talking points:
```

## References

- Use `references/schemas.md` for the career vault and job target schemas.
- Use `references/truthful_resume_tailoring.md` for strict JSON-style tailoring output.

