# Dataverse Schema — AI Neural Governance v1.0

This document defines the Dataverse table structure for storing governance data, audit logs, approval workflows, and policy configurations.

---

## Tables

### 1. GovernanceRequests
Stores every request processed by the AI system.

| Column | Type | Description |
|--------|------|-------------|
| RequestId | Autonumber (PK) | Unique request identifier |
| UserId | Lookup (User) | Who submitted the request |
| RequestText | Text (multiline) | The original request content |
| ClassificationType | Choice | project / technical / logical / core / governance_change |
| RoutedTo | Text | Which agent handled the request |
| RequiredApproval | Yes/No | Whether human approval was triggered |
| ApprovalStatus | Choice | Pending / Approved / Rejected / N/A |
| ResponseGenerated | Yes/No | Whether a response was produced |
| Timestamp | DateTime | When the request was submitted |
| SessionId | Text | Conversation session identifier |

---

### 2. GovernanceApprovals
Tracks human approval actions for governance_change requests.

| Column | Type | Description |
|--------|------|-------------|
| ApprovalId | Autonumber (PK) | Unique approval record |
| RequestId | Lookup (GovernanceRequests) | The request requiring approval |
| ApproverUserId | Lookup (User) | Who approved or rejected |
| Decision | Choice | Approved / Rejected / Deferred |
| DecisionNotes | Text (multiline) | Notes from the approver |
| RequestedAt | DateTime | When approval was requested |
| DecidedAt | DateTime | When the decision was made |
| ResponseTimeMinutes | Calculated | DecidedAt - RequestedAt |

---

### 3. PolicyConfigurations
Stores active governance policy rules.

| Column | Type | Description |
|--------|------|-------------|
| PolicyId | Autonumber (PK) | Unique policy identifier |
| PolicyName | Text | Human-readable policy name |
| PolicyVersion | Text | Version number (e.g., 1.0, 1.1) |
| PolicyJSON | Text (multiline) | Full policy JSON bundle |
| IsActive | Yes/No | Whether this policy is currently in use |
| CreatedBy | Lookup (User) | Who created this policy |
| ApprovedBy | Lookup (User) | Who approved this policy version |
| EffectiveDate | DateTime | When this policy went into effect |
| LastModified | DateTime | Last modification timestamp |

---

### 4. AuditLog
Immutable record of all system actions.

| Column | Type | Description |
|--------|------|-------------|
| LogId | Autonumber (PK) | Unique log entry |
| RequestId | Lookup (GovernanceRequests) | Associated request |
| Action | Text | What the system did |
| ActionCategory | Choice | Classification / Routing / Approval / PolicyChange / Error |
| ActorType | Choice | AI / Human |
| ActorId | Text | User ID or system identifier |
| AffectedResource | Text | What was acted on |
| Outcome | Choice | Success / Failure / Pending |
| Details | Text (multiline) | Full action details |
| Timestamp | DateTime | When the action occurred |

---

### 5. PersonaConfigurations
Stores AI persona settings (H.I.M. layer).

| Column | Type | Description |
|--------|------|-------------|
| PersonaId | Autonumber (PK) | Unique persona config |
| PersonaName | Text | H.I.M. or custom persona name |
| ContextType | Choice | technical / creative / client / governance |
| ToneSettings | Text (multiline) | JSON tone and style parameters |
| IsActive | Yes/No | Whether active |
| Version | Text | Configuration version |
| ApprovedBy | Lookup (User) | Required — persona changes need approval |

---

## Relationships

```
GovernanceRequests (1) ──── (many) GovernanceApprovals
GovernanceRequests (1) ──── (many) AuditLog
PolicyConfigurations (1) ── (many) GovernanceRequests
PersonaConfigurations (1) ─ (many) GovernanceRequests
```

---

## Security Model

| Role | GovernanceRequests | Approvals | PolicyConfig | AuditLog |
|------|--------------------|-----------|--------------|----------|
| AI System | Create, Read | Create | Read | Create |
| Standard User | Read (own) | None | Read | None |
| Approver | Read | Create, Update | Read | Read |
| Admin | Full | Full | Full | Read |
| Auditor | Read | Read | Read | Read |

AuditLog has no Update or Delete permissions for any role. It is append-only.

---

*AI Neural Governance v1.0 | Carlton J. Burney | Frontier Company*
