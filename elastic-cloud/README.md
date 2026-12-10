# Elastic Cloud teardown: what I noticed in a personal trial

By Arjun Shine, December 2026

## Summary

I used a free personal trial of Elastic Cloud Hosted. I wanted to see two areas the way a customer would: managing a deployment (the Control Plane area) and getting started as a new user (the Self-Service Cloud area). In the console and through the API, I resized deployments, restored a backup and turned on autoscaling. On the new-user side, I read the trial emails, tried "Build in your IDE" with a coding agent, connected an AI tool through MCP and set up host monitoring. I also ran Elastic Cloud on Kubernetes (ECK) on my laptop, to compare it with the self-managed product.

Elastic Cloud mostly worked, and several things were done well (listed below). I also found five things I'd look at more closely, plus a few smaller ones. These are the three I'd lead with:

1. **Planned changes look like faults.** During a resize, the console said a change was in progress. But the red warnings I saw didn't say they were expected, or when they'd clear. ECK showed the same pattern.
2. **The API's "healthy" field was true when the system wasn't ready.** It showed true on a stopped deployment, on one still starting, and during a resize. On ECK, the status briefly said "Ready" before the only node was ready.
3. **A trial deployment warned about a limit the user can't change.** A new, empty trial deployment said "Autoscaling limits reached" and advised a larger size that the trial doesn't allow. It never said this was a trial limit.

**How to read this.** These notes come from one trial account with sample data, plus one ECK test on my laptop. AI helped me plan the tests and write the scripts. My suggestions are ideas to check, not proven problems.

## What I did

**Managing a deployment (Control Plane)**
- I resized the main data nodes from 4 GB to 2 GB and back to 4 GB in the console, twice, watching the health, activity and monitoring screens. The second time (29 Nov), a script ran a test search about every 2 seconds during both changes.
- I took a snapshot (backup), restored one index under a new name, checked it, and deleted it.
- Through the API, I shut down my deployment, created a new one, resized it from 4 GB to 2 GB, and shut it down.
- I created a deployment with autoscaling on, started a machine learning job, and watched a machine learning node get added and later removed.
- On my laptop, I installed ECK on Kubernetes (Docker Desktop), created Elasticsearch and Kibana from Elastic's quickstart, changed Elasticsearch's memory both ways, and removed everything.

**Getting started as a new user (Self-Service Cloud)**
- I followed the first screens, the sample data, the Elastic AI Agent, and the trial and billing screens.
- I tried "Build in your IDE" with a coding agent in an isolated test container, using a limited key.
- I connected an AI coding tool to the deployment through MCP with a read-only key, asked it questions, and tried one write.
- I followed Kibana's guided OpenTelemetry host setup in a Linux test container until metrics and logs arrived.
- I looked at first-time setup for Observability and Security in a temporary Kibana space, and read the trial emails.

All of this was done between 26 Nov and 10 Dec 2026. Elastic Cloud may have changed since.

## What worked well

**Managing a deployment (Control Plane)**
- **The console showed that a change was running.** It had links to Activity and a Cancel button, and Activity listed each step with its duration.
- **Searches kept working during resizes.** All 251 searches I ran while a change was in progress succeeded (125 while shrinking, 126 while growing back). A typical round trip was about 0.9 seconds.
- **Resizes and creation were reasonably quick.** A resize took about 4 minutes. A new deployment had all three parts started in roughly 3 to 3½ minutes.
- **The API's check option helped.** A validation-only create and resize request let me check the change with Elastic before making it, without creating or changing anything.
- **Restore worked.** The restored copy matched the original's document count (4,675) and a revenue total.
- **Machine learning autoscaling worked without me.** When my job needed a machine learning node, one was added in about 2½ minutes, and it was removed about an hour after the job finished. While it waited, Kibana showed the clearest "this is expected" message I saw (below).
- **ECK was quick to start on a laptop.** The operator was running in 11 seconds. Elasticsearch and Kibana were green about 2½ minutes after I applied Elastic's quickstart, including about 5 GB of downloads.

