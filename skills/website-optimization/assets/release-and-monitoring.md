# Release and monitoring handoff

- **Change and scope** [release or change link, affected pages and journeys]
- **Environment and date** [staging or production, test date, release date if applicable]
- **Live authorization** [who approved what and when, pending, or no live release in scope]
- **Rollback** [condition, how to restore, owner, and whether tested]

## Verification

Use the same conditions for before and after checks where possible. Mark pending outcomes with a follow-up date and owner.

| Check and pass condition | Before | After | Status | Evidence and next step |
| --- | --- | --- | --- | --- |
| [page or journey and expected result] | [baseline or unavailable] | [result or pending] | [pass / fail / pending] | [environment, method, date, artifact, and follow-up if needed] |

## Monitoring

Record active checks after verifying their configuration and alert delivery. Keep the table short and use existing sources where possible.

| Signal and source | Baseline | Frequency and threshold | Owner and response | Status |
| --- | --- | --- | --- | --- |
| [signal, URL or journey, dashboard or test] | [value and window] | [frequency, sustained threshold, and alert destination if applicable] | [who investigates and first action] | [proposed / active / pending verification] |

**Next review** [date or trigger, owner, pending metrics or decisions]
