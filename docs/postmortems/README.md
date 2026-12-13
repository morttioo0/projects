# Postmortems

This directory contains factual reports from controlled lab incidents. Do not invent incidents or present a planned exercise as a completed outage.

## Postmortem template

# Incident: <short title>

- **Date:** YYYY-MM-DD
- **Environment:** host / VM / service
- **Severity:** lab exercise
- **Status:** planned / investigated / resolved

## Summary
What failed and what was the observable impact?

## Detection
How was the issue discovered? Include alert, user-visible symptom, or command output.

## Timeline
A concise sequence of observed events with timestamps where available.

## Diagnosis
Commands, logs, configuration checks, and evidence used to isolate the cause.

## Root cause
The verified technical cause. Distinguish facts from assumptions.

## Resolution
Exact corrective action and verification.

## Prevention
What monitoring, automation, documentation, or configuration change can reduce recurrence?

## Lessons learned
What was unclear or difficult, and what should change in the runbook?

## Planned exercises

- [ ] Nginx service failure.
- [ ] Disk usage threshold exceeded in a disposable VM.
- [ ] PostgreSQL service unavailable.
- [ ] Monitoring agent disconnected.