![Kibana: Awaiting machine learning node, with a clear explanation](Teardown%20images/16-awaiting-ml-node.png)
*Kibana while autoscaling added a machine learning node (3 Dec): it says what's happening, that it's expected, and roughly how long it takes.*

![Activity: two Autoscaling triggered events, adding a 1 GB machine learning node and removing it](Teardown%20images/18-activity-ml-node-added-removed.png)
*The deployment's Activity page: the system added a 1 GB machine learning node (#elasticsearch-1) and later set it back to 0 (#elasticsearch-2), with no action from me.*

**Getting started as a new user (Self-Service Cloud)**
- **The Elastic AI Agent's answer matched my own chart** when I compared them over a fixed time window, and it showed its query.
- **MCP connected first time** with the key Elastic's docs describe. My AI tool answered three read questions correctly in 5 to 7 seconds and saw only the two sample data sets the key allowed. Elastic correctly refused its attempt to create a case, because the key was read-only.
- **The guided host setup was quick.** Metrics and a test log line arrived about a minute after I started the collector, and the page changed to "We are monitoring your host".

## Findings

### 1. Planned changes look like faults (Control Plane)

**What I saw:** During the resizes, the console said "Configuration change in progress". But a node showed red "Unhealthy" for a few minutes, a warning said Snapshot Lifecycle Management was not running, and during the first resize the shards page showed 3 "Unassigned" in red. In the screens I saw, nothing said these were expected during the change, or when they'd clear. All 251 searches I ran during the changes still succeeded.

![Overview: Configuration change in progress, with one instance marked Unhealthy in red](Teardown%20images/1-overview-change-in-progress.png)
*Overview during the 4 GB → 2 GB resize (29 Nov): the change is announced, but one instance is red "Unhealthy".*

![Health page: Changing configuration, with a Snapshot Lifecycle Management warning](Teardown%20images/2-health-warning.png)
*Health page, same change: a warning that backup management isn't running, with no note that it's expected.*

![Shards: 3 unassigned shards in red during the change](Teardown%20images/3-unassigned-shards.png)
*Shards page, same change: "Unassigned 3" in red, with no explanation or time to clear.*

**Also on ECK:** On my laptop, Kibana's health showed red while it was starting normally, and Kubernetes logged warnings such as "AssociationError … not configured". All of them cleared on their own within about 2½ minutes.

**Why it may matter:** Someone who doesn't resize often may not know whether to wait or cancel. I don't know whether experienced users find this confusing. I only found that the screens don't say.

**What I'd propose:** Mark warnings caused by a planned change as expected. Name the node being changed and how far along it is, and say when the warnings should clear. Keep showing real faults as faults.

**How I'd check it:** I'd look at support and cancellation data first, then test with a mix of new and experienced users. I haven't done this.

**Limits:** The test searched only sample data and was light. I didn't test writing data or heavy use, and I looked at some screens, not all of them.

### 2. The API's "healthy" field didn't show whether the system was ready (Control Plane)

**What I saw:** When I checked deployment status through the API, the top-level `healthy` field read `true` in four situations where the deployment wasn't ready or wasn't running:

- everything stopped, after a shutdown
- all three parts still starting, about a minute after creation
- a resize still pending
- once, at 22:47:18, while one of the two data nodes was down (this one is in my saved log, not a screenshot)

```
1 Dec
22:37:26  deployment healthy: True        (all three parts: status=stopped)
22:39:11  deployment healthy: True        (all three parts: status=initializing)
22:48:24  deployment healthy: True        (Elasticsearch: status=reconfiguring, change pending=yes)
```

![Shutdown finished: status stopped, but deployment healthy is True](Teardown%20images/4-api-all-stopped-healthy-true.png)
*After the first shutdown: all parts stopped, "deployment healthy: True".*

![Creation in progress: all parts initializing, but deployment healthy is True](Teardown%20images/5-api-starting-healthy-true.png)
*About a minute after creating a new deployment: everything "initializing", "deployment healthy: True".*

![Resize in progress: change pending, deployment healthy is True](Teardown%20images/6-api-resize-pending-healthy-true.png)
*During the API resize: Elasticsearch "reconfiguring", change pending, "deployment healthy: True".*

