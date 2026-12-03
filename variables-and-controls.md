# Variables and Controls Reference

Every global and context variable, constant, data source, control and shared component in the app, plus the naming rules. The source files in `app/` are Power Apps YAML (the code you get from **Copy code** in Studio). They have an `.xml` extension, but the content is YAML.

## Naming conventions

Power Apps needs every control name to be unique across the **whole app**, not just within one screen. Names use this pattern:

`<prefix><Purpose>[<ScreenTag>]`

| Prefix | Control type | Prefix | Control type |
|---|---|---|---|
| `scr` | Screen | `gal` | Gallery |
| `con` | Container (group/auto-layout) | `lbl` | Label |
| `txt` | Text input | `drp` | Drop down |
| `cmb` | Combo box | `att` | Attachments |
| `btn` | Button | `icon` | Icon |
| `rect` | Rectangle | `circ` | Circle |

**Screen tags** go at the end of a name when the same control would otherwise appear on more than one screen:

| Tag | Screen | Used for |
|---|---|---|
| `Landing` | `scrLanding` | Body, header, debug label |
| `Requests` | `scrRequests` | Every control (search bar, gallery template) |
| `Approvals` | `scrApprovals` | Every control (search bar, gallery template) |
| `Edit` | `scrRequestEdit` | Layout controls only: body, header, back button, scroll panes, divider |
| `SH` | `scrSectionHead` | Every control |
| `BH` | `scrBranchHead` | Every control (mirrors `scrSectionHead`) |

The form inputs on `scrRequestEdit` (`txtExternalRef`, `cmbSectionHead`, `attCHC` and so on) have **no tag**. They're the only editable copies, and other formulas refer to them by these names. The review screens show the same fields as read-only labels named `lbl<Field>Value<Tag>`, for example `lblExternalRefValueSH`.

Rules:
- No auto-generated names (`ComboBox1_3`, `Label3_4`, `Container1`), and no trailing `_1` or `2` suffixes.
- When you copy a control in Studio, rename the copy straight away, because Studio adds a `_1` suffix.
- In a gallery template, the label name says which field it shows, for example `lblCardExternalRefRequests` rather than `lblCardRDocType`.

## Global variables (set with `Set`)

| Variable | Type | Set in | Read in | Notes |
|---|---|---|---|---|
| `varCurrentUser` | Office365 profile record | `App.OnStart` | `lblWelcome`, `galApprovals.Items`, `varIsApprover`, `varMyIds` | `Office365Users.MyProfileV2()`; use `.mail`, `.userPrincipalName`, `.displayName`. |
| `varIsApprover` | Boolean | `App.OnStart` | `conCardMyApprovals.Visible/Height` | True when the user is in `commteam-members` with Seniority MP1 or MP3. |
| `varMyIds` | Single-column table (lower-case text) | `App.OnStart` | Edit-screen `DisplayMode`/`Visible`, approval routing, Approve/Reject checks | The user's email, mail and UPN, so you can write `Lower(x.Email) in varMyIds` even when aliases differ. |
| `varSelectedRequest` | `handoverRequests` record or Blank | `App.OnStart` (Blank), `btnNewRequest` (Blank), `btnBackRequests` (Blank), `btnCardTapRequests`, `btnCardTapApprovals`, `btnSaveDraft`, `btnSubmit`, `scrSectionHead/BranchHead.OnVisible`, `btnApprove*`/`btnReject*` | All detail screens | The request being viewed. Blank means a new request. Always reloaded with `LookUp(..., ID = ...)` after a Patch. |
| `varPDFUrl` | Text | `App.OnStart` (""), `btnNewRequest` (""), `btnBackRequests` (Blank), `btnSubmit` | `iconOHC`, `lblOHCName`, `lblOHCLink` | OHC link returned by `powerapps-ohc` in this session. The saved copy is `'Operation Handover Cert URL'`. |
| `varRefResult` | Flow response | `btnSubmit` | `btnSubmit` | Raw `ClaimExternalReference` response. |
| `varRefNo` | Text | `btnSubmit` | `btnSubmit` | Internal reference that was claimed (or the existing Title). Written to `Title`. |
| `varPDFResult` | Flow response | `btnSubmit` | `btnSubmit` | Raw `powerapps-ohc` response (`.pdfurl`). |
| `varApprovalMode` | Boolean | `App.OnStart`, `btnCardTapRequests`, `btnNewRequest`, `btnBackRequests` (all `false`) | `scrRequestEdit` (`DisplayMode`, `Visible`), `lblDebugLanding`, `lblDebugApprovals` | **Legacy.** Nothing sets it to `true` now that approvals use their own screens. Remove it once the review screens are tested. |

## Context variables (`UpdateContext`, screen-scoped)

| Variable | Screen(s) | Set by | Read by | Notes |
|---|---|---|---|---|
| `locShowRejectDialog` | `scrSectionHead`, `scrBranchHead` | `OnVisible` (false), `btnReject*` (true), `btnRejectCancel*` / `btnRejectConfirm*` (false) | `conRejectOverlay*.Visible` | Shows the reject-comment dialog. Each screen has its own copy. |

## Status constants (set in `App.OnStart`)

These must exactly match the `handoverRequests.Status` choice values.

