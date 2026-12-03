# Business Logic and State Machine

## Statuses
| Status | Meaning | Editable by requestor? | Who acts next? |
|---|---|---|---|
| Drafting | In preparation or returned by Section Head | Yes, creator | Requestor |
| Awaiting Section Head | Submitted with internal reference and generated OHC | No | Signer 1 |
| Awaiting Branch Head | Section Head approved | No | Signer 2 |
| Filing Documents | Both approvals received, official filing underway | No | Automation |
| Filing Failed | Filing needs retry | No | Maintainer/authorized retry |
| Sent & Completed | Official files and links stored; notification handled | No | Recipient/read-only |

`Issued` was used in the earlier one-step release; do not mix it with the approval lifecycle without an explicit migration decision.

## Save Draft
Snapshot inputs, Patch/create `handoverRequests`, save external reference, project fields, both Person signers, Status Drafting. Reload by ID. **Do not claim internal reference or generate OHC on Save Draft.** For V2, upload CHC to temporary storage and save returned URL when file provided; a draft may remain saved if upload fails, but must not be submitted without the CHC link.

## Submit for Approval
Require saved draft and required fields (external reference, designation, number, apparatus, region, SCADA, WBS, both signers, and saved CHC URL). Save latest values **including both signers**. Claim internal reference via `ClaimExternalReference` only if Title blank, immediately persist Title, generate OHC via `powerapps-ohc` with internal and external references, persist OHC URL, set Awaiting Section Head only after PDF success. Remarks optional, with `N/A` fallback if flow requires a nonblank input. Check actual flow argument count before modifying.

## Section Head
Read-only review; if latest Status Awaiting Section Head and current user matches Signer 1, Approve → Awaiting Branch Head; Reject → Drafting. A returned draft may change project details and must regenerate OHC on resubmission while reusing claimed reference.

## Branch Head
Read-only review; if latest Status Awaiting Branch Head and current user matches Signer 2, Approve → Filing Documents and initiate filing; Reject → Awaiting Section Head. Do not mark complete merely because approval succeeded.

## Filing and notification
One idempotent flow ensures project/OHC/CHC folders, copies source PDFs to official Commissioning, obtains official links, updates request and reference register if required, and notifies recipient. On filing failure, retain source links and set Filing Failed. On email failure, preserve filed links and track notification retry separately. Completion should reflect a clear policy on whether notification is required.

## Authorization and consistency
- UI visibility is convenience, not security. Check latest SharePoint record, signer email and stage in every approval action.
- Requestor edits only own Drafting records; other records view-only.
- SharePoint item permissions, flow connections and environment roles are separate controls.
- Concurrent clicks and stale status need protection; read-before-Patch helps but is not a fully atomic transition.
- Reference claim and SharePoint Patch are not transactional; failure between them can consume a reference. Track retries.

## Validation and errors
Do not claim references when required data missing. Use `IfError` for connector failures. Distinguish saved draft, uploaded CHC, claimed reference, generated OHC, filed documents and sent notification as separate success milestones. Do not display 'issued' while awaiting Section Head.