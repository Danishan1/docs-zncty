# **Senior Technical Support Engineer L2 — Master Cheat Sheet**

This is your condensed day-to-day reference for handling tickets, troubleshooting, prioritising, escalating to Dev, communicating with clients, and managing your Tier 2 workload at Zencity.

The main principle to remember:

> **Investigate accurately → assess impact → score correctly → route to the right team → keep everyone updated → verify the fix → close properly.**

# **1. Your role as Tier 2**

You own the technical investigation and escalation side of Support.

Your main responsibilities:

- Review tickets escalated from Tier 1 and tickets in the Internal Support queue.
- Investigate technical issues before escalating.
- Reproduce bugs and gather evidence.
- Create detailed Jira tickets using the escalation workflow and Jira template.
- Select the correct Jira project/team, priority, and labels.
- Follow up with developers against Dev SLAs.
- Keep Zendesk tickets updated and clients informed.
- Verify fixes when Jira tickets are completed.
- Support technical domains such as SSO, APIs, user management, Listen data sources, 311 integrations, Post-Interaction surveys, and GovFlow.
- Cover other Tier 2 agents when needed.
- Escalate Urgent and High cases to the Support Team Lead.

**Remember:** Tier 2 does not independently approve incident declarations or send unapproved incident communications. The Support Team Lead and R&D leadership own those processes.

# **2. Ticket handling: your standard workflow**

1. **Pick up the ticket**

   Assign it to yourself, set status to Open, and check the conversation history.
2. **Acknowledge the requester**

   Use `Open::Request received` for a new email/web ticket. Respond within the applicable first-reply SLA.
3. **Understand the issue**

   Identify the client, module, affected users, expected behaviour, actual behaviour, first occurrence, and deadline.
4. **Investigate**

   Check Expected Behaviours, Troubleshooting docs, Slack, previous Zendesk tickets, Help Center, test accounts, screenshots, Loom, and Datadog.
5. **Reproduce and check scope**

   Aim to reproduce within 30 minutes and check at least 3 customers. If you cannot reproduce, inspect the user's session and logs.
6. **Score the ticket**

   Use `zc-ticket-triage`. Score Zendesk priority and Jira severity separately.
7. **Route correctly**

   Solve known behaviour, handle technical work yourself if appropriate, or escalate to Tier 2/Dev/Team Lead/DevOps.
8. **Keep the ticket updated**

   Follow the pausable update SLA. Track the next update deadline.
9. **Verify and close**

   When Dev marks Jira Done, verify the fix, communicate the result, and close with the appropriate macro.

**Before escalating, always ask yourself:**

- Can I reproduce it?
- Is it affecting one user, one customer, or multiple customers?
- Is there a workaround?
- Is this expected behaviour?
- Have I checked existing tickets or Jira issues?
- Do I have enough evidence for the developer to investigate without starting from scratch?

# **3. Ticket priority and Jira severity**

This is one of the most important things to remember.

**Zendesk priority and Jira severity are scored separately.**

- Zendesk priority controls Support SLA and Team Lead escalation.
- Jira severity controls Dev SLA and engineering urgency.
- They do not map one-to-one.

## **Immediate Urgent / Highest triggers**

Stop normal scoring and assign Zendesk Urgent + Jira Highest when a qualifying trigger is confirmed:

- Whole platform down.
- Core end-user module down: Listen, Ask, Communicate, or ZencityOS.
- Users at different customers cannot log in.
- 5+ end users at 2+ customers reporting the same issue within the documented trigger window.
- Executive determines urgency.

Important conflict

The priority rules and Incident Protocol use a **12-hour** window for the 5+ users / 2+ customers trigger. The Support On-Call workflow says **24 hours**. Verify with the Support Team Lead rather than silently choosing one.

## **Severity grid to remember**

| Impact                         | Zendesk: multiple / one customer / one user | Jira: multiple / one customer / one user |
| ------------------------------ | ------------------------------------------- | ---------------------------------------- |
| Blocked, no workaround         | Urgent / High / High                        | High / High / High                       |
| Internal workaround only       | High / Normal / Normal                      | High / Medium / Medium                   |
| Degraded, workaround available | Normal / Normal / Normal                    | Medium / Medium / Medium                 |
| Visual / edge issue            | Normal / Low / Low                          | Medium / Low / Low                       |

Employee-reported visual/UX/edge issues are Low in both grids.

## **Priority adjustments**

- Repeat reports from 2+ different users: Zendesk at least High.
- Jira at least High for repeat reports only when reports are 12+ hours apart.
- Key account: ARR above $50K, parent ARR for secondary accounts, or regular power user. Raise Zendesk one level, capped at High. No Jira change.
- Visual issue repeat: capped at Normal Zendesk and Medium Jira; key-account adjustment does not apply.
- Never raise a ticket to Urgent through an ordinary adjustment.

