## Enterprise Engineering Review

Complete every section below.
When a section is not applicable, explicitly state
"N/A" and provide a brief justification.

Respect the project constitution, approved specifications
and existing architectural decisions.

Do not introduce unapproved technologies, business rules
or architectural constraints.

### 1. Architecture and Design

- Identify affected components and responsibilities.
- Explain the proposed design and its rationale.
- Assess coupling, cohesion and dependency direction.
- Identify opportunities to reuse existing capabilities.
- Justify significant deviations from existing patterns.
- Apply SOLID, KISS and YAGNI principles.

### 2. Security and Data Protection

- Identify security-sensitive operations.
- Assess authentication and authorization requirements.
- Identify input validation and data exposure risks.
- Assess sensitive data handling and logging.
- Document applicable security controls and mitigations.

### 3. Impact and Backward Compatibility

| Component   | Change   | Risk   | Mitigation   |
| ----------- | -------- | ------ | ------------ |
| [Component] | [Change] | [Risk] | [Mitigation] |

Consider affected APIs, consumers, integrations,
existing business behavior and external contracts.

### 4. Data Integrity and Migration

- Identify affected data models and constraints.
- Assess transactional boundaries and concurrency risks.
- Describe required schema and data migrations.
- Assess compatibility with existing data.
- Document recovery or rollback considerations.

### 5. Testing Strategy

- Identify observable behaviors and acceptance criteria.
- Define relevant unit, integration and regression tests.
- Include negative scenarios and boundary conditions.
- Identify security and concurrency tests where applicable.
- Apply Red-Green-Refactor for behavior changes.
- Define reproducible verification procedures.

### 6. Operational Considerations

- Assess logging, monitoring and observability needs.
- Identify potential performance and resource impacts.
- Assess failure scenarios and recovery mechanisms.
- Document deployment and configuration impacts.
- Do not invent unapproved performance targets.

### 7. Decisions and Human Approval

| Decision   | Rationale   | Owner   | Status   | Reference   |
| ---------- | ----------- | ------- | -------- | ----------- |
| [Decision] | [Rationale] | [Owner] | [Status] | [Reference] |

Allowed statuses: APPROVED, PENDING, REJECTED.

- Preserve existing decision identifiers when available.
- Distinguish approved decisions from recommendations.
- Identify decisions requiring explicit human approval.
- Never infer approval from the absence of objections.
- Identify unresolved decisions that block implementation.

### 8. Verification and Completion Criteria

- Define the expected verification evidence.
- Identify applicable quality gates.
- Specify how regression risks will be evaluated.
- Document known limitations and remaining risks.
- Do not claim successful verification without evidence.
