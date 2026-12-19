---
title: Delete a search
parent: Features
layout: default
verified_on: 2026-12-19
owner: mykola
nav_order: 19
page_type: task
description: How to delete a search you no longer need with the red Delete button, what the confirmation asks, and what stays untouched.
---

# Delete a search

## Before you start

Deleting a search removes the search and everything it found. There is no undo. If you only want it to stop finding leads, edit the search instead of deleting it.

## Steps

1. Open **Search** to see your list of searches.
2. Click the red **Delete** button at the end of the search's row. You can also open the search and click the red **Delete** button next to **Edit**.
3. Confirm in the dialog that appears. The list-page dialog reads "Delete this search and everything it found? There is no undo." The search page asks "Are you sure?".
4. You return to your list of searches with the message "Search deleted successfully."

## What happens to everything else

- Your other searches are not affected. Only the search you confirmed is removed.
- An [integration](/features/integrations/) that was limited to that one search is switched off, not deleted. Open it under **Settings → Integrations**, choose another search (or all searches), and enable it again.
- Integrations that send leads from all of your searches keep running.

## Check it worked

The search no longer appears in your list of searches, and your other searches are still there.

## If it did not work

See [Troubleshooting](/troubleshooting/) for other problems. If a delete is not what you wanted, you cannot restore the search. Create it again with [Create a search](/create-a-search/). Contact [Support](/support/) if the Delete button is missing or the page shows an error.

{% include recent-changes.html %}