## **Ticket types**

| Type     | Meaning                                                                   |
| -------- | ------------------------------------------------------------------------- |
| Question | How-to, configuration, clarification                                      |
| Incident | One occurrence reported by one requester                                  |
| Problem  | Underlying issue behind one or more incidents                             |
| Task     | Client work, configuration, implementation, data request, feature request |

A Zendesk ticket of type Incident does **not** automatically trigger the Incident Protocol.

# **4. SLAs: know these numbers**

Support hours: **Monday–Friday, 04:00–21:00 ET**.

`h` = business hours. `d` = business days. One business day = 17 business hours.

## **Tier 2 — escalated from Tier 1**

| Priority | First reply | Pausable update | Requester wait |
| -------- | ----------- | --------------- | -------------- |
| Urgent   | 15 min      | 3h              | 24h            |
| High     | 1h          | 6h              | 72h            |
| Normal   | 2h          | 48h             | 240h           |
| Low      | 5h          | 72h             | 720h           |

There is no next-reply target for this Tier 2 SLA.

## **Tier 1 — email/web**

| Priority | First reply | Next reply | Pausable update |
| -------- | ----------- | ---------- | --------------- |
| Urgent   | 15 min      | 20 min     | 4h              |
| High     | 30 min      | 2h         | 8h              |
| Normal   | 2h          | 4h         | 48h             |
| Low      | 4h          | 24h        | 72h             |

## **Tier 1 — chat**

- First and next reply: 3 minutes for all priorities.
- Pausable update: Urgent 1h, High 2h, Normal 4h, Low 24h.

## **Internal Support form**

| Priority | First reply | Next reply | Pausable update |
| -------- | ----------- | ---------- | --------------- |
| Urgent   | 15 min      | 2h         | 4h              |
| High     | 1h          | 4h         | 24h             |
| Normal   | 2h          | 24h        | 72h             |
| Low      | 5h          | 48h        | 120h            |

## **Dev Jira SLAs**

| Severity | First reply | Status update | Dev work | Total resolution |
| -------- | ----------- | ------------- | -------- | ---------------- |
| Highest  | 30 min      | 2h            | 8h       | 24h              |
| High     | 4h          | 2d            | 2d       | 3d               |
| Medium   | 2d          | 4d            | 7d       | 14d              |
| Low      | 10d         | 3w            | 2w       | 1 month+         |

- Highest uses calendar time.
- High, Medium, and Low use business time.
- High or Highest bug missing Dev SLA requires a mini retro.
- Don't promise a client a developer's target date. Give the next update time instead.

# **5. Escalation: who gets what?**

| Situation                         | Action                                              |
| --------------------------------- | --------------------------------------------------- |
| Known behaviour / how-to          | Resolve using knowledge and macros                  |
| Medium / Low technical bug        | Tier 2 investigates and creates Jira                |
| High                              | Escalate to Support TL immediately and create Jira  |
| Urgent / Highest                  | Support TL immediately; Incident Protocol           |
| Highest outside engineering hours | Page engineering on-call if paging criteria are met |
| Security / data exposure concern  | DevOps immediately; no public-channel details       |
| Feature request                   | Product Feedback route, not a bug Jira              |
| Task / implementation request     | Route as a Jira task where appropriate              |

**Tier 1 → Tier 2:** use `Internal::Escalate to Tier 2` for email/web/internal tickets. For chat, use `Chat::Escalate to Tier 2`.

**Tier 2 → Dev:** use `zc-support-escalation` and the Jira Ticket Template. Approve its proposed content before submitting.

After Jira creation:

1. Link Jira to Zendesk using the Jira app.
2. Apply the appropriate private Jira macro.
3. Set the ticket to Pending Dev.
4. Tell the requester that the issue has been escalated.
5. Track the next client update.
6. Follow the developer SLA.

# **6. Jira ticket creation: what developers need**

Never create a vague Jira ticket like “Feature not working.”

Use:

**Title:** `[Component] Short description of problem (client name, if one client)`

Include:

- **Summary:** what is broken, for whom, since when, workaround.
- **Links:** related Jira issues.
- **Technical details:** client name/ID, survey group, user/data source/item IDs, reference URL, environment, browser, device, role.
- **Logs:** Datadog URL, exact error, timestamp.
- **Current behaviour:** what happens now and what you tried.
- **Expected behaviour:** what should happen.
- **Steps to reproduce:** numbered, clear steps.
- **Evidence:** screenshots, recordings, logs.
- **Impact:** affected users/customers, blocked actions, deadline.
- **Severity and SLA:** reason for severity and applicable resolution target.
- **Acceptance criteria:** how Dev knows the issue is fixed.

