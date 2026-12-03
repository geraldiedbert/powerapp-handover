# Business Logic and State Machine

## Statuses
| Status | Constant | Meaning | Editable by requestor? | Who acts next? | Implemented? |
|---|---|---|---|---|---|
| Drafting | `stDraft` | New, or rejected by either approver | Yes, the creator | Requestor | Yes |
| Awaiting Section Head | `stS1` | Submitted, with an internal reference and a generated OHC | No | Signer 1 | Yes |
| Awaiting Branch Head | `stS2` | Section Head approved | No | Signer 2 | Yes |
| Filing Documents | `stFiling` | Both approvals received; official filing underway | No | Automation | Status is set; the filing flow isn't built |
| Filing Failed | `stFilingFailed` | Filing needs a retry | No | Maintainer / authorised retry | No |
| Sent & Completed | `stCompleted` | Official files and links stored, notification sent | No | Recipient (read-only) | No |

`Issued` is from the earlier one-step release. Don't mix it into the approval lifecycle without an explicit migration decision.

## Transitions
```text
            Save Draft (btnSaveDraft)
                 │
                 ▼
  ┌──────────► Drafting ◄─────────────────────────────┐
  │              │                                     │
  │              │ Submit for Approval (btnSubmit)     │
  │              │  claim internal ref → generate OHC  │
  │              ▼                                     │
  │   Awaiting Section Head ── Reject (comment) ───────┤  btnRejectSH
  │              │                                     │
  │              │ Approve (btnApproveSH)              │
  │              ▼                                     │
  │   Awaiting Branch Head ─── Reject (comment) ───────┘  btnRejectBH
  │              │
  │              │ Approve (btnApproveBH)
  │              ▼
  │      Filing Documents ── flow fails ──► Filing Failed ── retry ──┐
  │              │                                                   │
  │              │ flow succeeds                                     │
  │              ▼                                                   │
  │      Sent & Completed  ◄─────────────────────────────────────────┘
  │
  └── a rejected request is edited and resubmitted. It keeps its internal reference,
      the OHC is regenerated, and it goes through BOTH approvals again.
```

| From | Action | Who | To | History entry |
|---|---|---|---|---|
| (none) / Drafting | Save Draft | Creator | Drafting | None |
| Drafting | Submit for Approval | Creator | Awaiting Section Head | `Submitted` (Stage: Requestor) |
| Awaiting Section Head | Approve | Signer 1 | Awaiting Branch Head | `Approved` (Stage: Section Head) |
| Awaiting Section Head | Reject + comment | Signer 1 | Drafting | `Rejected` + comment (Stage: Section Head) |
| Awaiting Branch Head | Approve | Signer 2 | Filing Documents | `Approved` (Stage: Branch Head) |
| Awaiting Branch Head | Reject + comment | Signer 2 | Drafting | `Rejected` + comment (Stage: Branch Head) |
| Filing Documents | Filing succeeds / fails | Flow | Sent & Completed / Filing Failed | Planned |

## Save Draft
`btnSaveDraft`: snapshot the inputs, then Patch/create `handoverRequests` with the external reference, project fields, Document Type, Apparatus Type, both Person signers, and Status Drafting. Reload by ID. **Do not claim internal reference or generate OHC on Save Draft.** For V2, upload CHC to temporary storage and save returned URL when file provided; a draft may remain saved if upload fails, but must not be submitted without the CHC link.

## Submit for Approval
`btnSubmit`: require a saved draft and the required fields (external reference, designation, number, apparatus, region, SCADA, WBS and both signers; the saved CHC URL check is **not implemented yet**). Save latest values **including both signers**. Claim internal reference via `ClaimExternalReference` only if Title blank, immediately persist Title, generate OHC via `powerapps-ohc` with internal and external references, persist OHC URL, set Awaiting Section Head only after PDF success. Remarks optional, with `N/A` fallback if flow requires a nonblank input. Check actual flow argument count before modifying.

## Section Head (`scrSectionHead`)
Read-only review. If the latest Status is Awaiting Section Head and the current user is Signer 1:
- **Approve** → Awaiting Branch Head.
- **Reject** → Drafting, back to the requestor.

A returned draft may change project details. On resubmission it must regenerate the OHC and reuse the internal reference already claimed.

## Branch Head (`scrBranchHead`)
Read-only review. If the latest Status is Awaiting Branch Head and the current user is Signer 2:
- **Approve** → Filing Documents and start filing (the flow call is still a TODO).
- **Reject** → Drafting, back to the **requestor** (not the Section Head). After the requestor resubmits, the Section Head has to approve again.

Don't mark the request complete just because the approval succeeded.

## Rejection comments and review history
- A rejection **always** needs a comment. Reject opens a dialog (`conRejectOverlaySH`/`BH`) with a multi-line box. The confirm button stays disabled until there's non-blank text, and the handler checks again with `IsBlank(Trim(...))`.
- Every Submit, Approve and Reject adds a row to the `handoverHistory` list (see [data.md](data.md)). Save Draft doesn't.
- The Review History card (`conCardReviewHistoryEdit`/`SH`/`BH`) shows these rows newest first. When a request is returned, the requestor sees the rejection reason there.
- The status Patch runs first, then the history Patch. They aren't transactional: if the history write fails, the status has still changed and the user sees an error.

## Filing and notification
One idempotent flow ensures project/OHC/CHC folders, copies source PDFs to official Commissioning, obtains official links, updates request and reference register if required, and notifies recipient. On filing failure, retain source links and set Filing Failed. On email failure, preserve filed links and track notification retry separately. Completion should reflect a clear policy on whether notification is required.

## Authorization and consistency
- UI visibility is convenience, not security. Check latest SharePoint record, signer email and stage in every approval action.
- Requestor edits only own Drafting records; other records view-only.
- SharePoint item permissions, flow connections and environment roles are separate controls.
- Concurrent clicks and stale status need protection; read-before-Patch helps but is not a fully atomic transition.
- Reference claim and SharePoint Patch are not transactional; failure between them can consume a reference. Track retries.

## Validation and errors
Do not claim references when required data missing. Use `IfError` for connector failures. Distinguish saved draft, uploaded CHC, claimed reference, generated OHC, filed documents and sent notification as separate success milestones. Don't show 'issued' wording while the request is awaiting Section Head: the submit button is now labelled "Submit for Approval".