**Also on ECK:** When I changed Elasticsearch's memory on my laptop, the status said green and "Ready" at 21:18:58, while the only Elasticsearch node was still not ready (0/1). The empty NODES column was the only clue. By the next check, 4 seconds later, it was ready.

![ECK: green and Ready while the only pod is 0/1](Teardown%20images/17-eck-green-ready-pod-not-ready.png)
*My ECK test (7 Dec): at 21:18:58 the Elasticsearch line says green, Ready, while its pod is 0/1; at 21:19:02 the pod is 1/1.*

**Why it may matter:** A script or monitor that checks only this field could decide the system is ready when it isn't. I had to read each part's status and "change pending" as well.

**What I'd propose:** Ask engineering what the field is meant to say. Then either document it clearly or add a separate readiness value.

**How I'd check it:** I'd look for support cases and community questions about deployments that were reported healthy but weren't ready. I'd also look at how customers' automation decides that a deployment is ready. I haven't done this.

**Limits:** One trial account, two deployments, and one ECK run each way. A stopped deployment may reasonably count as healthy, and a few seconds' lag on ECK may be by design. What wasn't clear to me was what the fields mean. I didn't look up how Elastic defines them, so I wouldn't call it a bug.

### 3. A trial deployment warns about an autoscaling limit the user can't change (Control Plane and Self-Service Cloud)

**What I saw:**
- **While creating the deployment:** with autoscaling on for data, the main data tier showed a red "LIMIT REACHED" badge before anything existed. Its tooltip recommended "increasing your maximum size per zone", but every size above the starting 4 GB was greyed out.
- **After creation:** the brand-new, empty deployment showed a yellow "Autoscaling limits reached" banner with the same advice.
- **The explanation was somewhere else:** the banner's "Learn more" link opened a docs page that doesn't mention trials, and the link pointed to a section that isn't on the page. The reason is on a different docs page, "Autoscaling in ECE and ECH": trial deployments can't autoscale beyond the trial size. The screens I saw didn't say so.
- **No email:** the docs say an email is sent when a tier reaches its maximum. I didn't get one in about 10 hours.

![Create screen: LIMIT REACHED badge and tooltip](Teardown%20images/14-limit-reached-tooltip.png)
*Create screen (3 Dec): "LIMIT REACHED" before the deployment exists, and the tooltip's advice.*

![The maximum-size list: 8 GB and above greyed out](Teardown%20images/15-larger-sizes-greyed.png)
*The same tier's size list: the larger sizes the tooltip points to are greyed out, with no reason shown.*

![Overview: Autoscaling limits reached banner on a new deployment](Teardown%20images/13-overview-autoscaling-limits-banner.png)
*Overview of the new, empty deployment (3 Dec, 10:09): the warning appears straight away.*

**Why it may matter:** A trial user is told to fix something they can't fix, on a deployment that is working normally. They may think the deployment is too small or broken, when the warning only reflects the trial cap. This is also the moment when an honest "this is a trial limit, and here's what a paid plan allows" message could help them decide whether to upgrade.

**What I'd propose:** On trials, replace the warning with a short note that names the trial limit and says what changes after subscribing. Show "limit reached" only when a tier has actually grown to its maximum. Fix the "Learn more" link.

**How I'd check it:** I'd see how often trial users open the autoscaling settings or contact support after seeing the banner. I'd also check whether trial-to-paid conversion is different for trials that turned on autoscaling.

**Limits:** One trial deployment. I didn't check a paid account, so I don't know how the badge behaves there.

### 4. The "Build in your IDE" setup (Self-Service Cloud, agent onboarding)

**What I saw:** I ran the setup in an isolated container with a coding agent and a limited, read-only key (Elastic skill version 0.3.0, command-line tool version 0.7.0).

- The status command said "auth failed (403)", although the same key could read the sample data. The 403 came from the command's version check, which needs a permission the limited key didn't have.
- The data-loading command in the Elastic skill failed with the version of the Elastic command-line tool I installed.
- The copied prompt didn't say that git and the command-line tool were needed first, and my container had no git.

![Status command reports auth failed (403) for the limited key](Teardown%20images/10-auth-failed-403.png)
*The status command's message for a limited key.*

