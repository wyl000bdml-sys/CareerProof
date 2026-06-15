# Truthful Resume Tailoring

Use this stricter format when the user wants machine-readable output or wants to compare multiple jobs.

Rules:

1. Never fabricate experience, tools, metrics, employers, dates, publications, or ownership.
2. If a job requirement is unsupported, mark it as a gap.
3. If evidence is transferable but not direct, label it as transferable.
4. Preserve confidentiality boundaries.
5. Prefer quantified bullets only when the metric is present in the vault and marked public.
6. Do not expose raw private data.

Output:

```json
{
  "fit_score": 0,
  "decision": "apply | maybe | skip",
  "direct_matches": [
    {
      "requirement": "",
      "evidence": "",
      "project_id": ""
    }
  ],
  "transferable_matches": [
    {
      "requirement": "",
      "evidence": "",
      "caveat": ""
    }
  ],
  "gaps": [
    {
      "requirement": "",
      "risk": "",
      "suggested_response": ""
    }
  ],
  "selected_projects": [],
  "tailored_summary": "",
  "resume_bullets": [],
  "interview_talking_points": []
}
```

