# Open Hardware Index — Maintainer Guide

## Purpose
Publish an indexable static catalogue of open hardware projects and related technical reference pages.

## Current status
GitHub Pages is enabled and a build workflow exists. Verify the latest workflow run, upstream catalogue access and generated output before claiming current completeness or availability.

## Operator instructions
Read README.md, MISSION.md and GOALS.md. Review build_site.py and .github/workflows/build.yml before changes. Validate generated pages, sitemap, feed, canonical URLs, structured data, image paths, robots rules and IndexNow key consistency. Preserve original IDs, attribution and external links.

## Evidence and release gates
Use DESIGNED, COMMITTED, CI_PASSED, SCHEMA_VERIFIED, STAGING_VALIDATED, DEPLOYED, CONNECTED, OPERATIONAL and REVENUE_ACTIVE as separate evidence-backed states. A successful build or responding URL is not proof of commercial operation. Use PRs, inspect exact workflow runs and preserve rollback. Production changes require explicit owner approval.

## Security
Never commit credentials, tokens, private keys, payment data or private customer records. The private SSG Master Index is https://github.com/Secure-Supplies/ssg-master-index.