| Constant | Value | In SharePoint today? |
|---|---|---|
| `stDraft` | `Drafting` | Yes |
| `stS1` | `Awaiting Section Head` | Yes |
| `stS2` | `Awaiting Branch Head` | Yes |
| `stFiling` | `Filing Documents` | **Add the choice before using `btnApproveBH`** |
| `stFilingFailed` | `Filing Failed` | Planned |
| `stCompleted` | `Sent & Completed` | Planned |

`Issued` is a legacy value from the earlier one-step release. The status badges still colour it, but no formula sets it.

## Formula-local variables (`With`)

| Control | Locals |
|---|---|
| `btnSaveDraft.OnSelect` | `_externalRef`, `_projDesignation`, `_projNum`, `_scada`, `_regionText`, `_wbs`, `_remarks`, `_docType`, `_apparatus`, `_signer1Name`, `_signer1Mail`, `_signer2Name`, `_signer2Mail`, `_recipientName`, `_recipientMail` |
| `btnSubmit.OnSelect` | The same as Save Draft, plus `_user`, `_regionValue`, and `_projCombined` (`"<designation>-<number>"`). `_remarks` falls back to `N/A`. |
| `btnApprove*` (SH, BH) | `_latest`: the freshly re-read request record |
| `btnRejectConfirm*` (SH, BH) | `_latest`, plus `_comment` (`Trim(txtRejectComment*.Text)`) |

## Data sources and flows

| Name | Kind | Used by |
|---|---|---|
| `handoverRequests` | SharePoint list | Everything. See [data.md](data.md). |
| `handoverHistory` | SharePoint list (**new**) | `btnSubmit`, `btnApprove*` and `btnRejectConfirm*` write to it; `galReviewHistory*` reads it. See [data.md](data.md). |
| `commteam-members` | SharePoint list | `varIsApprover`, `cmbSectionHead` (MP3), `cmbBranchHead` (MP1), `cmbRecipient` (MP1 for now) |
| `Office365Users` | Connector | `varCurrentUser` |
| `ClaimExternalReference` | Power Automate flow | `btnSubmit`: claims the **internal** reference. The flow's name is misleading but it's the deployed name, so don't rename it from the app. |
| `powerapps-ohc` | Power Automate flow | `btnSubmit`: generates the OHC PDF |

## Screens

| Screen | File | Purpose |
|---|---|---|
| `scrLanding` | `app/scrLanding.xml` | Home: My Requests / My Approvals cards |
| `scrRequests` | `app/scrRequests.xml` | Requestor's own requests gallery, New Request |
| `scrRequestEdit` | `app/scrRequestEdit.xml` | Create or edit a draft, Save Draft, Submit for Approval. Read-only for anything that isn't the user's own draft. |
| `scrApprovals` | `app/scrApprovals.xml` | Requests where the user is Signer 1 or Signer 2 |
| `scrSectionHead` | `app/scrSectionHead.xml` | Read-only Section Head review, Approve/Reject |
| `scrBranchHead` | `app/scrBranchHead.xml` | Read-only Branch Head review, Approve/Reject |


## Key controls

### `scrLanding`
| Control | Purpose |
|---|---|
| `lblMyRequestsTitle` | Opens `scrRequests` |
| `conCardMyApprovals` / `lblMyApprovalsTitle` | Opens `scrApprovals`. The card is hidden unless `varIsApprover`. |
| `lblWelcome` | "Welcome, <name>" |
| `lblDebugLanding` | Debug readout of `varApprovalMode` / `varSelectedRequest`. Remove before release. |

### `scrRequests`
| Control | Purpose |
|---|---|
| `txtSearchRequests` | Filters by Title or Document Type |
| `iconRefreshRequests` | `Refresh(handoverRequests)` |
| `galRequests` | Requests created by the current user, newest first |
| `lblCardRefRequests` | Internal reference, falling back to the external reference while the request is a draft |
| `conStatusBadgeRequests` / `lblStatusBadgeRequests` | Status pill (palette in [style.md](style.md)) |
| `btnCardTapRequests` | Transparent overlay. Loads the record and opens `scrRequestEdit`. |
| `btnNewRequest` | Clears the selection and opens `scrRequestEdit` |
| `btnBackRequests` | Clears state and goes back to `scrLanding` |

### `scrRequestEdit`
| Control | Bound to / purpose |
|---|---|
| `cmbSectionHead` | Signer 1. `commteam-members` with Seniority MP3. |
| `cmbBranchHead` | Signer 2. `commteam-members` with Seniority MP1. |
| `cmbRecipient` | `Document Recipient`. Optional. Temporarily the same list as Branch Head (MP1). |
| `txtExternalRef` | `External Reference Number` |
| `drpProjectDesignation` + `txtProjectNumber` | `Project Designation` (C0/C1/C2/OW) + `Project Number` |
| `txtScadaCode` | `Substation SCADA Code` |
| `drpRegion` | `Region` (Choice) |
| `txtWBS` | `WBS Number` |
| `txtRemarks` | `Additional Remarks` |
| `txtInternalRef` | `Title` (Internal Reference), always read-only. Its container `conFieldInternalRef` is collapsed (`Height: 0`). |
| `drpDocumentType` | `Document Type` (Choice) |
| `drpApparatusType` | `Apparatus Type` (Choice) |
| `conChipOHC`, `iconOHC`, `lblOHCLink` | Open the generated OHC |
| `conChipCHC`, `lblCHCLink`, `attCHC` | Open or attach the CHC. `attCHC` isn't wired to `UploadCHC` yet. |
| `conCardReviewHistoryEdit` / `galReviewHistoryEdit` | `handoverHistory` rows for this request, newest first. Rejection reasons show here. |
| `btnSaveDraft` | Creates or updates the record as Drafting, including both signers, Document Type and Apparatus Type |
| `btnSubmit` | Validates the form, saves (including the recipient), claims the internal reference, generates the OHC, sets status to Awaiting Section Head, and logs `Submitted` |
| `btnBackEdit` | `Back()` |

