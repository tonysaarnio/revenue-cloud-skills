# Approvals

All paths are under `/services/data/v68.0`. Responses are arrays of `{ "isSuccess", "outputValues", "errors" }`.

## Submit for approval

Use for discounts of 15% or more. `objectId` is the Quote Id. The standard `submit` action uses the org's standard Quote approval process, so confirm that the process and its entry criteria exist before relying on it.

```
POST /services/data/v68.0/actions/standard/submit
```

```json
{ "inputs": [ { "objectId": "0Q0000000000001AAA", "comment": "20% discount — submitting for approval" } ] }
```

## Preview the approval chain (optional)

Advanced Approvals `preview` only previews. Submission is always the `submit` action above.

```
POST /services/data/v68.0/connect/advanced-approvals/approval-submission/preview
```

```json
{ "flowApiName": "Quote_Approval_Flow", "objectApiName": "Quote", "recordId": "0Q0000000000001AAA" }
```

`Quote_Approval_Flow` is an example name. Resolve the real flow API name in the connected org.

## Review a work item

```
POST /services/data/v68.0/actions/standard/reviewApprovalWorkItem
```

```json
{ "inputs": [ { "approvalWorkItemId": "9jR000000000001AAA", "approvalDecision": "approve", "comments": "Looks good." } ] }
```

`approvalDecision` is `approve` or `reject`.

## Recall a submission

```
POST /services/data/v68.0/actions/standard/recallApprovalSubmission
```

```json
{ "inputs": [ { "approvalSubmissionId": "9iP000000000001AAA", "comments": "Recalling to revise pricing." } ] }
```

## Verify

After a submit, confirm an `ApprovalSubmission` exists for the quote and read each work item's status. After a review, re-read the work item and its siblings rather than trusting the quote's approval status field alone.
