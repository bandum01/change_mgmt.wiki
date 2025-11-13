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