### `scrApprovals`
| Control | Purpose |
|---|---|
| `txtSearchApprovals` / `iconRefreshApprovals` | Search and refresh |
| `galApprovals` | Requests where the user is Signer 1 or 2. Ones waiting on the user come first (`MyTurn` column). |
| `btnCardTapApprovals` | Opens `scrBranchHead` when it's the user's Branch Head turn (or the user is only Signer 2), otherwise `scrSectionHead` |
| `btnBackApprovals` | Back to `scrLanding` |
| `lblDebugApprovals` | Debug readout. Remove before release. |

### `scrSectionHead` / `scrBranchHead` (identical layouts, tag `SH` / `BH`)
| Control | Purpose |
|---|---|
| `OnVisible` (screen) | Reloads `varSelectedRequest` from SharePoint |
| `lblNotice*` | "No action needed…" banner, shown when the user can't act at this stage |
| `conCardReference*` | Internal ref, external ref, status, document type, requested by, last modified |
| `conCardProject*` | Project number, SCADA, region, WBS, apparatus type, remarks |
| `conCardSignatories*` | Section Head, Branch Head |
| `conCardDocuments*` (`lblOHCLink*`, `lblCHCLink*`) | Open OHC/CHC. Always clickable. |
| `conHeaderActions*` | Approve/Reject, visible only when the status matches the stage and the user is the assigned signer |
| `conCardReviewHistory*` | Review History timeline (`galReviewHistory*`) |
| `btnApproveSH` | Awaiting Section Head → Awaiting Branch Head, logs `Approved` |
| `btnApproveBH` | Awaiting Branch Head → Filing Documents, logs `Approved` |
| `btnRejectSH` / `btnRejectBH` | Opens the reject dialog (it doesn't reject by itself) |
| `conRejectOverlay*` | Dialog: `rectRejectBackdrop*` (dims the screen and blocks clicks), `conRejectDialog*`, `txtRejectComment*` (multi-line, required) |
| `btnRejectConfirm*` | Disabled while the comment is blank. Sets Drafting (back to the requestor) and logs `Rejected` with the comment. |
| `btnRejectCancel*` | Closes the dialog and clears the comment |
| `btnBackSH` / `btnBackBH` | Back to `scrApprovals` |

Every Approve/Reject handler re-reads the record and checks both the status and the signer's identity before it patches anything. Reject also checks that the comment isn't blank.

## Shared components (`app/components/`)

These are **paste templates**, not Power Apps component-library components. Each file is a control tree in the same YAML format as the screens, with `__TAG__` where the screen tag goes. To reuse one:

1. Open the file and find-and-replace `__TAG__` with the target screen's tag, plus any other `__PLACEHOLDER__` the header comment lists.
2. In Studio, right-click the parent container (or the screen) and choose **Paste code**.

| File | What it is | Used on | Placeholders |
|---|---|---|---|
| `statusBadge.xml` | Status pill for a gallery row (`st*` constants, palette in style.md) | `galRequests`, `galApprovals` | `__TAG__` |
| `pageHeader.xml` | 72px header: Back button, title, right-aligned `conHeaderActions__TAG__` | `scrRequestEdit`, `scrSectionHead`, `scrBranchHead` | `__TAG__`, `__Title__` |
| `readOnlyField.xml` | Caption and read-only value box | Every field on `scrSectionHead` / `scrBranchHead` (and the planned `scrRequestView`) | `__TAG__`, `__FIELD__`, `__Caption__`, `__Column__` |
| `documentsCard.xml` | Read-only Documents card with OHC and CHC "Open ↗" links | `scrSectionHead`, `scrBranchHead` | `__TAG__` |
| `reviewHistoryCard.xml` | Review History card: a timeline gallery over `handoverHistory` | `scrRequestEdit`, `scrSectionHead`, `scrBranchHead` | `__TAG__` |
| `rejectDialog.xml` | Modal reject dialog: mandatory comment, then status → Drafting and a `handoverHistory` row | `scrSectionHead`, `scrBranchHead` | `__TAG__`, `__Role__`, `__stStage__`, `__Signer column__` |
| `galApprovals.xml` | Copy of the whole `galApprovals` gallery from `scrApprovals` (it isn't shared) | `scrApprovals` only | None |

The copies on the screens match the templates. If you change a shared piece, change the template and every screen that uses it.

## Full control trees

### `scrLanding` (12 controls)
<details><summary>Full control tree</summary>

- `conBodyLanding` (GroupContainer)
  - `conLandingCards` (GroupContainer)
    - `conCardMyRequests` (GroupContainer)
      - `lblMyRequestsTitle` (Label)
      - `lblMyRequestsDesc` (Label)
    - `conCardMyApprovals` (GroupContainer)
      - `lblMyApprovalsTitle` (Label)
      - `lblMyApprovalsDesc` (Label)
- `conHeaderLanding` (GroupContainer)
  - `lblAppTitle` (Label)
  - `lblWelcome` (Label)
- `lblDebugLanding` (Label)

</details>

### `scrRequests` (28 controls)
<details><summary>Full control tree</summary>

- `conBodyRequests` (GroupContainer)
  - `conSearchBarRequests` (GroupContainer)
    - `txtSearchRequests` (TextInput)
    - `iconRefreshRequests` (Icon)
  - `lblResultCountRequests` (Label)
  - `galRequests` (Gallery)
    - `conGalleryRowRequests` (GroupContainer)
      - `conCardRequests` (GroupContainer)
        - `conCardLeftRequests` (GroupContainer)
          - `lblCardRefRequests` (Label)
          - `lblCardExternalRefRequests` (Label)
          - `conCardWbsRowRequests` (GroupContainer)
            - `lblCardWbsRequests` (Label)
          - `conCardProjectRowRequests` (GroupContainer)
            - `lblCardProjectNumberRequests` (Label)
            - `lblCardModifiedRequests` (Label)
        - `conCardRightRequests` (GroupContainer)
          - `conStatusBadgeRequests` (GroupContainer)
            - `lblStatusBadgeRequests` (Label)
          - `conCardSectionHeadRequests` (GroupContainer)
            - `lblCardSectionHeadRequests` (Label)
          - `conCardBranchHeadRequests` (GroupContainer)
            - `lblCardBranchHeadRequests` (Label)
      - `btnCardTapRequests` (Button)
- `conHeaderRequests` (GroupContainer)
  - `btnBackRequests` (Button)
  - `btnNewRequest` (Button)
  - `lblTitleRequests` (Label)

</details>

### `scrRequestEdit` (99 controls)
<details><summary>Full control tree</summary>

- `rectHeaderDividerEdit` (Rectangle)
- `conBodyEdit` (GroupContainer)
  - `conLeftScrollEdit` (GroupContainer)
    - `conCardApprovalChain` (GroupContainer)
      - `conCardHeaderApproval` (GroupContainer)
        - `iconApprovalChain` (Icon)
        - `lblCardTitleApproval` (Label)
      - `conFieldSectionHead` (GroupContainer)
        - `lblSectionHead` (Label)
        - `cmbSectionHead` (ComboBox)
        - `lblSectionHeadCaption` (Label)
      - `conFieldBranchHead` (GroupContainer)
        - `lblBranchHead` (Label)
        - `cmbBranchHead` (ComboBox)
        - `lblBranchHeadCaption` (Label)
      - `conFieldRecipient` (GroupContainer)
        - `lblRecipient` (Label)
        - `cmbRecipient` (ComboBox)
        - `lblRecipientCaption` (Label)
    - `conCardProjectDetails` (GroupContainer)
      - `conCardHeaderProject` (GroupContainer)
        - `iconProjectDetails` (Icon)
        - `lblCardTitleProject` (Label)
      - `conFieldExternalRef` (GroupContainer)
        - `lblExternalRef` (Label)
        - `txtExternalRef` (TextInput)
        - `lblExternalRefCaption` (Label)
      - `conRowProjectScada` (GroupContainer)
        - `conFieldProjectNumber` (GroupContainer)
          - `lblProjectNumber` (Label)
          - `conProjectNumberInput` (GroupContainer)
            - `drpProjectDesignation` (DropDown)
            - `txtProjectNumber` (TextInput)
          - `lblProjectNumberCaption` (Label)
        - `conFieldScadaCode` (GroupContainer)
          - `lblScadaCode` (Label)
          - `txtScadaCode` (TextInput)
      - `conRowRegionWBS` (GroupContainer)
        - `conFieldRegion` (GroupContainer)
          - `lblRegion` (Label)
          - `drpRegion` (DropDown)
        - `conFieldWBS` (GroupContainer)
          - `lblWBS` (Label)
          - `txtWBS` (TextInput)
          - `lblWBSCaption` (Label)
      - `conFieldRemarks` (GroupContainer)
        - `lblRemarks` (Label)
        - `txtRemarks` (TextInput)
        - `lblRemarksCaption` (Label)
    - `conCardGeneralInfo` (GroupContainer)
      - `conCardHeaderGeneral` (GroupContainer)
        - `iconGeneralInfo` (Icon)
        - `lblCardTitleGeneral` (Label)
      - `conFieldInternalRef` (GroupContainer)
        - `lblInternalRef` (Label)
        - `txtInternalRef` (TextInput)
        - `lblInternalRefCaption` (Label)
      - `conFieldDocType` (GroupContainer)
        - `lblDocType` (Label)
        - `drpDocumentType` (DropDown)
        - `lblDocumentTypeCaption` (Label)
      - `conFieldApparatusType` (GroupContainer)
        - `lblApparatusType` (Label)
        - `drpApparatusType` (DropDown)
  - `conRightStickyEdit` (GroupContainer)
    - `conCardDocuments` (GroupContainer)
      - `conCardHeaderDocuments` (GroupContainer)
        - `iconDocuments` (Icon)
        - `lblCardTitleDocuments` (Label)
      - `conChipOHC` (GroupContainer)
        - `iconOHC` (Icon)
        - `lblOHCName` (Label)
        - `lblOHCLink` (Label)
      - `rectDividerDocuments` (Rectangle)
      - `conChipCHC` (GroupContainer)
        - `iconCHC` (Icon)
        - `lblCHCName` (Label)
        - `conCHCActions` (GroupContainer)
          - `lblCHCLink` (Label)
          - `attCHC` (Attachments)
    - `conCardReviewHistoryEdit` (GroupContainer)
      - `conCardHeaderHistoryEdit` (GroupContainer)
        - `iconHistoryEdit` (Icon)
        - `lblCardTitleHistoryEdit` (Label)
      - `lblHistoryEmptyEdit` (Label)
      - `galReviewHistoryEdit` (Gallery)
        - `conHistoryRowEdit` (GroupContainer)
          - `conHistoryMarkerEdit` (GroupContainer)
            - `circHistoryDotEdit` (Circle)
            - `rectHistoryLineEdit` (Rectangle)
          - `conHistoryTextEdit` (GroupContainer)
            - `lblHistorySummaryEdit` (Label)
            - `lblHistoryDateEdit` (Label)
            - `lblHistoryCommentEdit` (Label)
- `conHeaderEdit` (GroupContainer)
  - `btnBackEdit` (Button)
  - `conHeaderActionsEdit` (GroupContainer)
    - `btnSaveDraft` (Button)
    - `btnSubmit` (Button)

</details>

### `scrApprovals` (28 controls)
<details><summary>Full control tree</summary>

- `conBodyApprovals` (GroupContainer)
  - `conSearchBarApprovals` (GroupContainer)
    - `txtSearchApprovals` (TextInput)
    - `iconRefreshApprovals` (Icon)
  - `lblResultCountApprovals` (Label)
  - `galApprovals` (Gallery)
    - `conGalleryRowApprovals` (GroupContainer)
      - `conCardApprovals` (GroupContainer)
        - `conCardLeftApprovals` (GroupContainer)
          - `lblCardRefApprovals` (Label)
          - `lblCardDocTypeApprovals` (Label)
          - `conCardWbsRowApprovals` (GroupContainer)
            - `lblCardWbsApprovals` (Label)
          - `conCardProjectRowApprovals` (GroupContainer)
            - `lblCardProjectNumberApprovals` (Label)
            - `lblCardModifiedApprovals` (Label)
        - `conCardRightApprovals` (GroupContainer)
          - `conStatusBadgeApprovals` (GroupContainer)
            - `lblStatusBadgeApprovals` (Label)
          - `conCardSectionHeadApprovals` (GroupContainer)
            - `lblCardSectionHeadApprovals` (Label)
          - `conCardBranchHeadApprovals` (GroupContainer)
            - `lblCardBranchHeadApprovals` (Label)
      - `btnCardTapApprovals` (Button)
- `conHeaderApprovals` (GroupContainer)
  - `btnBackApprovals` (Button)
  - `lblTitleApprovals` (Label)
- `lblDebugApprovals` (Label)

</details>

### `scrSectionHead` (104 controls)
<details><summary>Full control tree</summary>

- `rectHeaderDividerSH` (Rectangle)
- `conBodySH` (GroupContainer)
  - `conLeftScrollSH` (GroupContainer)
    - `lblNoticeSH` (Label)
    - `conCardReferenceSH` (GroupContainer)
      - `conCardHeaderReferenceSH` (GroupContainer)
        - `iconReferenceSH` (Icon)
        - `lblCardTitleReferenceSH` (Label)
      - `conFieldInternalRefSH` (GroupContainer)
        - `lblInternalRefSH` (Label)
        - `lblInternalRefValueSH` (Label)
      - `conFieldExternalRefSH` (GroupContainer)
        - `lblExternalRefSH` (Label)
        - `lblExternalRefValueSH` (Label)
      - `conFieldStatusSH` (GroupContainer)
        - `lblStatusSH` (Label)
        - `lblStatusValueSH` (Label)
      - `conFieldDocTypeSH` (GroupContainer)
        - `lblDocTypeSH` (Label)
        - `lblDocTypeValueSH` (Label)
      - `conFieldRequestedBySH` (GroupContainer)
        - `lblRequestedBySH` (Label)
        - `lblRequestedByValueSH` (Label)
      - `conFieldModifiedSH` (GroupContainer)
        - `lblModifiedSH` (Label)
        - `lblModifiedValueSH` (Label)
    - `conCardProjectSH` (GroupContainer)
      - `conCardHeaderProjectSH` (GroupContainer)
        - `iconProjectSH` (Icon)
        - `lblCardTitleProjectSH` (Label)
      - `conFieldProjectNumberSH` (GroupContainer)
        - `lblProjectNumberSH` (Label)
        - `lblProjectNumberValueSH` (Label)
      - `conFieldScadaCodeSH` (GroupContainer)
        - `lblScadaCodeSH` (Label)
        - `lblScadaCodeValueSH` (Label)
      - `conFieldRegionSH` (GroupContainer)
        - `lblRegionSH` (Label)
        - `lblRegionValueSH` (Label)
      - `conFieldWBSSH` (GroupContainer)
        - `lblWBSSH` (Label)
        - `lblWBSValueSH` (Label)
      - `conFieldApparatusTypeSH` (GroupContainer)
        - `lblApparatusTypeSH` (Label)
        - `lblApparatusTypeValueSH` (Label)
      - `conFieldRemarksSH` (GroupContainer)
        - `lblRemarksSH` (Label)
        - `lblRemarksValueSH` (Label)
    - `conCardSignatoriesSH` (GroupContainer)
      - `conCardHeaderSignatoriesSH` (GroupContainer)
        - `iconSignatoriesSH` (Icon)
        - `lblCardTitleSignatoriesSH` (Label)
      - `conFieldSectionHeadSH` (GroupContainer)
        - `lblSectionHeadSH` (Label)
        - `lblSectionHeadValueSH` (Label)
      - `conFieldBranchHeadSH` (GroupContainer)
        - `lblBranchHeadSH` (Label)
        - `lblBranchHeadValueSH` (Label)
      - `conFieldRecipientSH` (GroupContainer)
        - `lblRecipientSH` (Label)
        - `lblRecipientValueSH` (Label)
  - `conRightStickySH` (GroupContainer)
    - `conCardDocumentsSH` (GroupContainer)
      - `conCardHeaderDocumentsSH` (GroupContainer)
        - `iconDocumentsSH` (Icon)
        - `lblCardTitleDocumentsSH` (Label)
      - `conChipOHCSH` (GroupContainer)
        - `iconOHCSH` (Icon)
        - `lblOHCNameSH` (Label)
        - `lblOHCLinkSH` (Label)
      - `rectDividerDocumentsSH` (Rectangle)
      - `conChipCHCSH` (GroupContainer)
        - `iconCHCSH` (Icon)
        - `lblCHCNameSH` (Label)
        - `lblCHCLinkSH` (Label)
    - `conCardReviewHistorySH` (GroupContainer)
      - `conCardHeaderHistorySH` (GroupContainer)
        - `iconHistorySH` (Icon)
        - `lblCardTitleHistorySH` (Label)
      - `lblHistoryEmptySH` (Label)
      - `galReviewHistorySH` (Gallery)
        - `conHistoryRowSH` (GroupContainer)
          - `conHistoryMarkerSH` (GroupContainer)
            - `circHistoryDotSH` (Circle)
            - `rectHistoryLineSH` (Rectangle)
          - `conHistoryTextSH` (GroupContainer)
            - `lblHistorySummarySH` (Label)
            - `lblHistoryDateSH` (Label)
            - `lblHistoryCommentSH` (Label)
- `conHeaderSH` (GroupContainer)
  - `btnBackSH` (Button)
  - `lblTitleSH` (Label)
  - `conHeaderActionsSH` (GroupContainer)
    - `btnRejectSH` (Button)
    - `btnApproveSH` (Button)
- `conRejectOverlaySH` (GroupContainer)
  - `rectRejectBackdropSH` (Rectangle)
  - `conRejectDialogSH` (GroupContainer)
    - `lblRejectTitleSH` (Label)
    - `lblRejectHintSH` (Label)
    - `txtRejectCommentSH` (TextInput)
    - `conRejectButtonsSH` (GroupContainer)
      - `btnRejectCancelSH` (Button)
      - `btnRejectConfirmSH` (Button)

</details>

### `scrBranchHead` (104 controls)
<details><summary>Full control tree</summary>

- `rectHeaderDividerBH` (Rectangle)
- `conBodyBH` (GroupContainer)
  - `conLeftScrollBH` (GroupContainer)
    - `lblNoticeBH` (Label)
    - `conCardReferenceBH` (GroupContainer)
      - `conCardHeaderReferenceBH` (GroupContainer)
        - `iconReferenceBH` (Icon)
        - `lblCardTitleReferenceBH` (Label)
      - `conFieldInternalRefBH` (GroupContainer)
        - `lblInternalRefBH` (Label)
        - `lblInternalRefValueBH` (Label)
      - `conFieldExternalRefBH` (GroupContainer)
        - `lblExternalRefBH` (Label)
        - `lblExternalRefValueBH` (Label)
      - `conFieldStatusBH` (GroupContainer)
        - `lblStatusBH` (Label)
        - `lblStatusValueBH` (Label)
      - `conFieldDocTypeBH` (GroupContainer)
        - `lblDocTypeBH` (Label)
        - `lblDocTypeValueBH` (Label)
      - `conFieldRequestedByBH` (GroupContainer)
        - `lblRequestedByBH` (Label)
        - `lblRequestedByValueBH` (Label)
      - `conFieldModifiedBH` (GroupContainer)
        - `lblModifiedBH` (Label)
        - `lblModifiedValueBH` (Label)
    - `conCardProjectBH` (GroupContainer)
      - `conCardHeaderProjectBH` (GroupContainer)
        - `iconProjectBH` (Icon)
        - `lblCardTitleProjectBH` (Label)
      - `conFieldProjectNumberBH` (GroupContainer)
        - `lblProjectNumberBH` (Label)
        - `lblProjectNumberValueBH` (Label)
      - `conFieldScadaCodeBH` (GroupContainer)
        - `lblScadaCodeBH` (Label)
        - `lblScadaCodeValueBH` (Label)
      - `conFieldRegionBH` (GroupContainer)
        - `lblRegionBH` (Label)
        - `lblRegionValueBH` (Label)
      - `conFieldWBSBH` (GroupContainer)
        - `lblWBSBH` (Label)
        - `lblWBSValueBH` (Label)
      - `conFieldApparatusTypeBH` (GroupContainer)
        - `lblApparatusTypeBH` (Label)
        - `lblApparatusTypeValueBH` (Label)
      - `conFieldRemarksBH` (GroupContainer)
        - `lblRemarksBH` (Label)
        - `lblRemarksValueBH` (Label)
    - `conCardSignatoriesBH` (GroupContainer)
      - `conCardHeaderSignatoriesBH` (GroupContainer)
        - `iconSignatoriesBH` (Icon)
        - `lblCardTitleSignatoriesBH` (Label)
      - `conFieldSectionHeadBH` (GroupContainer)
        - `lblSectionHeadBH` (Label)
        - `lblSectionHeadValueBH` (Label)
      - `conFieldBranchHeadBH` (GroupContainer)
        - `lblBranchHeadBH` (Label)
        - `lblBranchHeadValueBH` (Label)
      - `conFieldRecipientBH` (GroupContainer)
        - `lblRecipientBH` (Label)
        - `lblRecipientValueBH` (Label)
  - `conRightStickyBH` (GroupContainer)
    - `conCardDocumentsBH` (GroupContainer)
      - `conCardHeaderDocumentsBH` (GroupContainer)
        - `iconDocumentsBH` (Icon)
        - `lblCardTitleDocumentsBH` (Label)
      - `conChipOHCBH` (GroupContainer)
        - `iconOHCBH` (Icon)
        - `lblOHCNameBH` (Label)
        - `lblOHCLinkBH` (Label)
      - `rectDividerDocumentsBH` (Rectangle)
      - `conChipCHCBH` (GroupContainer)
        - `iconCHCBH` (Icon)
        - `lblCHCNameBH` (Label)
        - `lblCHCLinkBH` (Label)
    - `conCardReviewHistoryBH` (GroupContainer)
      - `conCardHeaderHistoryBH` (GroupContainer)
        - `iconHistoryBH` (Icon)
        - `lblCardTitleHistoryBH` (Label)
      - `lblHistoryEmptyBH` (Label)
      - `galReviewHistoryBH` (Gallery)
        - `conHistoryRowBH` (GroupContainer)
          - `conHistoryMarkerBH` (GroupContainer)
            - `circHistoryDotBH` (Circle)
            - `rectHistoryLineBH` (Rectangle)
          - `conHistoryTextBH` (GroupContainer)
            - `lblHistorySummaryBH` (Label)
            - `lblHistoryDateBH` (Label)
            - `lblHistoryCommentBH` (Label)
- `conHeaderBH` (GroupContainer)
  - `btnBackBH` (Button)
  - `lblTitleBH` (Label)
  - `conHeaderActionsBH` (GroupContainer)
    - `btnRejectBH` (Button)
    - `btnApproveBH` (Button)
- `conRejectOverlayBH` (GroupContainer)
  - `rectRejectBackdropBH` (Rectangle)
  - `conRejectDialogBH` (GroupContainer)
    - `lblRejectTitleBH` (Label)
    - `lblRejectHintBH` (Label)
    - `txtRejectCommentBH` (TextInput)
    - `conRejectButtonsBH` (GroupContainer)
      - `btnRejectCancelBH` (Button)
      - `btnRejectConfirmBH` (Button)

</details>

## Rename map (apply in Power Apps Studio)

The source files have been renamed. Rename the same controls in the live app in Studio, otherwise pasted code won't line up. Studio updates formula references for you when you rename through the Tree view.

| Old name | New name |
|---|---|
| `scrLanding2` | `scrLanding` |
| `scrRequestor` | `scrRequests` |
| `scrApprover` | `scrApprovals` |
| `scrNewRequest2` | `scrRequestEdit` |
| `conCardPendingApprovals` | `conCardMyApprovals` |
| `lblPendingApprovalsTitle` | `lblMyApprovalsTitle` |
| `lblPendingApprovalsDesc` | `lblMyApprovalsDesc` |
| `lblWelcome_1` | `lblWelcome` |
| `Label3_4` | `lblDebugLanding` |
| `conBodyRequestor` | `conBodyRequests` |
| `conSearchBar` | `conSearchBarRequests` |
| `txtRequestorSearch` | `txtSearchRequests` |
| `Icon1` | `iconRefreshRequests` |
| `lblResultCount` | `lblResultCountRequests` |
| `galRequestorRequests` | `galRequests` |
| `ContainerRequestor` | `conGalleryRowRequests` |
| `conGalleryCard` | `conCardRequests` |
| `conCardLeft` | `conCardLeftRequests` |
| `lblCardRRef` | `lblCardRefRequests` |
| `lblCardRDocType` | `lblCardExternalRefRequests` |
| `conRProjectInfo_1` | `conCardWbsRowRequests` |
| `lblCardRWBS` | `lblCardWbsRequests` |
| `conRProjectInfo` | `conCardProjectRowRequests` |
| `lblCardRProjnum` | `lblCardProjectNumberRequests` |
| `lblCardRLastmod` | `lblCardModifiedRequests` |
| `conCardRight` | `conCardRightRequests` |
| `conStatusBadge_1` | `conStatusBadgeRequests` |
| `lblStatusBadge_1` | `lblStatusBadgeRequests` |
| `conRSigner1` | `conCardSectionHeadRequests` |
| `lblCardRSigner1` | `lblCardSectionHeadRequests` |
| `conRSigner2` | `conCardBranchHeadRequests` |
| `lblCardRSigner2` | `lblCardBranchHeadRequests` |
| `btnRCardTap` | `btnCardTapRequests` |
| `conHeaderRequestor` | `conHeaderRequests` |
| `btnRBackToLanding` | `btnBackRequests` |
| `btnRNewRequest` | `btnNewRequest` |
| `lblRRequestorTitle` | `lblTitleRequests` |
| `conBodyApprover` | `conBodyApprovals` |
| `conSearchBarApprover` | `conSearchBarApprovals` |
| `txtApproverSearch` | `txtSearchApprovals` |
| `Icon2` | `iconRefreshApprovals` |
| `lblResultCountApprover` | `lblResultCountApprovals` |
| `galPendingApprovals` | `galApprovals` |
| `ContainerApprover` | `conGalleryRowApprovals` |
| `conAGalleryCard` | `conCardApprovals` |
| `conACardLeft` | `conCardLeftApprovals` |
| `lblCardARef` | `lblCardRefApprovals` |
| `lblCardADocType` | `lblCardDocTypeApprovals` |
| `conAProjectInfo` | `conCardWbsRowApprovals` |
| `lblCardAWBS` | `lblCardWbsApprovals` |
| `conAProjectInfo2` | `conCardProjectRowApprovals` |
| `lblCardAProjnum` | `lblCardProjectNumberApprovals` |
| `lblCardALastmod` | `lblCardModifiedApprovals` |
| `conACardRight` | `conCardRightApprovals` |
| `conAStatusBadge` | `conStatusBadgeApprovals` |
| `lblAStatusBadge` | `lblStatusBadgeApprovals` |
| `conASigner1` | `conCardSectionHeadApprovals` |
| `lblCardASigner1` | `lblCardSectionHeadApprovals` |
| `conASigner2` | `conCardBranchHeadApprovals` |
| `lblCardASigner2` | `lblCardBranchHeadApprovals` |
| `btnACardTap` | `btnCardTapApprovals` |
| `conHeaderApprover` | `conHeaderApprovals` |
| `btnABackToLanding` | `btnBackApprovals` |
| `lblApproverTitle` | `lblTitleApprovals` |
| `Label3_6` | `lblDebugApprovals` |
| `Rectangle1` | `rectHeaderDividerEdit` |
| `conBody` | `conBodyEdit` |
| `conLeftScroll` | `conLeftScrollEdit` |
| `conRightSticky` | `conRightStickyEdit` |
| `cardApprovalChain` | `conCardApprovalChain` |
| `cardProjectDetails` | `conCardProjectDetails` |
| `cardGeneralInfo` | `conCardGeneralInfo` |
| `cardDocuments` | `conCardDocuments` |
| `cardReviewHistory` | `conCardReviewHistoryEdit` |
| `ComboBox1_3` | `cmbSectionHead` |
| `ComboBox1_4` | `cmbBranchHead` |
| `ComboBox1_5` | `cmbRecipient` |
| `Container1` | `conCHCActions` |
| `conHeader_1` | `conHeaderEdit` |
| `btnBack` | `btnBackEdit` |
| `conHeaderActions_1` | `conHeaderActionsEdit` |
| `btnSaveDraft_1` | `btnSaveDraft` |
| `btnSubmit_1` | `btnSubmit` |
| `conTimelineDot` | `conHistoryMarkerEdit` |
| `rectDot` | `circHistoryDotEdit` |
| `rectLine` | `rectHistoryLineEdit` |
| `conCardHeaderHistory` | `conCardHeaderHistoryEdit` |
| `iconHistory` | `iconHistoryEdit` |
| `lblCardTitleHistory` | `lblCardTitleHistoryEdit` |
| `lblHistoryEmpty` | `lblHistoryEmptyEdit` |
| `galReviewHistory` | `galReviewHistoryEdit` |
| `conTimelineRow` | `conHistoryRowEdit` |
| `conTimelineText` | `conHistoryTextEdit` |
| `lblActionSummary` | `lblHistorySummaryEdit` |
| `lblActionDate` | `lblHistoryDateEdit` |
| `lblActionComment` | `lblHistoryCommentEdit` |
| `btnApprove_1` (on the edit screen) | Removed. Approval now lives on `scrSectionHead` / `scrBranchHead`. |

The edit screen's Review History card was rebuilt, not just renamed. Delete the old card in Studio and paste `conCardReviewHistoryEdit` from `scrRequestEdit.xml` in its place.
