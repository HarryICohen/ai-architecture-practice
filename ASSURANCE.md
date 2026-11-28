# Design-to-implementation assurance — draft v0.1

Use for proposed changes and existing solutions. The purpose is credible traceability, not automatic certification.

## Establish evidence scope
Identify decision stage, document version, solution baseline, proposed change, exact repository commit(s), configuration and deployment environment. Determine which sources are accessible and which are authoritative for each claim. For pre-implementation designs, distinguish planned controls and acceptance criteria from implemented controls.

## Review both directions
Extract material design claims (interfaces, data paths, authentication/authorization, encryption, network controls, secrets, dependencies, resilience, migrations, operational ownership). Compare them with code, infrastructure as code, configuration, deployment manifests, CI/test results and runtime evidence where authorized. Also identify material implementation behavior not described in the design. Check affected components and boundaries, not only changed files.

For each claim record: document section; expected behavior; source ref/path/line or evidence ID; observed behavior; status; impact; recommended correction; closure evidence.

Statuses: corroborated within evidence scope; contradicted; partially corroborated; not yet implemented (planned); not verifiable; not applicable (with rationale). Do not turn inaccessible sources into failures or planned work into implemented controls.

## Deterministic first
Use existing schema validation, configuration checks, dependency and secret scanning, SAST, IaC policy checks, API contract tests, CI status and targeted tests when appropriate. Verify exact commit, tool scope and result; distinguish static configuration from effective runtime behavior. Do not execute untrusted code, modify repositories or call external services without authorization.

## Security and approval
Map relevant internal security patterns to concrete control objectives and evidence. Identify threat scenarios and compensating controls, residual risks and owners. Highlight contradictions and unsubstantiated security claims before submission. Preserve internal approval and exception processes; never manufacture evidence or quietly change a document to disguise a defect.

Return prioritized findings, a traceability table, precise proposed edits, implementation corrections where necessary and evidence required for closure. Keep all results inside the authorized workspace.
