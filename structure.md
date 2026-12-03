# App Structure and Navigation

For every control and variable name, see [variables-and-controls.md](variables-and-controls.md).

## Screen inventory
| Screen | File | Status | Purpose | Entry | Exit |
|---|---|---|---|---|---|
| `scrLanding` | `app/scrLanding.xml` | Existing | Home cards | App start | `scrRequests`, `scrApprovals` |
| `scrRequests` | `app/scrRequests.xml` | Existing | Own requests gallery, search, New Request | `scrLanding` | `scrRequestEdit` |
| `scrRequestEdit` | `app/scrRequestEdit.xml` | Existing | New/draft editing, CHC, Save Draft, Submit for Approval. Read-only for anything other than the user's own draft. | `scrRequests` | Back |
| `scrApprovals` | `app/scrApprovals.xml` | Existing | Requests assigned to the user as Signer 1 or 2 | `scrLanding` (approvers only) | `scrSectionHead`, `scrBranchHead` |
| `scrSectionHead` | `app/scrSectionHead.xml` | New, untested | Read-only Section Head review, Approve/Reject | `scrApprovals` | `scrApprovals` |
| `scrBranchHead` | `app/scrBranchHead.xml` | New, untested | Read-only Branch Head review, Approve/Reject | `scrApprovals` | `scrApprovals` |
| `scrRequestView` | — | Planned | Read-only completed/recipient view | Gallery or deep link | Back |

## Navigation map
```text
scrLanding   -- My Requests  --> scrRequests
scrLanding   -- My Approvals --> scrApprovals            (only if varIsApprover)
scrRequests  -- New / any card --> scrRequestEdit         (read-only unless own Drafting record)
scrApprovals -- my Branch Head turn, or only Signer 2 --> scrBranchHead
scrApprovals -- otherwise                               --> scrSectionHead
scrSectionHead / scrBranchHead -- Approve / Reject / Back --> scrApprovals
Email deep link -- request ID --> scrRequestView           (planned)
```

## Screen responsibilities
### `scrRequestEdit`
Editable project fields, external reference, Section Head (`cmbSectionHead`), Branch Head (`cmbBranchHead`), Document Recipient (`cmbRecipient`, temporary MP1 filter), CHC upload (`attCHC`), document links, Save Draft (`btnSaveDraft`), Submit for Approval (`btnSubmit`), and Review History (`conCardReviewHistoryEdit`), where the requestor sees rejection reasons. The internal reference is read-only. There are no approval buttons on this screen.

### `scrSectionHead` and `scrBranchHead`
Read-only request details as labels. The OHC/CHC links are always clickable. Each screen has its own Approve/Reject, plus a Review History card. Reject opens a dialog that requires a comment. `OnVisible` reloads the record. The action buttons only show when the status matches the stage and the user is the assigned signer. That's only for convenience: every handler re-reads the record from SharePoint and rechecks the status and signer before it patches.

### `scrRequestView` (planned)
Read-only information and links, for completed requests and recipients. A deep link must resolve the request ID and validate access.

## Shared state
`varSelectedRequest` holds the selected record (blank for a new request). `varCurrentUser` and `varMyIds` handle identity comparisons. `varApprovalMode` is legacy: it's always `false` now, so remove it once the review screens are tested. The status constants `stDraft`, `stS1`, `stS2`, `stFiling`, `stFilingFailed` and `stCompleted` must match the SharePoint choices.

## Gallery conventions
`Created By` decides what's in the requestor gallery. Signer 1 or Signer 2 decides what's in the approval gallery. Card titles show `Title` and fall back to the external reference while it's blank. Refresh data on demand and reload the selected record before acting. Don't lose unsaved edits during a refresh without warning the user.
