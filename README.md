# midwest-labs

A home engineering program: a house full of technology is run the way a small company runs its systems. The lights, the network, the servers, a few useful apps and the recipes live in eleven organized, tested and documented repositories, so they keep working and are easy to improve.

The owner leads all engineering work: what to build, how, and in what order. Claude does the testing, the automation and the tough second look, so every change is checked against the real system before it counts as done.

## What has been built

| Layer | What it does |
|---|---|
| **Home automation** | A production Home Assistant setup: lighting, climate, sports, weather and daily-use dashboards. A merge to main deploys it. A gallery repo photographs every dashboard view twice a day so screens can be reviewed without opening them. |
| **Infrastructure** | One main server runs everything as code: a dashboard and data-collection stack, a media stack, and a monitoring stack (metrics, logs, alerts, image vulnerability scans). A second always-on machine keeps DNS up if the main one goes down and watches it from outside. |
| **Alerting** | An alert reaches the owner's phone and is also recorded as one issue per incident in a private alert feed. A Claude triage routine reads each new incident and leaves a note with a first read of what happened. It is advisory: it cannot change anything. |
| **Security** | A home network scanner finds what is connected and reports what changed. What the home exposes to the internet is assessed on a schedule. Every repo is secret-scanned before commit and in CI, and every credential has a rotation schedule. |
| **Apps and data** | A stock research tracker, a smoking recipe site and an inventory of everything owned, one record per item. |
| **Program** | A hub repo holds the rules, decisions and plans every other repo follows. Work is tracked on one backlog board, and a status page built from it shows the health of every service and repo at a glance. |

## How it fits together

Every repo is a piece of one system. The hub sets the rules; the server repo deploys itself by pulling main; the monitoring stack watches the hosts and the apps; an alert reaches the phone, is recorded as an issue, and gets a first triage note from Claude for the owner to act on.

## What changed recently

- **Releases.** The hub now has a release process: a numbered version, a release record with a go/no-go checklist and rollback plan, and a GitHub Release built by a validating workflow. The owner signs off and pushes the tag; Claude never tags. Version 1.0.0 is the first.
- **Features as one branch.** Larger work is a Feature: one branch, one commit per story, one approval. A check fails a branch that has fallen behind main.
- **Alert feed and triage.** Incidents are recorded as issues, and a Claude routine triages each new one. It was tested with a forced incident and with an injected instruction in an alert, which it did not obey. Its limits are written down.
- **Platform status page.** A daily page reads the backlog, the repos and the monitoring stack, and shows a scorecard per repo plus service health and firing alerts. A source it cannot read shows as unknown, never as healthy.
- **Owner-triggered host actions.** A decision record defines named, owner-run actions on the main server, so fewer steps are copy-and-paste.
- **Exposure assessment.** A recorded review of what the home network exposes to the internet, with a daily check.
- **Expert reviewers.** Advisory Claude reviewers for areas such as security, networking, databases and food safety. They advise and never sign off.
- **Guardrails for instruction files.** Automated checks keep Claude's instruction files short, current and free of history, and a hook loads each repo's rules when a session first touches it.
- **Database credential rotation and retired pieces.** Database credentials were rotated and the follow-up recorded. An old dynamic-DNS updater and a duplicate Grafana screenshot job were retired.

## How it is managed

- **One backlog.** Every piece of work is an issue on one board: epics hold features, features hold stories. No work happens without one, and it moves from backlog to sprint to done.
- **Every change is a pull request.** Work happens on a branch, never on main. Commits are signed.
- **Checks run before anything is trusted.** A fail-closed scan covers secrets (full history), code, dependencies and container images. "Fail-closed" means a check that cannot verify blocks instead of skipping.
- **Testing is not optional.** A change is validated against the real system, not just "it should work". The pull request says what was exercised and what was not.
- **Documentation moves with the change.** Rules, decisions and runbooks update in the same pull request, and the wikis rebuild on their own. Fifteen written decision records explain why the big choices were made.
- **Claude has a defined role.** It tests, automates and challenges the work. It does not decide scope or architecture, and it cannot reach the live servers on its own: the owner runs host steps.

## How it is maintained

- **Health at a glance.** Dashboards show the state of every stack, and the status page summarizes them. Alerts reach the owner's phone, and each incident also becomes a record.
- **The server updates itself from main.** It pulls its configuration every few minutes and restarts what changed. Dependency updates arrive monthly in grouped pull requests.
- **Security hygiene on a schedule.** Container images are scanned weekly, credentials are rotated on a calendar, and a network scan flags new devices.
- **Resilience.** DNS has a second server, and databases and dashboards are backed up on a schedule.
- **Lessons are written down.** A case study records the decisions and mistakes made while building this, and feeds a planned training curriculum for non-engineers building with AI.

## Where the work is headed

| Focus | Why it matters |
|---|---|
| **Operations ticketing and MCP-enabled workflows** | Let alerts, tickets and runbooks work together, building on the triage routine |
| **Safe host automation** | Put the owner-triggered, named actions into use on the main server |
| **Runtime and runner upgrades** | Keep languages, base images and the build machines current |
| **Dashboards worth looking at** | Fewer, clearer screens in daily use |
| **Training curriculum** | Turn these working patterns into modules others can follow |

## Honest limits

- It is a solo program. Review and CI-before-merge are habits, not enforced gates, because branch protection is not available for private repos on the current plan.
- Some steps stay manual on purpose: live host changes are run by the owner.
- The triage routine's cost and behavior under a burst of alerts have not been measured.
- Whether to adopt a heavier review process is undecided, deliberately.
- The backlog board is the live source for status. This page is the big picture and is updated by hand.
