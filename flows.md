# Power Automate Flow Inventory and Contracts

## Inventory
| Flow | State | Called by | Responsibility |
|---|---|---|---|
| `ClaimExternalReference` | Existing | `btnSubmit` | Claims the **internal** reference despite its name. Keep the deployed flow name; don't rename it from the app. |
| `powerapps-ohc` | Existing | `btnSubmit` | Generates OHC PDF and returns `pdfurl` |
| `UploadCHC` | Prototype, not wired up | `btnSaveDraft` (planned) | Stores CHC in temporary SharePoint location, returns `chcurl` |
| `FileHandoverDocs` | Earlier proposal, deferred | None currently | Earlier filing design; avoid duplicating with new flow |
| `FinaliseHandoverRecord` | Planned | `btnApproveBH` (TODO placeholder in formula) | Official filing, links, recipient email |

## `ClaimExternalReference`
`btnSubmit` passes five arguments: user full name, raw project number, combined designation-number, user full name, apparatus type. Earlier versions also passed remarks, so **inspect the actual V2 trigger before changing the signature**. Output `referenceno` → `handoverRequests.Title` (renamed Internal Reference Number). Reference register location/schema unverified.

## `powerapps-ohc`
Seven arguments in order: combined project designation-number; WBS; apparatus type; region; user-entered external reference; claimed internal reference; SCADA. Output `pdfurl` → `varPDFUrl` → `handoverRequests.'Operation Handover Cert URL'`. Must be generated after claim and regenerated on corrected resubmission. Prefer returning file ID/path as well as sharing URL for later copying.

## `UploadCHC`
Proposed Power Apps V2 inputs: `RequestID` (Number), `CHCFile` (File). Create file in temporary SharePoint library/folder, get properties, return text `chcurl`. Validate PDF and file size; preserve prior link if no new upload. Standalone attachment control behavior should be tested or use supported Edit form attachment card.

## `FinaliseHandoverRecord` (planned)
**Trigger:** `btnApproveBH` sets Status to `Filing Documents`. Either call the flow at the TODO in that formula, or trigger it from the SharePoint status change. Pass request ID and retrieve authoritative current fields/links from SharePoint; do not rely solely on stale app values.

**Steps:**
1. Verify both approvals and current filing state.
2. Resolve project folder under Commissioning. If exists, use it; otherwise create. Independently ensure `OHC` and `CHC` subfolders.
3. Fetch temporary OHC and CHC by valid file identifiers/paths, not blindly from sharing URLs.
4. Copy files to official subfolders with approved naming convention. Define collision/overwrite policy before enabling.
5. Get official file links and folder link; update `handoverRequests` and reference register if applicable.
6. Send recipient email with project identifiers, official OHC/CHC links and deep link to read-only Power Apps record.
7. Record notification outcome and set completion status per business policy. Retry without reapproving or duplicating files/emails.

**Expected outputs:** official OHC URL, official CHC URL, folder URL, filing/notification result. Exact trigger and response schema are not yet implemented.

## Destination
User-specified Commissioning parent:
`https://clpgroup.sharepoint.com/sites/sp_org_files_clpp_psbg_td_planningandresources/PlanningResources(ex-EDMS)/COMM%20%26%20OP/Commissioning/Commissioning`

**Folder naming rule to retain pending confirmation:** for raw project `115340` and SCADA `AWR`, `PJ15-340 AWR SS` (`PJ` fixed; digits 2–3 and 4–6; SCADA; `SS`). A later example used `C0-104615` as folder, but that was not confirmed as replacement.

**File naming:** `Operation Handover Cert (Power Cable) - C0-104615 - TTH SS.pdf` and `Construction Handover Cert (Power Cable) - C0-104615 - TTH SS.pdf`. Apparatus, designation, number and SCADA are dynamic.

## Connections and security
Flow run-only access, Dataverse environment workflow privilege (`prvReadWorkflow`), SharePoint library access and recipient permissions must be tested separately. The file links must be accessible to assigned signers and recipient. Never assume a returned `Link to item` automatically grants access.