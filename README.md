# Naija Path by TIZZITECH

GitHub/Vercel-ready **development foundation**, not a completed production service. HTML/CSS/vanilla JavaScript + Express.

## Run locally
`npm install` then `npm test` and `npm start`. Open http://localhost:3000.

## Deploy
Create a GitHub repository and push these files. In Vercel choose Add New > Project > Import Git Repository and select it. Set Framework Preset to Other if needed. Check `/api/health` and the homepage after deployment.

## Scope
- Clean responsive homepage, 14 pathway names, 12 behavioural and resource questions, autosave, explainable preliminary top-two matches.
- Security baseline: Helmet CSP, no secrets in frontend, no user data uploaded to server.
- Automated matcher tests and GitHub Actions CI.

## Before public launch
- Verify Vercel Express deployment and mobile browser behaviour.
- Review and validate questionnaire/matching with Nigerian learners; current rules are **not trained or scientifically validated**.
- Add consent-aware data collection and legal review for Nigerian data protection, especially minors.
- Add PostgreSQL, server-side session authentication, rate limiting, API input validation, secure admin, audited authorization, logging and monitoring.
- Add verified free resources and full roadmaps; implement Mentor Tizzi via a server-only API with abuse limits.
- Conduct OWASP ASVS review, accessibility and performance audits, penetration testing, backups and restore drills.

## GitHub workflow
Work in feature branches; review Vercel preview deployments and merge to main only after CI passes. Never commit `.env` or credentials.
