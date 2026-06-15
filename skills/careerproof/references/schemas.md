# CareerProof Schemas

Use these schemas as flexible YAML/JSON shapes. Do not require every optional field before helping the user.

## Candidate Profile

```yaml
name: Example Candidate
headline: Scientific ML and Simulation Automation Engineer
contact:
  email: candidate@example.com
  phone: "+1-000-000-0000"
  location: City, State
education:
  - degree: Ph.D. in Engineering
    institution: Example University
    dates: Expected 2027
    focus:
      - scientific machine learning
target_tracks:
  - scientific_ml_simulation
constraints:
  sponsorship: unknown
  locations:
    - United States
```

## Project Inventory

```yaml
projects:
  - id: simulation_data_platform
    title: Automated Simulation Data Platform
    dates: 2026
    domain:
      - simulation automation
      - scientific machine learning
    summary: Built a local pipeline for controlled simulation inputs and traceable metadata.
    ownership:
      candidate_contribution: Designed and implemented the pipeline.
      collaborators: []
    evidence:
      - source_type: code
        source_ref: path/to/project
    metrics:
      - value: "10,000 samples"
        public: true
        context: Controlled synthetic dataset size
    skills:
      - Python
      - Linux
      - validation checks
    resume_bullets:
      - Built an automated simulation data platform with structured metadata and validation checks.
    confidentiality:
      level: public_summary_only
      notes: Raw data should not be included.
```

## Job Target

```yaml
company: Example Company
role: Simulation ML Engineer
url: https://example.com/job
job_family: scientific_ml_simulation
must_have:
  - Python
  - FEM
nice_to_have:
  - C++
constraints:
  location: Remote or United States
  sponsorship: unknown
match_rules:
  transferable_match_allowed: true
  unsupported_claim_policy: exclude
outputs:
  - match_report
  - tailored_resume_markdown
```

## Evidence Labels

- `direct`: the candidate has clear evidence for the exact requirement.
- `transferable`: the candidate has adjacent evidence that can be framed honestly.
- `unsupported`: do not claim this in the resume; list it as a gap.

## Confidentiality Levels

- `public`: safe to publish.
- `public_summary_only`: high-level summary is safe; details should stay private.
- `metrics_public_data_private`: metrics can be used, raw data cannot.
- `private`: do not include in public outputs.