## **Jira team ownership**

| Product / component           | Team                               |
| ----------------------------- | ---------------------------------- |
| CV > Ask / Listen / ZencityOS | Understand                         |
| CV > Resident Engagement      | Resident Engagement                |
| CORE, DEVOPS, AAAA, DP        | Leave Team empty; dev lead assigns |

Understand owns Ask Managed/Post-Interaction, all Listen, Communicate Social Media Management and Contacts, and ZencityOS.

Resident Engagement owns Ask DIY, Communicate Content Pages, survey/content builders, Surveys Conductor builder, and RFA.

Mohammed Turshan still owns most ZencityOS and Contacts under Understand.

## **Jira labels**

- Always add `jira_escalated`.
- Add 1–2 subject/component labels.
- Maximum 3 labels besides `jira_escalated`.
- Reuse an existing label exactly when possible.
- Don't use client names, dates, or dev-only labels.
- New labels require Tier 2 approval.

Examples: `survey-conductor`, `distribution-management`, `social-media-mgmt`, `listen-dashboard`, `diy-surveys`, `content-pages`, `rfa`, `sso`, `user-management`.

**PLT ID:** include for platform/client issues. Not needed for Ask/Listen survey issues; survey group ID is enough.

# **7. Datadog: your investigation essentials**

Use Datadog to confirm technical evidence, not to guess.

## **Basic query structure**

```plaintext
service:surveys-conductor -env:staging status:error
```

Useful syntax:

| Need                  | Query                              |
| --------------------- | ---------------------------------- |
| One service           | `service:service-name`             |
| Multiple services     | `service:(service-a OR service-b)` |
| Service family        | `service:start*`                   |
| Errors                | `status:error`                     |
| Errors + warnings     | `status:(error OR warn)`           |
| Exact phrase          | `"exact error"`                    |
| Search all log fields | `*:"text"`                         |
| Exclude something     | `-env:staging`                     |
| Field value           | `@field:value`                     |
| Field exists          | `@field:*`                         |
| Substring             | `@field:*text*`                    |
| Numeric range         | `@field:[from TO to]`              |
| Numeric minimum       | `@field:>=number`                  |

Remember:

- `service`, `status`, and `env` don't need `@`.
- Other log fields usually need `@`.
- Spaces mean AND.
- `OR` and `AND` are uppercase.
- Field values are case-sensitive.
- Use `-env:staging`; don't assume every production service has `env:prod`.
- Text may be in `details`, not `message`; try `*:"text"`.

## **Useful ID fields**

| ID                         | Query                                       |
| -------------------------- | ------------------------------------------- |
| Platform user ID           | `@usr.id:USER_ID`                           |
| Customer ID                | `@usr.activeCustomerId:CUSTOMER_ID`         |
| Resident email customer ID | `@extra.failedEvent.customerId:CUSTOMER_ID` |
| Listen project ID          | `@extra.projectId:PROJECT_ID`               |
| Data source ID             | `@extra.dataSourceId:DATA_SOURCE_ID`        |
| Geo division ID            | `@extra.geoDivisionId:DIVISION_ID`          |
| Conductor survey ID        | `@surveyId:SURVEY_ID`                       |
| RFA Vault survey ID        | `@rfa_payload.survey_id:SURVEY_ID`          |
| Export ID                  | `@extra.exportId:EXPORT_ID`                 |
| Correlation ID             | `@correlationId:CORRELATION_ID`             |

## **Important limitations**

- Most logs expire after 7 days; several Listen services only retain 3 days.
- Some services are sampled, so missing logs do not prove no issue occurred.
- Auth0 failed logins may not be logged as errors.
- Don't search platform logs by email; logs stopped storing email on Dec 9, 2026.
- Compare the same query against the previous day to distinguish background noise.
- Never include personal information, resident answers, passwords, or API keys in Jira.

## **Evidence to put in Jira**

- Service name.
- Exact error text.
- UTC timestamp.
- Datadog link.
- Current and previous-day hit counts.
- Factual observations, not assumptions.
- Copy the useful log message because logs expire.

# **8. Troubleshooting by product**

Use the relevant troubleshooting document after checking Expected Behaviours. The following is the quick-reference version of the procedures you shared.

## **A. Core platform, users and login**

