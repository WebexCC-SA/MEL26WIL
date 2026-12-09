# AI Assistant Post-Call Summary and Suggested Wrap-Code Validation

## Overview

This playbook describes a Webex Contact Center implementation for a large Australian ISP that uses AI Assistant post-call capabilities to:

- retrieve the completed post-call summary;
- retrieve the agent-selected wrap-up code;
- retrieve the AI-proposed wrap-up codes;
- compare the AI suggestion with the agent's selected code;
- publish the result to Customer Journey Data Services (JDS); and
- present the outcome to the agent as a match or no-match event.

The implementation also includes Postman and Bruno utilities for validation, investigation and CSV reporting.

The design deliberately measures customer-specific equivalency rather than assuming that the primary value is time saved. It creates an evidence path for accuracy, consistency and scalability.

In this environment, AI Assistant produces a post-call summary and proposed wrap-up codes after the interaction ends. The suggested codes are recommendations; they are not automatically applied to the interaction. The agent still selects the final wrap-up code.  

The information is also retrieved from separate services: the summary and proposed codes come from the Generated Summaries API, while the selected wrap-up code and final agent details come from the Search API. These results are asynchronous and may not be available immediately after the call. For transferred calls, the final wrap-up returned by Search may represent the last agent or queue rather than the earlier handling stage.  

Because the customer had already optimised wrap-up activity, a simple “AI saves agent time” ROI case was not sufficient. The implementation therefore measures whether AI suggestions are equivalent to the codes agents actually select.

## Customer problem

The customer had already invested in optimising wrap-up activity. A standard ROI argument based only on further after-call-work reduction was therefore difficult to prove.

The implementation reframes the validation question:

> Can AI Assistant suggest the same wrap-up outcome that an experienced agent would select, consistently and at scale?

The answer is measured per interaction by comparing:

```text
AI-proposed wrap-up code(s)  ↔  agent-selected wrap-up code
```

## Solution outcome

For each eligible completed interaction, the solution produces one of two JDS event types:

| Result | JDS event type | Title | Icon |
|---|---|---|---|
| Suggested code matches selected code | `wrapSuggestMatch` | `Suggested_Wrap_Match` | `check` |
| Suggested code does not match selected code | `wrapSuggestNoMatch` | `Suggested_Wrap_No_Match` | `cross` |

The event contains the post-call summary fields, chosen wrap-up code, suggested wrap-up codes, comparison result and agent-facing display metadata.

## Architecture - High-level

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "18px"}, "flowchart": {"nodeSpacing": 35, "rankSpacing": 50}}}%%
flowchart TD
    A[Interaction ends] --> B[Main flow invokes subflow]
    B --> C[Retrieve generated summary]
    C --> D{Summary available?}
    D -->|No| E[Wait 30 seconds and retry]
    E --> C
    D -->|Yes| F[Search task details]
    F --> G{Wrap-up available?}
    G -->|No| H[Wait 90 seconds and retry]
    H --> F
    G -->|Yes| I[Parse summary and proposed wrap codes]
    I --> J[Compare selected and suggested codes]
    J --> K{Match?}
    K -->|Yes| L[Set match event variables]
    K -->|No| M[Set no-match event variables]
    L --> N[Post event to JDS]
    M --> N
    N --> O[JDS widget displays event]
    N --> P[Postman/Bruno extracts events for validation]
