# Codex for Open Source — Application Notes

Application submitted 2026-12-14 via https://openai.com/form/codex-for-oss/ (GitHub: ntuc1167, role: primary maintainer). The form had no free-text fields, so the supporting notes are kept here.

## Role: primary maintainer or core maintainer?

I am the primary maintainer and sole contributor of edu119. I designed, built, and deployed the system, operate its backend, and handle all updates and support for the schools that use it.

## Why does this repository qualify?

edu119 is a live disaster-damage reporting system for elementary and junior high schools in Nantou County, Taiwan. After typhoons or earthquakes, schools report damage and repair-funding needs online so the county education department can prioritize emergency repairs. It is in production use by real schools, maintained continuously since December 2026, and the full source (single-file frontend, Apps Script backend) is public.

## Why does your project need Codex Security?

The form collects school contact details, damage reports, funding figures, and PDF attachments, and writes them via an Apps Script endpoint to a spreadsheet and Drive folder. Real attack surfaces: unauthenticated form submissions (spam, injection into stored fields), malicious PDF uploads, and accidental exposure of backend URLs or personal data in the public repo. Codex Security reviews would help catch injection paths, unsafe file handling, and leaked endpoints before each release.

## How will you use API credits for your project?

API credits would automate maintenance I currently do by hand: triaging and summarizing incoming damage reports, checking funding line items for anomalies, generating release notes and Traditional Chinese user guides for schools, and running regression checks on form validation rules whenever disaster categories or school rosters change.

## Anything else?

This is a small, new project (December 2026, no stars yet) built by one education administrator for public schools with no IT staff. Its value is not scale but that a real government workflow depends on it during disasters. I maintain eight public repositories in the same spirit: practical tools for schools and multi-model AI agents.
