# Read and update Smart Checklists through Jira MCP

This reference is part of `write-jira-checklist`, included in the skill folder and ZIP. Use it for Jira Cloud progress questions and requested checklist updates through an existing Jira MCP connection. Drafting Markdown still works without an MCP. Checked against the linked documentation on 2 December 2026; tool names and capabilities vary by connector.

## Supported storage

Smart Checklist documents reads and writes through **`Checklists`**, the field containing raw checklist Markdown. Its `customfield_…` ID is site-specific. The separate **`Smart Checklist`** field renders the app UI, and **`Smart Checklist Progress`** stores progress; neither is the Markdown write target. Forge no longer supports updating checklists through `com.railsware.SmartChecklist.checklist` issue properties. Do not use legacy property-write examples. Sources: [Smart Checklist Jira REST API](https://railsware.atlassian.net/wiki/spaces/CHK/pages/92176610/Jira+REST+API) and [Custom Fields Guide](https://railsware.atlassian.net/wiki/spaces/CHK/pages/1372422219/Custom+Fields+Guide).

## Read progress and item details

Use the supplied issue URL, key, or project scope. Ask only for an unresolved target or material ambiguity. Inspect current tool schemas and request the relevant fields explicitly; compact responses can omit checklist content. For a summary, read the issue's workflow status and `Smart Checklist Progress`. For header or item analysis, also obtain the complete `Checklists` value and decode it losslessly as described below. An omitted or truncated field is not an empty checklist. If only a transformed preview or aggregate is available, report what it supports and identify the missing detail. Do not fetch edit metadata or write anything for a progress question.

### Overall and header progress

- Keep Jira workflow status separate from checklist completion. Neither proves the other. The progress field documents `x/y` as completed items over total items; preserve unexpected field values rather than guessing their meaning. Compare the stored aggregate with derived counts when both are available, and flag disagreement without changing data.
- Count actual checklist items once. Headers, standalone text, and `>` details (including lists inside details) are not items. Use the [formatting guide](formatting-guide.md) to recognize markers and attributes; `!` marks a mandatory item, not an additional item. An empty checklist or section has no items, not 100% completion.
- Distinguish Done (`+`), Skipped (`x`), In Progress (`~`), and To Do (`-`). Keep skipped counts visible: closed work is not necessarily work performed. Default Done and Skipped are treated as closed in the documented [completion checks](https://railsware.atlassian.net/wiki/spaces/CHK/pages/144015403/Validate+before+transition).
- For custom statuses, use the project's actual checked/unchecked mapping. A label such as `FAILED` can be checked, and a leading `-` with a custom status is not enough to decide completion. If the mapping is unavailable, show known closed, known open, and unknown counts; do not claim an exact derived completion percentage or classify unknown items as definitely pending. See [Checklist Statuses](https://railsware.atlassian.net/wiki/spaces/CHK/pages/3495297056/Checklist+Statuses).
- Headers have their own progress indicators; H1 headers become tabs in Tab view. Markdown alone does not reveal the active display mode. See [headers](https://railsware.atlassian.net/wiki/spaces/CHK/pages/4146659350) and [tabs](https://railsware.atlassian.net/wiki/spaces/CHK/pages/5379194882).

When deriving section counts from Markdown, state the grouping convention: assign each item directly to its nearest preceding header; roll up a header with its descendants until the next header of equal or higher level. Label these as derived counts, not observed app counters. Put pre-header items under “Unsectioned”; distinguish repeated headings by their path and occurrence. Count each item once overall, and do not sum overlapping parent and child totals. Report mandatory items still open when relevant; this alone does not establish that a workflow transition is blocked.

### Assignees, dates, and priorities

Read item attributes separately from the parent issue's fields. Do not inherit the issue's assignee, due date, or priority into checklist items.

| Attribute | Reporting rule |
| --- | --- |
| `[assignee="…"]` | The item's dedicated assignee. Resolve the ID through an available user lookup; otherwise retain the ID. Mentions such as `@…` are separate and do not assign an item. Missing attributes mean no explicit item assignee; role placeholders are unresolved. |
| `[dueDate="YYYY-MM-DD"]` | The item's deadline. Dates mentioned in prose or headers are context, not this attribute. Report invalid dates and placeholders as unresolved. |
| `[priority="High"]` | The item's explicit priority; documented values are High, Medium, and Low. Missing priority means not explicitly set, not Medium. Preserve unfamiliar values as unrecognized rather than silently remapping them. |

For overdue work, use the user's current date and timezone (or a requested reporting cutoff) and state that date. A valid deadline earlier than that date is overdue only for a known open item; due today is separate. Exclude closed items and show unknown-completion items with past deadlines separately. Sources: [item attributes](https://railsware.atlassian.net/wiki/spaces/CHK/pages/5861736450) and [formatting](https://railsware.atlassian.net/wiki/spaces/CHK/pages/90636343/Formatting+Guide).

### Across several issues

Use JQL to find candidate issues within the requested scope, then inspect their checklist items. Available documented filters include `SmartChecklistItemAssignee`, `SmartChecklistItemDueDate`, and `SmartChecklistHasOpenItems`; confirm support on the connected site. `SmartChecklistItemUser` and `SmartChecklistItemDate` concern mentions, not dedicated attributes. Do not invent header-progress or priority JQL functions.

**JQL conditions joined with AND can match different checklist items in the same issue.** For “my overdue high-priority items,” filter the fetched items so the same item meets all conditions. JQL returns issues, not item records. Follow pagination; if any issues or fields are inaccessible, report partial coverage rather than claiming there are no other matches. See [JQL Search](https://railsware.atlassian.net/wiki/spaces/CHK/pages/152961090/JQL+Search).

### Present the result

Answer the requested question first, with issue links. For a progress overview, a compact table of header path, closed/total, and pending mandatory items is useful. For outstanding work, include item text, header, status, assignee, due date, and priority only as relevant. Show unknowns explicitly and explain discrepancies or incomplete coverage briefly. Do not turn a report into a template-selection question, mark items done, notify assignees, or reconfigure synchronization.

## Write: prepare, save, verify

1. **Identify the requested operation.** Use the supplied issue URL or known site and issue key. Ask only if the target or intended change is unclear. “Add” preserves existing items; “replace” replaces the specified scope. “Create a reusable template” normally means a Markdown draft, not a new Jira issue or a saved app template. Creating a Jira issue needs that request plus its project, type, and summary.
2. **Inspect available tools.** Find issue read/edit tools, custom-field support, and field/user lookup capabilities from their current schemas. Use the existing connection; do not request API tokens in chat. The presence of an MCP alone does not guarantee custom-field writes. [Atlassian's tool catalog](https://developer.atlassian.com/cloud/rovo-mcp/guides/supported-tools/) describes dynamic discovery and permission-dependent availability.
3. **Identify the field and read the complete value.** Match `Checklists` using the site's field mapping and context. Resolve duplicate names before writing. Use edit metadata when available; missing metadata is not proof that the field is absent or unwritable. A compact response, omitted field, or truncated value is not an empty checklist. Use a field-specific read or another supported lossless read. If completeness cannot be established, stop the write and provide the draft.
4. **Build the intended content.** Preserve existing headings, details, statuses, attributes, and unrelated items. For an addition, insert only missing requested items in the appropriate section; retain meaningful duplicates in different contexts. Ask if a requested change would ambiguously remove or reset existing work. Resolve required user IDs, dates, and links, then validate the new Markdown. Do not silently drop pre-existing content because it raises a lint warning.
5. **Write only the checklist field.** Re-read immediately before writing if other work occurred after the initial read; reconcile changes instead of overwriting them. Send the full intended field value once, because setting a field replaces its contents. Use a concurrency precondition if the connector supports one. Without one, the read/write interval still has a race; do not promise an atomic append.
6. **Read back explicitly.** Request the checklist field again; edit responses may omit it. Compare the decoded checklist with the intended result, including preserved completion states. If storage matches but app rendering was not observed, report that distinction. On a timeout or ambiguous result, read before retrying. If the change is already present, do not append it again. Correct a known payload error only from the returned schema/repair information; stop on persistent errors, unclear outcomes, or mismatches rather than repeatedly rewriting the field.

Writing an issue field does not create an app-saved template, execute checklist steps, configure automation, or install workflow validators.

## Preserve literal Markdown in transport

The checklist's content must remain text such as `- Check evidence` and `-! Approve`. Transport formatting is separate from checklist syntax.

- **String contract / REST v2:** Smart Checklist's documented examples send a Markdown string in the issue's `fields` object. Serialize newlines as JSON escapes, not literal backslash-plus-`n` in the stored text. The following uses an illustrative field ID; replace it with the discovered ID before any call.

```json
{"fields":{"customfield_12345":"## Review\n- Check evidence\n-! Approve"}}
```

- **ADF contract / REST v3 textarea:** Jira v3 uses Atlassian Document Format for multiline text fields. When the connector accepts raw ADF, represent checklist lines as literal text in paragraphs (empty paragraphs for blank lines), or use supported hard breaks. Do not parse the checklist into ADF headings, bullet lists, mentions, or formatting marks: the `#`, `-!`, `>`, attributes, and link syntax must survive as text. This is a transport mapping derived from Jira's [issue API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/) and [ADF structure](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/), not a claim that every MCP accepts this payload.

```json
{"fields":{"customfield_12345":{"type":"doc","version":1,"content":[{"type":"paragraph","content":[{"type":"text","text":"## Review"}]},{"type":"paragraph","content":[{"type":"text","text":"- Check evidence"}]},{"type":"paragraph","content":[{"type":"text","text":"-! Approve"}]}]}}}
```

- **Read conversion:** A connector may return escaped Markdown such as `\- Check evidence` even when the underlying ADF text is `- Check evidence`. Obtain the raw string or ADF and decode text/paragraph/hard-break nodes losslessly. Do not blindly strip backslashes; some escapes are intentional. If only a transformed preview is available and the original cannot be recovered reliably, use the app editor or return a draft rather than replacing existing data.

Use the connected tool's exact argument names. Some accept `fields`, others `additional_fields`; do not nest the REST `fields` envelope inside an MCP field map. Do not assume a `contentFormat: markdown` option preserves custom-field text; it may apply only to the description or convert Markdown into rich-text nodes.

## Example mapping for Atlassian tools

These are capabilities to look for, not tool names to invent in another connector:

| Need | Tool or capability |
| --- | --- |
| Read a known issue and find the field | `getJiraIssue`, with `view: "evidence"` where supported; request the exact field ID once known. |
| Check edit metadata | `includeEditableFields: true` where supported; inspect warnings because some deployments omit it. |
| Resolve a person | A user/account lookup returning a confirmed Jira account ID; a display name is not an item assignee ID. |
| Update the checklist | `editJiraIssue` with the discovered ID and correctly encoded value in its supported field map. |
| Create a requested issue | `createJiraIssue` with required issue data and the checklist custom field if supported at creation. |

For a new issue, inspect the create response before any retry: a returned key means the issue exists even if a later operation failed. Read the created checklist before a separate update, since defaults or automation may have populated it. Report partial success using that key instead of creating a duplicate issue.

## When the connector cannot finish

If the field is missing, ambiguous, outside the project/type context, or inaccessible, explain the specific issue and link the [Custom Fields Guide](https://railsware.atlassian.net/wiki/spaces/CHK/pages/1372422219/Custom+Fields+Guide). Do not create, rename, delete, or reconfigure fields as part of writing a checklist. If custom-field writes or a lossless transport are unavailable, provide the validated Markdown for the Smart Checklist editor. Never silently put it in the issue description or a comment instead.

If read-back succeeds but the app panel disagrees, report the discrepancy and refer to the guide's synchronization guidance; do not trigger project-wide synchronization without a separate request. Keep private issue content and identifiers out of public examples or repository evidence.
