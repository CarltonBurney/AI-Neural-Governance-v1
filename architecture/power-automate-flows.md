# Power Automate Flow Designs — AI Neural Governance v1.0

Three core flows that wire the governance framework into Microsoft 365 operations.

---

## Flow 1 — I_Wish_Method Request Processor

**Trigger:** HTTP request from Copilot Studio agent (when user submits a request)

**Purpose:** Intake every user request, classify it, route it to the correct handler, and log the action.

```
[HTTP Trigger — request received from Copilot Studio]
        ↓
[Initialize variables]
  - RequestText
  - UserId
  - SessionId
  - ClassificationType = "unclassified"
        ↓
[Condition — does request contain governance change keywords?]
  YES →  Set ClassificationType = "governance_change"
         → Trigger Flow 2 (Approval Gate)
         → Return: "This request requires approval. You will be notified."
  NO  →  Continue to classification
        ↓
[Switch — classify request type]
  project           → Set routing = "project_agent"
  technical         → Set routing = "technical_agent"
  logical           → Set routing = "logical_agent"
  core              → Set routing = "core_agent"
  unclassified      → Set routing = "human_review"
        ↓
[Create Dataverse record — GovernanceRequests]
  RequestText, UserId, ClassificationType, RoutedTo, Timestamp
        ↓
[Create Dataverse record — AuditLog]
  Action = "Request classified and routed"
  ActionCategory = "Classification"
  ActorType = "AI"
        ↓
[Respond to Copilot Studio with routing result]
```

---

## Flow 2 — Governance Change Approval Gate

**Trigger:** Called by Flow 1 when ClassificationType = "governance_change"

**Purpose:** Pause execution, notify the approver, wait for a decision, log the outcome.

```
[Called by Flow 1]
        ↓
[Create Dataverse record — GovernanceApprovals]
  RequestId, ApprovalStatus = "Pending", RequestedAt = now()
        ↓
[Send Teams notification to approver]
  Message: "A governance change request requires your review."
  Include: RequestText, RequestId, Approve button, Reject button
        ↓
[Wait for response — timeout: 60 minutes]
        ↓
[Condition — what was the decision?]

  APPROVED →
    Update GovernanceApprovals: Decision = "Approved", DecidedAt = now()
    Create AuditLog entry: Action = "Governance change approved"
    Return to Flow 1: proceed with change
    Send confirmation to user via Teams

  REJECTED →
    Update GovernanceApprovals: Decision = "Rejected", DecidedAt = now()
    Create AuditLog entry: Action = "Governance change rejected"
    Return to Flow 1: block change
    Send rejection notice to user via Teams

  TIMEOUT →
    Update GovernanceApprovals: Decision = "Deferred"
    Create AuditLog entry: Action = "Governance approval timed out"
    Notify user: "Your request is pending approval."
    Send escalation to admin
```

---

## Flow 3 — Policy Change Deployment

**Trigger:** Approval record updated to "Approved" in Dataverse

**Purpose:** When a governance policy change is approved, deploy the new policy, version it, and notify stakeholders.

```
[Trigger — GovernanceApprovals record updated: Decision = "Approved"]
        ↓
[Get the associated GovernanceRequest record]
        ↓
[Get the current active PolicyConfiguration]
  Filter: IsActive = true
        ↓
[Update current PolicyConfiguration]
  IsActive = false
  LastModified = now()
        ↓
[Create new PolicyConfiguration record]
  PolicyJSON = [updated policy from approval record]
  IsActive = true
  PolicyVersion = [increment from previous]
  ApprovedBy = [approver from approval record]
  EffectiveDate = now()
        ↓
[Update Copilot Studio agent instructions]
  [Call Copilot Studio API or update SharePoint knowledge source]
        ↓
[Create AuditLog entry]
  Action = "Policy updated and deployed"
  ActionCategory = "PolicyChange"
  ActorType = "Human" (approver)
        ↓
[Send Teams notification to stakeholders]
  "Governance policy version [X] is now active."
  Include: what changed, who approved, effective date
        ↓
[End]
```

---

## Implementation Notes

**Copilot Studio connection:** Flow 1 is triggered via an HTTP action from within a Copilot Studio topic. The Copilot Studio topic passes the request text, user ID, and session ID as the HTTP body.

**Dataverse environment:** All flows use the same Dataverse environment as the GovernanceRequests, Approvals, PolicyConfigurations, and AuditLog tables.

**Teams notifications:** Adaptive Cards are used for the approval notification in Flow 2 to provide inline Approve/Reject buttons without leaving Teams.

**Error handling:** Each flow includes a parallel branch for error logging. If any step fails, an AuditLog entry is created with Outcome = "Failure" and the error details, and the admin is notified.

---

*AI Neural Governance v1.0 | Carlton J. Burney | Frontier Company*
