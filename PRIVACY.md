# PourSlot privacy policy

Effective December 22, 2026. PourSlot is provided by Tasmeer Jamali.

## What the app uses

PourSlot uses the Jira work items you select to check delivery times, identify changed bookings and prepare a dispatch brief. The Jira app requests read access to Jira work and access to Forge app storage. It reads the main item, its subtasks and linked items with the current user's permissions.

The app reads issue keys and IDs, summaries, descriptions, status, assignee display names and update times. It looks for a dated time range in the description. It uses current assignee names to show who can help with a booking. It does not save Atlassian account IDs, assignee profile records or complete Jira descriptions in its plan database.

## Shared records and access

Saving a shared plan creates a revision in Atlassian Forge storage. Revisions include the job and source issue IDs, review timestamps, booking names and hours, order details, plant, site, mix, truck schedule and recorded delivery tickets. These values may identify people if a user enters personal details. Use operational references in place of personal information. Avoid entering confidential or sensitive information.

People with access to the main Jira item can view its shared plan. Saving requires permission to edit that item. Source access is checked again before a booking can be treated as verified. Earlier revisions remain in Forge storage for version checks. The app has no automatic age-based deletion of revisions. Removing the app is subject to [Atlassian's hosted storage retention process](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

## Device storage and files

The standalone edition and field copies use the browser's local storage database on the device. A field copy includes the job title, schedule, location, order and ticket details. It omits Jira review approvals and assignee profiles. A supervisor can return a file of observations for the dispatcher to inspect and save.

Device records stay in the browser until its storage is cleared. Downloaded HTML, JSON and CSV files and copied briefs remain with their recipients. Clearing browser storage does not delete downloaded files, and deleting a file does not clear a browser's stored records. Keep copies on authorized devices and remove them when no longer needed.

## Service providers

Atlassian runs the connected app and its storage. When a user asks the optional Rovo agent to check a saved plan, the result is supplied to Atlassian Rovo for that interaction. Jira and Rovo are subject to the site's settings and [Atlassian's privacy policy](https://www.atlassian.com/legal/privacy-policy). PourSlot does not use a separate advertising or analytics service, sell data or automatically send messages to suppliers.

## Questions and requests

For access, correction or deletion requests, contact the administrator of the Jira site that holds the plan. For app support or to arrange private follow-up, use [PourSlot support](https://github.com/TasmeerJamali/pourslot-support/issues/new). Support issues are public. Do not include personal data, operational records or credentials in a public issue.
