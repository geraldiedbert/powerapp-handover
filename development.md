# Development Roadmap, Risks and Tests

## Working method
Implement one change at a time. Keep existing functionality operational during screen migration. Record affected screens/controls, SharePoint fields, flow contracts and test outcome. Use separate test users for requestor, Section Head and Branch Head.

## Current status snapshot
| Item | State | Notes |
|---|---|---|
| Draft save (`btnSaveDraft`) | Reported working | Saves both signers, Document Type and Apparatus Type. No PDF until submit. |
| Gallery and signer defaults | Reported working | Card title falls back to the external reference while Title is blank. |
| Internal reference claim | Existing flow | The flow name `ClaimExternalReference` is misleading. |
| Submit (`btnSubmit`) | Existing | Now also saves the signers. Sets Awaiting Section Head after the OHC is generated. |
| Section/Branch Head review | **New screens, untested** | `scrSectionHead`, `scrBranchHead`. Old `varApprovalMode` path no longer used. |
| CHC upload | In progress | `attCHC` isn't wired to `UploadCHC`, and URL persistence isn't confirmed. |
| Document Recipient | Temporary | `cmbRecipient` copies the Branch Head picker (MP1) and is saved. Final filters still to do. |
| Review history / reject comments | **New, untested** | Needs the `handoverHistory` list. Reject dialog on both review screens. |
| Final filing and email | Planned | `FinaliseHandoverRecord`. `btnApproveBH` has a TODO where it should be called. |

## Priority backlog
1. Paste the renamed screens into Studio (or rename in the Tree view using the map in [variables-and-controls.md](variables-and-controls.md)). Add the two new screens.
2. Add the `Filing Documents`, `Filing Failed` and `Sent & Completed` Status choices in SharePoint, and create the `handoverHistory` list (data.md). Do both before testing the review screens.
3. Test Section Head and Branch Head approve/reject with separate accounts. Then remove `varApprovalMode` and the debug labels (`lblDebugLanding`, `lblDebugApprovals`).
4. Restore a supported CHC upload, persist its URL, and check both approvers can open it. Add the CHC-present check to `btnSubmit`.
5. Finalise the `cmbRecipient` filters, and decide whether a recipient is required on submit.
6. Build the official Commissioning filing and recipient notification flow, and call it from `btnApproveBH`.
7. Add `scrRequestView` for completed records and deep links.
8. Test end to end and review environment/SharePoint permissions.

## Known risks
- Previous `prvReadWorkflow` environment role error for trial users.
- Creator email alias/UPN mismatch; use normalized identities.
- Prefix duplication if designation is stored inside raw project number.
- Claim succeeds but Title Patch fails: possible duplicate reference.
- `IfError` handles surfaced failures but not cross-service transactions.
- Multiple requests per project can collide on folder or file names.
- CHC/OHC temporary links may be inaccessible to approvers; SharePoint Read access required.
- Same user as both signers can hide handoff issues in testing.
- Approval button visibility is not authorization; recheck signer and status on click.

## Five-minute smoke test
1. Create draft, select both signers, upload CHC, save; check URL and same record ID.
2. Reopen: fields and signer defaults retained; CHC opens.
3. Submit: internal reference in Title, OHC PDF with both references, Awaiting Section Head.
4. Section Head approves → Awaiting Branch Head; Branch Head approves → Filing Documents.
5. Filing completes → official OHC/CHC links and recipient email; read-only record. For a separate test, reject at each stage and verify return status.

## Change log
| Date | Component | Change | Dependencies | Test result |
|---|---|---|---|---|
| 2026-12-03 | All screens | Renamed screens and controls to remove auto-generated and `_1`/`2` names (map in variables-and-controls.md) | Apply the same renames in Studio | Not tested |
| 2026-12-03 | `scrRequestEdit` | Removed the duplicated paste and the truncated `btnApprove_1`. Fixed the `drpRegion` default (was reading Document Type), the `drpProjectDesignation` default (`"C0"` was stored with literal quotes), the OHC icon/link launch, the `cmbRecipient` filter and the `cmbBranchHead` search field. Save Draft now also saves Document Type and Apparatus Type; Submit now also saves both signers. Submit renamed to "Submit for Approval". | — | Not tested |
| 2026-12-03 | `scrSectionHead`, `scrBranchHead`, `scrRequestEdit` | Reject now always returns to the requestor and needs a comment (dialog). Submit, Approve and Reject write to `handoverHistory`. Review History card on all three screens. `cmbRecipient` copies the Branch Head picker and is saved. Shared component templates added in `app/components/`. | `handoverHistory` list | Not tested |
| 2026-12-03 | `scrApprovals`, `scrSectionHead`, `scrBranchHead` | New review screens with server-side status and signer rechecks. Approvals gallery routes to them. Status badges unified. | New Status choices | Not tested |
## Open decisions
- Which exact OHC URL column name is deployed? (The code uses `Operation Handover Cert URL`.)
- Does the Recipient come from a picker (`cmbRecipient`, Office 365 users) or from a project/region mapping? Which column stores it?
- Should Approve allow an optional comment as well?
- Should completion require the email to succeed, or only successful filing?
- Which folder naming convention is authoritative (PJ digits/SCADA, or combined designation-number)?
- How should file collisions and partial retries be handled?