| Problem                             | What to check / do                                                                                                                                                |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New team member setup               | Confirm JumpCloud and required apps such as Azure. Request read-only Databricks access from Data Platform.                                                        |
| Platform down                       | Confirm at least one other user is affected. Escalate to TL, create Highest Jira, follow Incident Protocol; page on-call outside engineering hours when eligible. |
| Welcome email missing               | Check Auth0: Pending or Verified. If Pending, send reset-password email from User Management.                                                                     |
| Pending user, no Success Signup log | Edge case: R&D member with Auth0 edit access may manually change user to Verified.                                                                                |
| Reset email missing                 | Send Reset Password Email. If still missing, use Set new password.                                                                                                |
| San Diego PD login                  | Users must log in through their Okta portal and select the Zencity app. If Okta login fails, create Highest Jira.                                                 |
| User Blocked in Auth0               | Login-attempt limit reached. Create Highest Jira so R&D can unblock manually.                                                                                     |
| Stuck on redirecting after login    | Likely incorrect device time setting.                                                                                                                             |
| Client-facing screen bug            | Reproduce using your SA user, then a test user; create Jira with triage priority. For High, post in #platform-status-updates.                                     |

## **B. Listen and data imports**

**Facebook comments missing**

1. Open post → Manage Data Source.
2. Check Manual Runs for the relevant date.
3. In Simulate, set Get Comments to true and test the dates.
4. For Vetric groups, missing queue tasks may mean the consumer is down. Jira + ask SRE manager to prioritise.
5. For Graph API pages, inspect Graph API Explorer.

**Facebook no new items**

- Check scheduled runs and errors.
- Test a new source on a demo dashboard.
- Compare imports against simulations.
- Check the Facebook Import Datadog dashboard.
- If multiple clients are affected, assess Highest/incident criteria.

**Twitter/X no new items**

- Check streamer status and pending rules in the Twitter streamer dashboard.
- Test the documented trending handle.
- Run a manual 30-day premium API check.
- Kibana metrics are marked for verification; use Datadog if Kibana has been retired.
- If multiple clients are affected, assess incident criteria.

**No new items from any connector**

- Check scheduled runs.
- Check consumer health on the Data Sources Overview dashboard.
- If expected runs are missing, investigate consumer health and escalate according to impact.

**Raw data missing**

- Raw data is retained for two weeks.
- Check Databricks:

```sql
SELECT *
FROM datacoreimports.rawdataitems
WHERE dataItemId = '<data item id>';
```

**All generation/management tasks stuck Pending**

- If tasks do not appear in the Datadog queue, the consumer may be down.
- Create Highest Jira and ask the SRE manager to prioritise a reset.

**Webhose: “No available access tokens exist”**

- Check remaining plan tokens in Webhose API playground.
- Discuss plan changes with Product and Webhose.
- After plan change, create Jira to reset Webhose services.
- Rate-limited sources may be suspended automatically for 24 hours.

## **C. Publishing / Ayrshare**

| Problem                                | What to do                                                                                                                                             |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| LinkedIn analytics permissions missing | Check whether the connected account is private or business in Databricks.                                                                              |
| Private LinkedIn account               | `displayName` empty and `username` contains personal name.                                                                                             |
| Business LinkedIn account              | `displayName` filled and `username` absent.                                                                                                            |
| Failure email, but post published      | Check Ayrshare status. If successful, create Jira and attach `postMetaData` from Organic → Publishing → Calendar → three dots → Data saved in MongoDB. |
| Publishing account disconnected        | Use `Notice::Publishing profile disconnected`.                                                                                                         |

## **D. Sent publications / email delivery**

If the client isn't receiving emails:

1. Check Sent Publications.
2. If failed, inspect Mailgun Sending logs.
3. Common reason: “Not delivering to previously bounced address.”
4. Remove the address from Suppressions if appropriate.
5. Ask client IT to allow the sending domain.
6. Ask the user to check whether the address is blocked in their inbox.

## **E. Projects**

| Problem                                       | Investigation                                                                                                          |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| New items not reaching project / scores wrong | Reproduce; check Search platform board consumer lag in Datadog.                                                        |
| Irregular values                              | Jira Highest to reset Elastic consumer, subject to triage and impact.                                                  |
| Template project won't open/generate          | Check template configuration and placeholder consistency; extra/mismatched brackets can break generation.              |
| Widgets cut off                               | Reproduce same client and another client; export PNG and compare with dashboard.                                       |
| Stuck on Regenerate                           | Test same client/same project, same client/other projects, then other clients. Search `@extra.projectId:<project id>`. |

## **F. Ask and Surveys**

### **First checks for any survey issue**

- One client or multiple?
- Which clients and users?
- Does it affect reports, dashboard, or both?
- Is the survey product enabled for the client?
- If Surveys isn't visible to a user, Back Office access may need a Jira.
- Did Rake Weighter run with Display on dashboard enabled?
- Did ZCMG run after the latest division change?
- Check browser F12 → Network for failed/slow calls and Console for errors.
- Check CS automation: benchmark, logo, rotation, focus question, follow-up logic jumps, demographics.

