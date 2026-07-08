# OurCRM Roadmap

OurCRM ships in milestones named for the capability set they deliver, not a version number. `python-semantic-release` assigns the actual version automatically from commit history, so milestone boundaries and version numbers are intentionally decoupled — see [#2](https://github.com/UnsophisticatedBadger/OurCRM/issues/2).

## Foundation — Complete
Developer infrastructure: the CI pipeline and automated release/versioning workflow. No user-facing surface — this milestone exists so every later one ships reliably.

## Secure Shell — In Progress
Authentication & Security (master password, recovery password, encrypted database, login/logout, auto-lock, password recovery and change) and the App Shell (navigation, dashboard, settings, global search). This is the first milestone with a running, securable application — see the [Authentication & Security](Authentication-and-Security) wiki page.

## MVP
Contacts, Leads, MLS Integration (HAR MLS), Telephony (Google Voice click-to-call), and the infrastructure needed to run reliably day to day (logging, update checks, database indexing, installers). This is the first milestone an agent could use for real work.

## Extended CRM
Properties, Transactions, Calendar & Showings, and Tasks — rounding the app out into a full pipeline from lead to closing.

## Production
Notifications, Backup & Recovery, and Import & Export, plus auto-generated PDF documentation — hardening the app for reliable daily production use.

## Post-Production
Email integration and AI Features (lead qualification, AI drafting, natural-language search) — planned for after the v1.0 production release.

---

For story-level detail on any milestone, see the individual story docs under `docs/` in the repository.