![The same key can count the sample data](Teardown%20images/11-same-key-count-works.png)
*The same key, reading the sample data: 4,675 documents, no failed shards, and a warning that the version couldn't be detected.*

![Bulk load failed with invalid JSON, and nothing was loaded](Teardown%20images/12-bulk-load-failed.png)
*The skill's data-loading command failed; the agent stopped, explained, and confirmed nothing was loaded.*

**Why it may matter:** "Auth failed" makes it sound like the key is wrong, when it's only missing a permission. A first-run command that fails at the loading step may stop a new user.

**What I'd propose:** Say what's needed before the setup starts. Report a missing permission as "not permitted". Test the skill's commands against the current release of the tool.

**How I'd check it:** I'd track how many people who copy the setup prompt get a successful first data load, and at which step the others stop.

**Limits:** One run, one agent, my own container and my own rules. My container was minimal, so the missing git may not affect most developers. The command-line tool was labelled a technical preview, and I haven't retested with newer versions.

### 5. Trial emails: a broken button and the wrong product (Self-Service Cloud)

**What I saw:** I created a Hosted deployment, and my account had no Serverless project. My welcome email still told me to "get started with your fully managed Elasticsearch Serverless project", and its subject was spelled "Elasticssearch". A later email, "Explore search capabilities with Elastic Cloud" (30 Nov), had a main button, "Try with examples", that showed raw code instead of its label. When I clicked it, I got "Page not found". In the email's source, the button's address still had the template text `<project-id>` where my project's ID should have been.

![Welcome email: subject "Elasticssearch" and "Elasticsearch Serverless project"](Teardown%20images/7-welcome-email-serverless.png)
*Welcome email (26 Nov): a Serverless project, although I had created a Hosted deployment, and a misspelt subject.*

![The Try with examples button shows raw code](Teardown%20images/8-email-button-raw-code.png)
*Later email (30 Nov, opened 1 Dec): the button shows code before its label. (The yellow highlights are from my Gmail search.)*

![Page not found after clicking the button](Teardown%20images/9-email-button-page-not-found.png)
*Clicking the button (1 Dec, 10:32 PM): "Page not found".*

**Why it may matter:** A new user who follows the wrong product's instructions, or hits a dead button in an early email, may stop before getting a first useful result.

**What I'd propose:** Choose the email content based on the product the user created. Check the rendered email and its links before sending.

**How I'd check it:** I'd track the share of welcome emails that match the product created (target: all) and the broken-link rate (target: zero).

**Limits:** I only saw my own emails, so I don't know how many people were affected. I clicked the button once.

## Smaller observations

**Self-Service Cloud**