### **Community Survey**

| Problem                       | Key check                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| Generate CS report            | Platform → Surveys → Widget generator.                                                 |
| Scores and Map tab don't load | Client network may block `score-calculation-prod.aws.zencity.app`. Ask IT to allow it. |
| Can't compare earlier cycles  | Generic question IDs may differ if questions changed.                                  |
| Main dashboard says “oops”    | Check ZCMG in Volume Tracker; Areas should show Total Volume.                          |
| CS benchmarks                 | Recalculated monthly. Calculation method remains undocumented.                         |

### **Blockwise**

- Benchmark is pre-calculated based on diversity, density and size.
- Compares the client with similar places.
- Updated quarterly.
- New dashboard aspects should be submitted with an aspect name and sentence.

### **Pulse / Business survey**

- No census data because it targets business owners.
- Rake Weighter must be run by R&D, not from the Tasks screen.
- Jira should include survey group ID, dates, Display on dashboard, Include self distribution, and CSV containing `submission_id`, `depth_0_weight_value`, `depth_1_weight_value`.
- One Pulse survey group may contain many survey IDs.

### **Survey Manager**

- Typeform `VALIDATION_ERROR` (“should be array”): check that every group question has child questions.
- Group question can be Ignored on dashboard even if it has answers.
- Vault client info not synced to Core: open client management screen and click Save.

### **Geographic divisions / ZCMG**

**Remember:** any geographic division change requires ZCMG.

- Rename: Platform → General Setup → Geographical Divisions → choose product and level → Edit → change name → run ZCMG.
- After changing the most granular level (level 1 or 2), run ZCMG and then Area re-enrichment.
- For a closed cycle, Dev must run Repopulate on the Denormalize table.

**If ZCMG fails:**

- Check one level per layer and correct products.
- Check each polygon has a parent; no yellow alert.
- If parent association task times out for a large client, inspect Datadog using `@extra.geoDivisionId:<id>`.
- Verify in Surveys → Volume Tracker → Area → Total Volume.

**“Divisions has related census data”**

- Check layers.
- Compare `geotargetingpresetid` across survey types.
- If preset not found, likely census data issue.
- If divisions were deleted from platform census data, delete census data, rerun ZCMG, then create and save new census data.

**Other geographic Jira requests**

- Polygon changes/removal: remove polygons from Vault and clear Core divisions cache so ZCMG can rerun.
- Geographic rename in reports: rename appears on dashboard; reports need Dev cache clear.
- Modify Areas: split large CSVs into batches of no more than 100 rows.

### **Other survey concepts**

- **Rake Weighter:** weights submissions against demographic census targets.
- **Census data:** demographic targets per division; level 0 always, level 1 sometimes.
- **Area re-enrichment:** run after changes to the most granular map level.
- **Denormalize:** contains fields used for score calculation and the child-parent division tree.
- **Question enrichment:** demographic generic questions are enriched by default; new demographic questions need Dev.
- **Late responses in Feed:** check when the cycle closed in Survey Manager → client → closed survey → Done.

### **GovFlow 311**

1. Check configuration in the GovFlow Record Data Ingestion workflow.
2. Simulate a data-source run.
3. Check whether items appear in Back Office → Mario → Requests.

### **Data Platform escalation**

When Databricks notebook data is wrong or missing:

- Include survey group ID for Rake Weighter cases.
- Include the notebook link or query.
- Explain what should be present and what is missing.

# **9. Incident Protocol and on-call**

This is different from ordinary bug escalation.

## **Potential incident criteria**

A Jira Highest bug may be a potential incident when:

- Whole platform or core module is down.
- End users cannot perform core actions.
- Internal users cannot deliver core value and clients need that deliverable now or soon.

**Only the affected product's R&D Team Lead confirms whether it is an incident.**

## **Roles**

| Role                           | Responsibility                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| Support TL                     | Assess impact, notify R&D, update internal stakeholders, coordinate Support and write retro |
| R&D Team Lead                  | Confirms/rejects incident and becomes Incident Manager                                      |
| Incident Manager               | Owns technical response and main incident updates                                           |
| Customer Delivery + Support TL | Assess whether clients should be informed                                                   |
| ELT                            | Approves client-facing incident messaging                                                   |
| Account owner                  | Communicates directly with their clients after approval                                     |
| Tier 1 / Tier 2                | Draft updates and acknowledge open tickets; don't send unapproved incident messaging        |

## **Incident workflow**

