# 하나님의 절기 — Current handoff
Updated: 2026-12-26 (Korea)

## Priority
Project 3 of 4. Work after PRAYER LAMPS and 아침편지 unless a critical issue requires attention.

## Product direction
- Korean brand: 《하나님의 절기》.
- Global independent Bible/calendar/QT platform; English and Korean first, expandable to more languages.
- Device language takes priority over geographic location.
- Show the user's local date alongside Jerusalem feast-calendar dates.
- Core purpose is biblical time, Hebrew-calendar orientation, Scripture reading and daily QT. It is not merely a Jewish calendar, feast encyclopedia or devotional archive.
- Reading plans and daily Scripture/QT are core; devotional book exports and multi-year archives are secondary.

## Hosting and data
- User previously confirmed Supabase Pro account and intent to operate a dedicated project/server for this app.
- Do not assume production database, domain, deployment or source status without checking current connected services.
- Do not delete existing project resources or data.

## Last known development context
- Development version v0.57 had automated checks and build passing, with mobile/desktop browser flow review underway.
- Original Bible source download was previously deferred due to internet limitations.
- User requested continued completion-focused QA across the apps and no unnecessary repetitive changes.

## Next actions
1. Inspect current repository HEAD, open issues/PRs, Vercel project and Supabase project before editing.
2. Recover current implementation status and compare with v0.57 notes; do not assume v0.57 is still latest.
3. Prioritize core calendar/feasts, Scripture reading, daily QT, language switching and responsive mobile/desktop behavior.
4. Verify date/time handling, Jerusalem date mapping and source/licensing of Bible text.
5. Record actual test/build/deployment evidence before marking complete.

## Release rule
No production release or destructive migration without explicit user approval and verified backups.



## Unified operating and handoff standard — 2026-12-26

### Portfolio governance
- Manage all four projects from one ongoing conversation/central workflow; do not split project management across multiple chats unless necessary.
- Fixed priority: (1) PRAYER LAMPS, (2) One Letter, One Moment / 아침편지, (3) 하나님의 절기, (4) personal 원룸관리.
- ChatGPT acts as the day-to-day project manager and technical execution lead: maintain plans, inspect state, implement approved work, diagnose defects, coordinate testing, track resource use, and keep handoff records current.
- The user owns product vision and final decisions on major product/design choices, paid plan or budget changes, production data changes, destructive migrations, and production release approval.

### Outcome-first delivery
- The goal is a usable, stable, released service, not endless coding or repeated QA.
- For each project, maintain explicit release criteria, a target milestone/date, remaining blockers, and a next deliverable.
- Once required release criteria are met, stop adding nonessential features and move to release and operational verification.
- Report concrete user-visible outcomes, release readiness, blockers, and next result; test counts alone are not a definition of success.

### Efficient quality and resource control
- Separate design/planning, implementation, verification, and deployment.
- Use risk-based verification: L1 local/static/unit checks for small low-risk changes; L2 relevant integration checks for completed features; L3 full release-candidate, security, PC/mobile, and production-readiness checks before release.
- High-risk changes (authentication, authorization, payment, privacy, data migration/deletion, storage access, production configuration) always receive dedicated verification regardless of change size.
- Avoid duplicate CI runs, unnecessary full-suite tests, and needless Vercel preview deployments. Batch related low-risk changes and use targeted tests first.
- Never skip required safety checks to save usage. Retry failed jobs only after identifying a plausible cause or making a meaningful correction.
- Track GitHub Actions, Vercel, and Supabase usage separately. Do not change paid plans, budgets, or incur new charges without the user's explicit approval.

### Safety, evidence, and continuity
- Keep each project's repositories, branches, environments, databases, and production data isolated.
- Preserve existing baselines and user data. No destructive migration, deletion, production configuration change, or release without explicit approval and a verified recovery path where applicable.
- Distinguish verified facts from assumptions. Never report a build, test, deployment, feature, or release as complete without current evidence.
- Keep this HANDOFF_CURRENT.md updated with current branch/commit, baseline, completed outcomes, test evidence, unresolved blockers, resource constraints, next exact action, and release criteria.
- On any conversation change or interruption, read this handoff and inspect the live repository/service state before resuming; do not assume old status is still current.

### Portfolio reporting
- Maintain the priority order above while allowing a blocked higher-priority project to wait for external resources; use that time for safe, non-resource-intensive preparation on the next project without changing priority.
- Provide concise progress reports focused on completed results, verified status, remaining blockers, resource use, and the next deliverable.
