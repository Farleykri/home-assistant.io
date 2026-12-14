---
title: "Get event log"
action: elkm1.get_event_log
domain: elkm1
response: required
description: "Reads stored event log entries from the Elk-M1 panel."
related_actions:
  - elkm1.set_time
---

The **Get event log** action reads a page of events stored on your Elk-M1 panel.
Use it to inspect past panel activity, including events recorded while Home Assistant was not connected.
Reading history does not replay past events as live updates or change the current alarm state.

This action does not support targets.
Use **Prefix** to select the panel when you have more than one panel configured.
Administrator access is required to perform this action.

{% include actions/ui_header.md %}

To inspect the panel's stored events:

1. Go to {% my tools_actions title="**Settings** > **Tools** > **Actions**" %}.
2. Search for and select **Elk-M1 Control: Get event log**.
3. If the panel has a configured prefix, enter it in **Prefix**.
4. Set **Start index** and **Maximum entries** for the page you want to read.
5. Select **Perform action**.
   - Result: The response contains the requested entries and the next index to read.

### Options in the UI

{% options_ui %}
Prefix:
  description: The configured prefix of the panel to read. Leave it empty for a panel configured without a prefix. Defaults to empty.
  required: false
Start index:
  description: The first stored entry to read, from 1 to 511. Index 1 is the newest and index 511 is the oldest. Defaults to 1.
  required: false
Maximum entries:
  description: The maximum number of entries to request, from 1 to 511. Defaults to 20. Reading stops at index 511 even if the requested count is larger.
  required: false
{% endoptions_ui %}

{% include actions/yaml_header.md %}

In YAML, refer to this action as `elkm1.get_event_log`.
Use `response_variable` to save the returned data for later steps in the same script or automation.

The following action requests the newest page using the default start index of 1 and maximum of 20 entries:

{% example %}
action: |
  action: elkm1.get_event_log
  response_variable: panel_events
{% endexample %}

To request an older page, set `start` to a higher index.
For example, this action starts at index 21:

{% example %}
action: |
  action: elkm1.get_event_log
  data:
    start: 21
  response_variable: older_panel_events
{% endexample %}

### Options in YAML

{% options_yaml %}
prefix:
  description: The configured prefix of the panel to read. Leave it empty for a panel configured without a prefix.
  required: false
  type: string
  default: ""
start:
  description: The first stored entry to read, from 1 to 511. Index 1 is the newest and index 511 is the oldest.
  required: false
  type: integer
  default: 1
limit:
  description: The maximum number of entries to request, from 1 to 511. Reading stops at index 511.
  required: false
  type: integer
  default: 20
{% endoptions_yaml %}

## Response data

{% include actions/response.md %}

The response contains these fields:

- `entries`: The returned event records, ordered from the start index toward older entries.
- `start`: The start index used for this request.
- `count`: The number of records returned in this response.
- `next_index`: The next index to request, or `null` when there is no next index within the panel's 511-index range.

Each record in `entries` contains:

- `area`: The area number reported by the panel, starting at 1.
- `event`: The numeric event code reported by the panel.
- `number`: The numeric value associated with the event. Its meaning depends on the event code; it can identify a user or a zone.
- `index`: The stored entry's index.
- `timestamp`: The panel event time, represented as an ISO 8601 timestamp.

## Good to know

- The panel provides indices 1 through 511. This range does not guarantee that every index contains an available event.
- Entries are read sequentially. New events can change their positions during or between requests, so the response is not an atomic snapshot of the log.
- Reading history does not change the current alarm state or replay old arm and disarm events.
- The action returns an error if the panel is disconnected, remote programming has paused communication, or a requested entry does not arrive before the timeout.
- If a transmitted read times out or is canceled, that index remains busy until its late response arrives or the integration reconnects. This prevents an old response from being mistaken for the result of a new request.

{% include actions/try_it.md %}

{% include actions/stuck.md %}

{% include actions/related.md %}