```

## Components

### Webex Contact Center AI Assistant

The implementation uses the customer's enabled AI Assistant capabilities, including:

- Post-Call Summaries;
- AI-proposed wrap-up codes; and
- Real-Time Transcription where enabled and available.

The AI service produces the post-call summary and the `proposedWrapUpCodes` array. The Flow Builder implementation does not generate the suggestions; it retrieves, normalises and evaluates them.

### Flow Builder subflow

The current operational contract maps the Webex Contact Center `taskId` from the main flow into the post-call subflow. The subflow uses that ID to retrieve the task and summary data. <br>
<span style="color: red;">[Download Subflow]</span>[Here](MEL26WIL/docs/graphics/download/Copy_PostCallSummary_toJDS_October2026.json){: download="Copy_PostCallSummary_toJDS_October2026.json"}

<span style="color: red;">[Download wrapcodematch function]</span>[Here](MEL26WIL/docs/graphics/download/wra pcodematch){: download="wrapcodematch.txt"}

### Search API

The subflow uses the Webex Contact Center Search API to retrieve task details. The query includes:

- `from` and `to` epoch-millisecond boundaries;
- `timeComparator: endedTime`;
- an interaction/task ID filter; and
- task fields including status, wrap-up code, call direction, origin, destination and last agent.

Representative query:

```graphql
{
  taskDetails(
    from: {{timeEarlierInt}}
    to: {{timeNowInt}}
    timeComparator: endedTime
    filter: { id: { equals: "{{taskId}}" } }
  ) {
    tasks {
      status
      lastWrapupCodeName
      origin
      destination
      direction
      lastAgent {
        id
        name
      }
    }
  }
}
```

The `from` and `to` values remain relevant even when the task ID is supplied. They define the Search API time window in which the task is located. The implementation uses a 15-minute lookback and compares the window against `endedTime`.

### Generated Summaries API

The subflow retrieves the summary with:

```http
POST /generated-summaries/search
```

Request body:

```json
{
  "orgId": "{{orgID}}",
  "interactionId": "{{taskId}}",
  "searchType": "INTERACTION"
}
```

The response includes the `POST_CALL` summary object. The response can also contain `MID_CALL` data, but this implementation selects the post-call summary.

### Customer Journey Data Services

JDS receives one event for each successful comparison. The publish endpoint used by the Flow Builder HTTP Request activity is:

```http
POST /publish/v1/api/event
```

The request includes the JDS workspace identifier as a query parameter and uses a CloudEvents-style event body.

## End-to-end flow

### 1. Initialise variables

The setup block establishes:

- organisation ID;
- JDS workspace ID;
- current time in ISO format for the event;
- current epoch time in milliseconds; and
- a 15-minute lookback timestamp.

The JDS event identifier is based on the interaction/task ID and ends in `.1`.

### 2. Retrieve the post-call summary

The subflow calls `/generated-summaries/search` using the task ID.

If the response is not HTTP 200 or the `POST_CALL` summary is not present, the flow waits 30 seconds and retries. The loop is limited to three attempts. If the summary never becomes available, the flow sets an error outcome instead of posting incomplete JDS data.

### 3. Retrieve the final wrap-up and agent details

The subflow calls the Search API with `timeComparator: endedTime` to obtain the final task state, including:

- `lastWrapupCodeName`;
- task status;
- call direction;
- origin and destination; and
- the last agent ID and name.

If the wrap-up code is not yet available, the flow waits approximately 90 seconds and retries, up to three times. This handles the normal delay between interaction termination and completion of agent wrap-up data.

For transferred interactions, `lastWrapupCodeName` represents the final task state returned by Search. It may therefore reflect the final agent or final queue rather than the earlier agent or queue that originally handled the contact.

### 4. Construct the summary reference ID

The Generated Summaries response stores post-call summaries under a composite key:

```text
orgID:taskId:ciUserId
```

The flow retrieves the Common Identity user ID for the agent and constructs:

```text
PostCallSummary_ID = {{orgID}}:{{taskId}}:{{ciUserId}}
```

The parser then uses that value to select the correct summary object:

```text
$.summaries.POST_CALL['{{PostCallSummary_ID}}'].additionalContext
```

The bracket notation is required because the composite key contains colons and is a dynamic object property. The expression means: select the `POST_CALL` object, find the property whose name equals `PostCallSummary_ID`, then return its `additionalContext` field.

### 5. Sanitise the summary

The summary is sanitised before parsing and posting. This was added because agent-entered or AI-generated newline characters caused malformed JSON in the JDS request body.

The sanitisation step preserves the summary content while making it safe to embed in the JSON request.

### 6. Parse summary fields

The parser extracts the following fields from the selected `POST_CALL` object:

- `initialContactReason`;
- `additionalContactReasons`;
- `additionalContext`;
- `keyActionsTaken`;
- `nextSteps`; and
- `proposedWrapUpCodes`.

The selected wrap-up code comes from the Search API task result, not from the generated summary response. The AI suggestions come from `proposedWrapUpCodes`.

### 7. Normalise the JDS identity

The flow determines the phone identity used in the JDS event based on call direction and the task's origin/destination values. This ensures that the event is associated with the correct customer identity for the JDS widget.

### 8. Compare wrap-up codes

The `wrapcodematch` function receives:

```text
selected  → chosenWrapCode
suggested → autoSuggestedWrapCodes
```

It returns:

```json
{
  "text": "Order_Booking, Information",
  "matched": true,
  "indicator": "✅"
}
```

The output is parsed into:

- `autoSuggestedWrapCodesText`;
- `wrapCodeMatch`; and
- `wrapCodeIndicator`.

The function performs the comparison only. It does not choose the wrap-up code and does not change the agent's selection.

### 9. Set the JDS event metadata

The condition node checks:

```text
{{wrapCodeMatch == true}}
```

The two paths set event metadata before joining the single `Post_JDS` node.

Match path:

```text
jdsEventType  = wrapSuggestMatch
jdsEventTitle = Suggested_Wrap_Match
jdsIconType   = check
```

No-match path:

```text
jdsEventType  = wrapSuggestNoMatch
jdsEventTitle = Suggested_Wrap_No_Match
jdsIconType   = cross
```

Using separate event types makes JDS reporting easier because match and no-match events can be filtered independently.

### 10. Post the event to JDS

Both paths converge on one HTTP Request activity. The request body is:

```json
{
  "data": {
    "AdditionalContext": "{{AdditionalContext}}",
    "InitialContactReason": "{{InitialContactReason}}",
    "KeyActionsTaken": "{{KeyActionsTaken}}",
    "NextSteps": "{{NextSteps}}",
    "AdditionalContactReasons": "{{additionalContactReasons}}",
    "ChosenWrapCode": "{{chosenWrapCode}}",
    "AutoSuggestedWrapCodes": "{{autoSuggestedWrapCodesText}}",
    "WrapCodeMatch": {{wrapCodeMatch}},
    "WrapCodeIndicator": "{{wrapCodeIndicator}}",
    "uiData": {
      "iconType": "{{jdsIconType}}",
      "subTitle": "Selected wrapup - {{chosenWrapCode}} - {{agentName}}",
      "title": "{{jdsEventTitle}}"
    }
  },
  "datacontenttype": "application/json",
  "id": "{{taskId}}.1",
  "identity": "{{phoneNum}}",
  "identitytype": "phone",
  "source": "summary",
  "specversion": "1.0",
  "type": "{{jdsEventType}}"
}
```

The flow treats HTTP 202 as a successful JDS post. Any other response is recorded as an error outcome for troubleshooting.

## Agent Desktop experience

The Agent Desktop layout includes the JDS widget. The widget receives the event associated with the caller identity and displays:

- the selected wrap-up code;
- the suggested wrap-up code(s);
- the post-call summary content; and
- a visual check or cross indicator showing whether the suggestion matched the selected code.

The JDS widget is separate from WXM widgets and separate from the headless screen-pop component. A screen-pop component may open or communicate with an external application, while the JDS widget presents Journey Data events in the desktop.

## Validation and reporting

### Postman

The Postman collection retrieves interactions and joins:

- task details;
- generated post-call summaries;
- proposed wrap-up codes; and
- transcript data where Captures metadata and a transcript file are available.

The script can filter by queue and interaction IDs, apply time ranges, and produce a CSV-oriented Visualizer output. Postman Visualizer does not reliably download files directly, so the generated CSV can be copied from the Visualizer or from the `csv_output` collection variable and saved as a `.csv` file.

### Bruno

The Bruno collection contains:

- interaction detail extraction by ID;
- generated summary extraction;
- JDS `wrapSuggestMatch` CSV extraction; and
- JDS `wrapSuggestNoMatch` CSV extraction.

The JDS CSV reports include:

- event ID;
- event time;
- identity;
- event type;
- initial contact reason;
- additional contact reasons;
- additional context;
- key actions taken;
- next steps;
- chosen wrap-up code;
- suggested wrap-up codes;
- match result;
- match indicator;
- JDS title and subtitle;
- icon type; and
- full event data JSON.

The JDS API supports RSQL filtering on the historic events endpoint. The Bruno requests use the workspace ID, event type and event-time range as filters.

## Customer validation approach

The initial operational data suggests a meaningful reduction in post-contact effort, but the reduction should not be attributed entirely to AI Assistant without further validation.

The recommended customer validation is:

1. Agree the baseline period and the post-launch period.
2. Normalise for call volume, call type, queue, transfer activity and staffing.
3. Measure ACW/AHT alongside wrap-code match rate.
4. Separate AI-enabled queues or cohorts from comparison cohorts where possible.
5. Confirm whether recovered time becomes cash savings, additional capacity or service-level improvement.
6. Review no-match events with operations and quality teams to understand whether the AI suggestion or the human selection was more appropriate.
7. Agree a customer-owned success threshold for accuracy and consistency.

The ROI model should be treated as a validation hypothesis until the customer confirms the labour-cost assumptions and the operational impact.

## Troubleshooting

### Summary is unavailable

The generated summary may not be ready immediately after interaction termination. Confirm that the summary retry loop is active and that the flow is using the correct organisation ID and task ID.

### Search returns no task

Confirm:

- the task ID is correct;
- `from` and `to` cover the task's `endedTime`;
- `timeComparator: endedTime` is present; and
- the lookback window is long enough.

### Wrap-up is blank

The task may not have completed wrap-up at the time of the Search request. Wait and retry. For transferred contacts, verify which task and final agent are being evaluated.

### Summary fields parse as blank

Check the exact composite key:

```text
orgID:taskId:ciUserId
```

Then confirm that the parser uses:

```text
$.summaries.POST_CALL['{{PostCallSummary_ID}}'].fieldName
```

Also confirm that the summary was sanitised before parsing.

### JDS post fails

Check:

- `/publish/v1/api/event` is used rather than the placeholder `/publish/v*/api/event`;
- the workspace ID is correct;
- the request body is valid JSON;
- boolean fields such as `WrapCodeMatch` are not quoted; and
- the event type is populated as `wrapSuggestMatch` or `wrapSuggestNoMatch`.

### JDS event is not visible

Verify that:

- the event received HTTP 202;
- the JDS identity matches the identity used by the desktop session;
- the correct workspace is being queried; and
- the Agent Desktop layout includes the JDS widget.

### Postman CSV button does nothing

This is a Postman Visualizer limitation: Postman does not support interactions that download resources from the Visualizer. Copy the CSV from the Visualizer or use the `csv_output` collection variable. Bruno can provide a working browser-style download button in its HTML visualization.

## Known limitations

- AI-proposed wrap-up codes are optional and may be absent.
- The implementation does not prescribe a fixed number of suggested codes; the service may return zero or more suggestions.
- Summary and wrap-up availability is asynchronous and requires retry handling.
- `lastWrapupCodeName` represents the final task state returned by Search and may reflect the final agent in a transferred interaction.
- A match indicates code equality, not that the AI suggestion is operationally correct.
- A no-match event requires review before concluding that the AI or the agent was wrong.
- Transcript extraction depends on Captures metadata and the availability of the transcript file path or download URL.
- Postman Visualizer is suitable for viewing and copying CSV output but not for reliable direct file download.
- Tenant IDs, workspace IDs, connectors, tokens, queue IDs and customer names must be parameterised before reuse.

## Source artifacts

The first implementation draft is based on these working artifacts:

- `PostCallSummary_toJDS_October2026_v3.json` — Flow Builder subflow export.
- Agent Desktop layout exports containing the JDS widget configuration.
- Postman collection for task, summary and transcript extraction.
- Bruno collection for interaction reporting and JDS event CSV extraction.

Credentials and tenant-specific values must be removed or replaced before the artifacts are shared outside the customer environment.

## Official references

- [Webex Contact Center Search API](https://developer.webex.com/webex-contact-center/docs/api/v1/search)
- [Historic Journey Events API](https://developer.webex.com/webex-contact-center/docs/api/v1/profile-creation-and-insights/historic-journey-events)
- [Guide for Contact Center Transcripts](https://developer.webex.com/webex-contact-center/docs/guide-for-contact-center-transcripts)
- [Migrating to CC vCon Transcripts](https://developer.webex.com/webex-contact-center/docs/migrating-to-cc-vcon-transcripts)

## Items to complete before publication

- Add the final architecture diagram or screenshot.
- Confirm the final Agent Desktop layout export.
- Confirm the final Postman and Bruno collection names.
- Remove all live tokens, organisation IDs, workspace IDs and customer-identifying data from distributable artifacts.
- Upload Template Flows 