1. Score with `zc-ticket-triage`.
2. Collect affected customers/users, first seen, and evidence.
3. Ensure Jira exists with correct team.
4. Support TL explicitly informs R&D Team Lead, PM where applicable, and Director of Services and Operations.
5. Outside engineering hours, page on-call if eligible.
6. R&D Team Lead confirms or rejects incident.
7. If confirmed, Incident Manager opens `#incident-YYYY-MM-DD-title` and assigns the incident team.
8. Incident Manager posts nontechnical status every 2h in main incident channel and Jira.
9. Support TL updates `#platform-incidents` and opens a thread in `#platform-status-updates`.
10. Client communication follows ELT approval; account owners send it.
11. Incident ends only when Incident Manager announces it.

**Important:** a workaround may restore functionality and lower the immediate work priority, but the incident remains open until the Incident Manager announces the end.

## **What to say to clients before approval**

Only acknowledge the report and say it has been escalated.

Do not share unapproved:

- Scope or number of affected clients.
- Cause or technical explanation.
- ETA or resolution estimate.

Tell the Support TL so they can involve the account owner.

## **Developer on-call: only page when all conditions are met**

1. Outside the owning engineering team's working hours.
2. Jira severity is Highest.
3. Critical platform functionality is impacted, or an urgent Enterprise client deliverable is blocked.

Do not page for:

- Single-user issues.
- Issues with workarounds.
- Medium/Low bugs.
- Cosmetic issues.
- Anything that can wait for the next engineering day.

### **Paging process**

- Confirm severity and scope.
- Reproduce within 30m; check at least 3 customers.
- If not reproducible, inspect session/logs.
- Capture evidence and create/link Jira.
- Select the correct owning team.
- Page through Datadog On-Call Teams.
- Confirm in Slack that the developer received the page.
- Stay available for 1h or hand over to the next shift.
- Update Zendesk that it was escalated to on-call engineering.

If no acknowledgement after two 15-minute re-notifications, contact R&D Team Lead and Support TL, then VP R&D by phone and Slack.

**Support on-call is separate from engineering on-call.** Use the Slack “Report Urgent Issue” workflow only for the defined instant Urgent/Highest triggers. Support acknowledges within 15m and escalates within 1h.

# **10. Zendesk statuses and macros**

## **Statuses**

| Status      | When to use                                |
| ----------- | ------------------------------------------ |
| New         | Newly arrived ticket                       |
| Open        | Owned and actively being worked            |
| Pending     | Waiting for requester / client             |
| Pending Dev | Escalated to Dev; Zendesk On-hold category |
| On-hold     | Waiting for time or stakeholder input      |
| Solved      | Resolved, no further follow-up             |

## **Macros to remember**

| Macro                                         | Purpose                                    |
| --------------------------------------------- | ------------------------------------------ |
| `Open::Request received`                      | First response to new email/web ticket     |
| `Chat::Greeting`                              | Start live chat                            |
| `Chat::Escalate to Tier 2`                    | Chat needs Tier 2; follow-up by email      |
| `Internal::Escalate to Tier 2`                | Private Tier 1 → Tier 2 handoff            |
| `Update::Follow-up, awaiting reply`           | Requester hasn't replied; sets Pending     |
| `Update::High volume delay`                   | Response delay due to high ticket volume   |
| `Internal::Jira escalated, bug`               | Bug escalated to Dev; Pending Dev          |
| `Internal::Jira escalated, task or FR`        | Task/feature request escalated             |
| `Internal::Jira resolved, bug`                | Jira Done; reopens ticket for verification |
| `Internal::Jira done, task or FR`             | Jira task/FR Done                          |
| `Close::Resolved`                             | Verified fix; Solved                       |
| `Close::Glad it helped`                       | Requester confirms solution; Solved        |
| `Close::No response`                          | Manual close after no response             |
| `Close::Moved to product backlog`             | Product backlog item with no timeline      |
| `Survey::Resident inquiry`                    | General resident survey query              |
| `Survey::Resident inquiry, paid panel`        | Resident payment/reward query              |
| `Notice::Engage churn, CSM action`            | Churn notification                         |
| `Notice::Publishing profile disconnected`     | Ayrshare profile disconnected              |
| `How-to::Publish an update on a project page` | Update publishing instructions             |
| `How-to::Clear browser data`                  | Browser/cache troubleshooting              |
| `Training::Ready for review`                  | Private training review note               |
| `Training::Review done`                       | Private review outcome                     |

**Macro rules:**

- Fill every `[SQUARE BRACKET]` placeholder before sending.
- `Internal::` macros are private notes, never public replies.
- Every macro adds a `macro_*` tag.
- Tomer owns shared macro changes; suggest changes to him rather than creating shared macros yourself.
- Training macros are only visible to the Training group.

## **Pending requester auto-close**

`Update::Follow-up, awaiting reply`:

