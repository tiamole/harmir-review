# HARMIR review study: participant website

Static website for the HARMIR human review study: blinded relevance judging of Bolognese search results, writing searches, adjudication, and expert review of a Bolognese and a Finnish grammar. The site is in English and Italian (`it/`); the Italian version is a draft awaiting review by a native speaker.

**Status: preview.** The study is not yet open to participants.

- The site has no server-side code, cookies or analytics. The review page (`review.html`) runs in the participant's browser and sends nothing; participants export a results file and email it to the study team.
- Review tasks are added to `p/` only when the study opens. Each task file is encrypted under its reviewer's personal access code; codes are sent to reviewers individually and are never stored here. `p/practice.json` is the open practice round.

This repository is generated with `harmir review-site` from the study's research code. Do not edit it by hand: change the sources and rebuild.