- **Sample prices didn't match the source data.** In the sample eCommerce data, the source prices 11.99 and 49.99 total 61.98, but the page showed $11.99, $50.00 and $61.97. The price fields use a low-precision number type (`half_float`), and most order totals I compared differed from the source at two decimals. The prices also show "$" although the data is marked EUR. ***Idea:*** *use a fixed-precision type for prices, and match the currency label.*
- **"Sold Products per Day" counts orders, not products.** Its formula counts records per day, and each record in this data is one order that can hold several products. So the number is likely lower than the products sold (I didn't open every setting). ***Idea:*** *rename it "Orders per Day", or add up quantities.*
- **Nothing in the trial and Billing screens I viewed, the "trial expired" dialog, or the "almost over" (8 Dec) and "ended" (10 Dec) emails said what happens to the deployment.** Elastic's sign-up documentation says it's suspended and, after 30 days without subscribing, permanently deleted. The dialog offers Subscribe or "Extend your trial". One click on Extend restarted the trial for 7 days, and a confirmation email followed. That's handy, but I clicked it by accident, so a confirmation step may be worth considering. ***Idea:*** *say on the expired screen what happens to the deployment and its data, and by when.*

![Trial expired dialog: View current usage, Simulate price, Extend your trial, Subscribe](Teardown%20images/19-trial-expired-dialog.png)
*The console's dialog when the trial ended (10 Dec): it offers options but doesn't say what happens to the deployment or data.*

- **Opening the Security view in a second space was followed by two packages installing.** Their items, including two Elastic Defend dashboards, were recorded in my Default space. The screens I captured didn't announce it, and no detection rules were set up in that space. This may be intended.
- **MCP offered all 37 tools to my AI tool, including ones that change or delete data,** although my key was read-only. Nothing in the list marked which tools change data or which ones the key could use. Elastic refused the write I tried, but the error ("Unauthorized to access case configurations") named a setting instead of saying the key can't create cases. Elastic's docs say that in versions 9.2 to 9.5 the MCP server doesn't exclude any built-in tools. The MCP address is also four clicks deep, under the Tools library. ***Idea:*** *mark tools that change data, and let a key's permissions limit the tools offered.*
- **The guided host setup created an API key each time I opened the page,** and showed it in plain text in the setup command. Over two visits I ended up with three keys. Nothing on the page said a key had been created. The keys appeared only under the "Managed" tab of API keys, which I first took to mean "managed by Elastic". ***Idea:*** *say on the page that a key was created and how to revoke it, and reuse it on a return visit.*
- **The managed logs dashboard showed "An error occurred" when I opened it before the first log arrived.** It kept showing the error after logs arrived, until I reloaded the browser page. The field it said was missing was in the data. ***Idea:*** *say "no logs yet", and recheck when data arrives.*

**Control Plane**

- **The "Equivalent API request" includes `"prune_orphans": true`,** which Elastic's API reference says removes resources not listed in the request. The screen I saw didn't explain it. Someone who copies the request and trims it could remove parts of a deployment. ***Idea:*** *explain it beside the request.*
- **The restore review summary left some settings out** (global state, aliases, partial restore), although the JSON view showed some of them.
- **The create screen's price didn't show what autoscaling could cost.** With autoscaling on, it listed today's hourly price and said "Autoscaling can change size and price", but gave no price at the maximum sizes. ***Idea:*** *show the price at the autoscaling maximum next to today's price.*
- **ECK's quickstart had small gaps.** The page said the first step creates 7 resource types, but 12 were created. Its curl example needed an extra option on Windows. The install and quickstart pages I read had no uninstall steps, so I removed everything in reverse order myself. ***Idea:*** *keep the list current, add Windows notes and an uninstall section.*
- **On ECK, a one-node Elasticsearch stopped answering for about 30 seconds during a memory change.** That's expected with one node and no copy. It's a useful contrast with Cloud, where searches kept working during resizes across two zones.

## What I did not test

Some things needed payment, a new account or a company setup, so I left them out. These are the subscribe and payment flow (I added no card), marketplace sign-up, outside platform integrations, a paid account's autoscaling, and a timed signup from the start. I also didn't complete a Security setup, run ECK with more than one node or on a real cluster, or test upgrades. Nothing here covers heavy workloads, writing large amounts of data, other regions or other users. I haven't spoken to Elastic users, so I don't know which of these matter most to them.

## How AI was used

AI helped me plan the tests, write read-only scripts, explain results and draft this document. It also made mistakes. In the coding-agent test, a total for two items was saved as one product's price, and an AI-assisted review that I approved missed it. I caught it in a later check and confirmed it in Elastic's console. I used one-day, limited keys and removed them afterwards, and I used previews and validation-only checks before the API changes. In the coding-agent test, its default mode ran its first read-only commands without asking, so I switched to approving each step. In the ECK test, AI ran the install and the first memory change faster than I could follow. So I typed the second change and the clean-up myself, and that's where I saw the early "Ready". The conclusions and the wording of my suggestions are mine to defend.

## Method notes and evidence

- All checks were read-only, apart from the changes to my own trial deployments and the local ECK test. I removed the test keys, containers and downloads afterwards, and I entered no payment details.
- The ECK test ran on my laptop (Docker Desktop Kubernetes, one node), not on the trial. Its timings come from a log of checks every 3 seconds, so they're accurate to a few seconds.
- Resize and API timings come from saved logs, checked about every 20 seconds. Times are my local time (IST).
- Screenshots are cropped to remove account details. The result files and the full set of screenshots are kept privately with my notes.
- Numbers from my trial are from sample data and don't describe Elastic's customers.
