---
title: Export to SourceWhale
parent: Features
layout: default
verified_on: 2026-12-19
owner: mykola
nav_order: 20
page_type: task
description: Send your leads into a live SourceWhale campaign. Which API key to use, how to pick the campaign, and what the "Emails required" option changes.
---

# Export to SourceWhale

SignalsAPI adds each new lead to a SourceWhale campaign as a contact, so a recruiter can start outreach from the hiring signal. The SourceWhale export is live.

SourceWhale receives the leads but does not find the people. The decision-makers and their emails come from the provider you set under **People-data API key**.

## Before you start

You need a SourceWhale **team API key**, and an admin role in SourceWhale to generate one.

- Generate it in SourceWhale: profile icon → **Admin** → **Settings** → **Generate API Key**.
- Do not use the **API V2 Key** on your profile page. That key is read-only and cannot add contacts.
- Generating a new team key invalidates the old one. If that happens, the integration switches off and we email you. Paste the new key into the integration and enable it again.

## Steps

1. Go to **Settings → Integrations → Add Integration → SourceWhale**.
2. Paste the team key. Optionally fill in **Add contacts as**: the email of the SourceWhale teammate who should own the contacts and their to-dos. Leave it blank to use the admin who generated the key. Click **Save**. SignalsAPI refuses a key that SourceWhale rejects.
3. On the next page, choose the **Campaign** from the dropdown. It lists your team's live campaigns by name. Paused and draft campaigns are not listed.
4. Optionally set **Only leads from project** to send one search's leads instead of all of them.
5. Tick **Enabled** and click **Save**.

Contacts are added with SourceWhale's default review step. Outreach is never force-started from SignalsAPI. A contact SourceWhale already holds is not added again.

## What goes into the campaign

Your campaign templates can use these variables:

| Variable | Contents |
|---|---|
| `{{customVariable}}` | Job title of the signal |
| `{{customVariable2}}` | Link to the job posting |
| `{{customVariable3}}` | AI field 1 |
| `{{customVariable4}}` | AI field 2 |

The hiring signal is also written into the contact's notes.

## Why SourceWhale cannot find people

SourceWhale cannot act as your people-data provider. Its public API only does these things: list your team's live campaigns, add a contact to a campaign, edit a contact, and check whether a contact is already in your team's own SourceWhale database. That check needs the person's email, phone number or LinkedIn link. No call takes a company or a job title and returns people or an email.

So a SourceWhale search only covers contacts your own team has already added. The finding of decision-makers happens in your people-data provider (**Settings → People-data API key**), and SignalsAPI then sends the result to SourceWhale. See [Compare people-data providers](/features/compare-people-data-providers/) to pick one.

## Which setting to choose

Each search has an **Emails required** option, on by default.

| Emails required | What happens | Choose it when |
|---|---|---|
| On | SignalsAPI spends people-data credits to get a verified email first. Only people with a verified email are exported. | You want every contact to arrive ready to email, and credits are not the constraint. |
| Off | Uses the fewest people-data credits. Contacts with only a LinkedIn link are sent, and SourceWhale has to find the email itself. Whether it can depends on your SourceWhale plan. | You want the most contacts for the fewest credits, and your SourceWhale plan finds emails. |

## What Emails required changes

Each search has an **Emails required** option, on by default. With it on, a person without a verified email is dropped, and leads without one are not exported. SourceWhale also accepts contacts that have a LinkedIn URL but no email.

If you untick **Emails required** on a search and save, SignalsAPI re-runs the lookup on the companies that search already found. Leads that were held back for lacking a verified email can then be exported to SourceWhale. You may get more contacts, but some have no email.

## Send a company feed to recruiters

Create a search for the companies you want, connect SourceWhale with a campaign aimed at your recruiters, and set **Only leads from project** to that search. Every new lead from the search then lands in that campaign. Use a separate search and integration for each recruiter team.

## Check it worked

The integration shows as enabled under **Settings → Integrations**, and its page lists the requests SignalsAPI sent. New leads appear as contacts in the chosen SourceWhale campaign.

## If it did not work

See [Troubleshooting](/troubleshooting/) for problems with any integration, and [Integration stopped](/troubleshooting/integration-stopped/) if it switched itself off.

- "SourceWhale rejected this API key": you probably pasted the API V2 Key. Use the team key.
- The campaign is missing from the dropdown: it is not live in SourceWhale.
- The integration switched itself off: the team key was regenerated. Paste the new key and enable it.

See also [Integrations](/features/integrations/).

{% include recent-changes.html %}
