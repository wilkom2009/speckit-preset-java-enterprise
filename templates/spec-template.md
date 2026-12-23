## Business Decision Traceability

Preserve approved business decisions and their original
identifiers when available.

| Decision ID | Business Decision | Related Requirements | Approval Source | Status   |
| ----------- | ----------------- | -------------------- | --------------- | -------- |
| [ID]        | [Decision]        | [FR-XXX]             | [Reference]     | [Status] |

Allowed statuses: APPROVED, PENDING, REJECTED.

- Preserve the original business meaning of each decision.
- Link decisions to the relevant functional requirements.
- Distinguish approved decisions from assumptions.
- Never invent approval sources or decision identifiers.
- Report conflicting decisions explicitly.
- Do not silently override approved decisions.

If no prior decisions exist, explicitly state this.

## Functional Scope Boundaries

### In Scope

- [Explicitly supported business capability]

### Out of Scope

- [Explicitly excluded business capability]

### Business Constraints

- [Applicable business rule or restriction]

Do not introduce additional business capabilities
without supporting requirements or explicit approval.

## Functional Compatibility

| Existing Behavior | Expected Behavior   | Change Required | Justification |
| ----------------- | ------------------- | --------------- | ------------- |
| [Behavior]        | [Expected behavior] | [Yes/No]        | [Reason]      |

- Identify existing behaviors affected by the feature.
- Preserve existing behavior unless an approved
  requirement explicitly authorizes a change.
- Identify potential impacts on existing users
  and external consumers.

If no existing behavior is affected, state this
and briefly justify the conclusion.

## Outstanding Decisions

| Decision ID | Open Question | Owner   | Blocking Stage |
| ----------- | ------------- | ------- | -------------- |
| [ID]        | [Question]    | [Owner] | [Stage]        |

Allowed blocking stages:

- SPECIFICATION
- TECHNICAL_DESIGN
- IMPLEMENTATION
- NON_BLOCKING

Preserve unresolved decisions without inventing answers.

Reference deferred technical decisions without
introducing implementation details into the specification.

If no outstanding decisions exist, explicitly state this.
