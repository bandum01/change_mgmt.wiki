%% 1. Change lifecycle (status flow)
stateDiagram-v2
    [*] --> DRAFT

    DRAFT --> SUBMITTED: "Submit for approval"

    SUBMITTED --> APPROVED: "All approvals = APPROVED"
    SUBMITTED --> FAILED: "Manual mark (optional/future)"

    APPROVED --> IN_PROGRESS: "Start implementation"
    IN_PROGRESS --> IMPLEMENTED: "Mark implemented"
    APPROVED --> IMPLEMENTED: "Mark implemented"

    IN_PROGRESS --> FAILED: "Mark failed / rolled back"
    APPROVED --> FAILED: "Mark failed / rolled back"

    APPROVED --> CANCELLED: "Cancel change (ADMIN)"

    IMPLEMENTED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]

%% 2. Change creation & submission
flowchart TD

A[User clicks 'New Change'] --> B[Fill change form\nTitle, Description, Category,\nRisk, Impact, Planned times,\nImplementer]
B -->|Save Draft| C[DRAFT change created]
C -->|Edit draft| B

C -->|Submit for approval| D[Create Approval tasks\nfrom category.effective_approvers()]
D -->|No approvers| E[Show error:\n"No approvers configured"]
D -->|Approvers exist| F[Set Change.status = SUBMITTED]

F --> G[Send emails:\nCreator, Approvers,\nImplementer (if set), Notifiers]
G --> H[Redirect to change detail]


