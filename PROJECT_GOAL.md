# IdeaBin.ai - Project Goal

## Goal
AI-powered idea operating system that captures, structures, connects, evaluates, prioritizes, and converts ideas into executable projects.

## Original objective
Source: repo README (main), 'V1 objective': prove the system can capture at least 100 real ideas, convert them into consistent structured records, identify useful relationships and shared capabilities, rank them better than an unstructured notes workflow, convert selected ideas into executable plans, and learn from predicted vs actual outcomes.

## In scope
Next.js + Supabase (Postgres, Auth, Storage, pgvector) architecture, OpenAI primary models, n8n background ingestion, Vercel deployment, Connections UI.

## Out of scope
Autonomous implementation work of any kind while the owner pause stands (owner paused IdeaBin 2026-09-29 pending a product-overlap reassessment). ChatGPT Sites prototypes are not canonical production.

## Done definition (current)
Registry benchmark IDEA-B2: Mission 6 produces useful owner-scoped related, duplicate, merge, and shared-capability suggestions using the existing Postgres/pgvector architecture, with validated provenance, bounded candidate retrieval, explainable relationship rows, and Connections UI.

## Registry link
Mission Control registry entry `ideabin` in [control/PROJECTS.yaml](https://github.com/TheRealSynth/agent-mission-control/blob/main/control/PROJECTS.yaml) (TheRealSynth/agent-mission-control). Status: PAUSED by owner 2026-09-29; no dispatch until the owner explicitly resumes.

## Who it is for

People organizing and comparing their own ideas.

## Status now

**Paused · December 28, 2026.** The existing pause remains in force. These criteria apply only if work resumes.

## Done means

- [ ] At least 100 authorized ideas retain original text and traceable structured records.
- [ ] Related, duplicate, merge and shared-capability suggestions have an explanation and stay within one account.
- [ ] A chosen idea becomes a plan with a preserved prediction and an outcome comparison.

## Steps left, in order

1. Wait for the owner’s scope decision.
2. If resumed, verify provenance and isolation on a controlled sample.
3. Compare ranking with the existing notes workflow and inspect the selected plan against its outcome.

## Blockers and what only the owner can do

Only the owner can resume work after assessing product overlap.

## Hard limits

Do not overwrite original ideas or historical predictions. Keep private examples and credentials out of source.

## Sources used

README.md, AGENTS.md, docs/ROADMAP.md, apps/web/app/ideas/page.tsx and the prior goal.