- Sets Pending.
- If requester does not reply within 120 business hours, Zendesk auto-solves the ticket.
- Adds `auto_closed_no_response`.
- Add `no_auto_close` if it must remain Pending.
- If automation isn't applicable, use `Close::No response`.

## **Tier 2 private handoff checklist**

When receiving a Tier 2 escalation, make sure the internal note has:

- Client.
- Zendesk priority and reason.
- Actual vs expected behaviour.
- Impact and first seen.
- Why Tier 2 is needed.
- Relevant page links and IDs.
- Reproduction status and steps.
- Other customers checked.
- Screenshots/logs.
- Expected Behaviours and previous ticket findings.
- Attempts already made and workaround.
- Next client update due.
- Resolution target or TBD.
- Any client promise already made.

**Important SLA rule:** some macro handoff guidance has different update intervals from the Support Tickets SLA document. The Support Tickets SLA is authoritative for actual ticket targets.

# **11. Client communication: how to write updates**

Your tone should be:

- Warm and professional.
- Clear and concise.
- Human, not robotic.
- No unnecessary technical jargon.
- No internal Slack discussions, private notes, or unapproved details.

## **Basic communication structure**

1. Acknowledge the issue.
2. Confirm what you understand.
3. Explain what you've checked or done.
4. State the next step.
5. Give the next update time, not an unapproved Dev ETA.

### **Example: investigation ongoing**

> Hi [Name],
>
> Thanks for your patience. We're continuing to investigate this issue and have escalated it to our technical team for further review.
>
> I'll share another update by [date/time], or sooner if we have new information.

### **Example: need more information**

> Hi [Name],
>
> Could you please share [specific information] and a screenshot or screen recording showing what happens?
>
> This will help us reproduce the issue and investigate further.

### **Example: fix verified**

> Hi [Name],
>
> We've verified that the issue has been resolved. [Brief explanation of the fix.]
>
> Please let us know if you experience any further issues.

**Remember:** Don't tell the client a developer's target date is a guaranteed delivery date.

# **12. Other important operational rules**

## **Requester identification**

Check the requester's email domain:

- `@zencity.io` / `@commonplace.is` → internal.
- Government/business domains → usually client.
- Gmail, Yahoo, Hotmail → often resident.

For chat:

- If requester is Web User, ask for their account email.
- If they give a name but no email, search the platform.
- Add the email to Zendesk and confirm client details.
- Merge duplicate users/tickets where appropriate.
- Rename autogenerated ticket titles descriptively.

## **Add the account owner**

Add the account owner from Salesforce as a Zendesk follower when handling client tickets.

## **Special routing**

| Situation                  | Action                                   |
| -------------------------- | ---------------------------------------- |
| New DIY topic request      | Technical Implementation group within 2h |
| Resident RFA question      | Low priority + survey macros             |
| Ayrshare disconnection     | Low priority + Notice macro              |
| Resident replies to notice | Treat as live chat                       |
| Security issue             | DevOps immediately                       |
| Feature request            | Product Feedback, not bug Jira           |

## **Internal communication**

- Use `#customer-support-tickets` for customer ticket discussions.
- Use `#internal-support-tickets` for internal ticket discussions.
- Ticket thread emoji conventions:
  - 👀 Acknowledged.
  - ✅ Solved.
  - ⏫ Escalated to Dev.
  - 💡 Known behaviour / question.
  - 🔗 Linked or merged.
- `#platform-incidents`: confirmed incidents.
- `#platform-status-updates`: incident updates and widespread noncritical issues.
- Avoid DMs and personal email for ticket work; keep shared visibility.

## **Pending Dev**

- Keep the Zendesk ticket updated on the pausable SLA cadence.
- Review Pending Dev tickets daily.
- Tell the Support TL if a Pending Dev ticket is older than two weeks.
- Use `zc-support-followup` to flag due updates.

## **Closing tickets**

When Jira is Done:

1. Apply `Internal::Jira resolved, bug`.
2. Verify the fix yourself.
3. Tell the client what was fixed and the root cause when confirmed.
4. Use `Close::Resolved` to solve.

If the requester confirms that your answer helped, use `Close::Glad it helped`.

# **13. Knowledge and tools you should know**

| Tool / resource          | When to use                                      |
| ------------------------ | ------------------------------------------------ |
| Zendesk                  | Ticket ownership, communication, SLAs, macros    |
| Jira                     | Developer bugs, tasks, escalation and tracking   |
| Datadog Logs             | Errors, sessions, queues, service health         |
| Datadog On-Call          | Engineering paging                               |
| Slack                    | Internal coordination and incident communication |
| Salesforce               | Account owner and account context                |
| Auth0                    | User verification, login and blocked status      |
| JumpCloud                | Internal user access                             |
| Azure                    | Internal application access                      |
| Databricks               | Read-only data investigation and queries         |
| Vault                    | Survey/RFA-related data and configuration        |
| Ayrshare                 | Publishing status                                |
| Mailgun                  | Email delivery logs and suppressions             |
| Expected Behaviours      | Confirming whether behaviour is intended         |
| Help Center              | Existing product instructions                    |
| Implementation Workflows | Detailed connector/import procedures             |

### **Skills worth remembering**

- `zc-ticket-triage` — score Zendesk priority and Jira severity.
- `zc-support-escalation` — prepare Jira escalation.
- `zc-support-investigation` — investigation support.
- `zc-support-followup` — follow-up reminders.
- `zc-queue-prioritizer` — prioritise the Support queue.
- `zc-zendesk-kb-sync` — compare documentation with Zendesk.
- `zc-help-desk-management` — manage help desk configuration.

# **14. Daily Tier 2 working routine**

Use this as a practical checklist at the start, during, and end of your shift.

**My Tier 2 checklist**

0/15 completed

**Start of shift**

Review assigned and unassigned Tier 2 tickets.

Check Urgent and High tickets first.

Review Pending Dev tickets and overdue updates.

Check Slack ticket channels for new escalations and handovers.

**Investigation**

Read ticket history and identify exact issue and impact.

Check Expected Behaviours and troubleshooting references.

Reproduce the issue and check scope.

Collect IDs, screenshots, timestamps, and Datadog evidence.

**Escalation**

Score priority and severity separately.

Create Jira with correct team, labels, evidence, and acceptance criteria.

Link Jira to Zendesk and apply correct internal macro.

**Follow-up**

Track next update and developer SLA deadlines.

Keep requester and relevant internal teams informed.

**End of shift**

Review all open and Pending Dev tickets.

Hand over urgent cases, active investigations, and upcoming deadlines.

Reset checklist

# **15. The 20 things to remember under pressure**

1

Accuracy is more important than speed.

2

Acknowledge tickets within SLA, even while investigating.

3

Always check Expected Behaviours first.

4

Reproduce before assuming something is a bug.

5

Aim to check at least 3 customers.

6

Score Zendesk priority and Jira severity separately.

7

Urgent/Highest is not the same as High.

8

Only Highest is paged to engineering on-call.

9

Support on-call and Dev on-call are different.

10

Security concerns go to DevOps immediately.

11

Only R&D Team Lead confirms an incident.

12

ELT approval is required before incident client messaging.

13

Never share unapproved cause, scope, or ETA with incident clients.

14

Always include useful IDs and evidence in Jira.

15

Always link Jira to Zendesk.

16

Always follow the correct SLA for the ticket channel and priority.

17

Never promise a Dev resolution date to a client.

18

Review Pending Dev tickets daily.

19

Verify the fix before closing the ticket.

20

Document knowledge gaps and escalate unclear procedures.

# **16. Documentation gaps and conflicts to keep in mind**

These are important because you should not treat incomplete documentation as confirmed procedure.

| Topic                                 | What is unclear                                                                |
| ------------------------------------- | ------------------------------------------------------------------------------ |
| Repeat-user incident trigger          | 12h in priority rules / 24h in Support On-Call workflow                        |
| Management tasks                      | Procedure for one Running task while all others remain Pending is missing      |
| Twitter                               | Whether engagement counts should always match the source is unresolved         |
| CS benchmarks                         | Calculation method isn't documented                                            |
| Kibana                                | Whether it is retired needs verification                                       |
| Support macro update intervals        | Some macro guidance differs from the Support SLA table; SLA table wins         |
| Shift handover                        | Individual shift times are not specified                                       |
| Databricks / implementation workflows | Some detailed procedures live in separate internal documents not included here |

When something is unclear, check the latest source or ask the Support TL. Don't invent a procedure.

## **The simplest way to think about your job**

# **Understand → Investigate → Score → Escalate → Update → Verify → Close**

**Understand:** What is broken and who is affected?

**Investigate:** Can I reproduce it? Is it expected? What evidence do I have?

**Score:** How severe is the customer impact? What are the separate Zendesk and Jira priorities?

**Escalate:** Who owns the next step: Tier 2, TL, Dev, or DevOps?

**Update:** Have I met the next communication deadline?

**Verify:** Does the fix actually work?

**Close:** Is the ticket documented and properly resolved?

**My strongest recommendation:** don't try to memorise every technical troubleshooting step. Memorise the workflow, priority rules, SLA targets, escalation boundaries, and evidence requirements. Keep the product-specific troubleshooting sections available as a reference while investigating tickets.

This is the foundation that will help you handle Tier 2 tickets consistently and confidently.&#x20;
