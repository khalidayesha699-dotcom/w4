# Security Audit: Raw Data Landing Zone

## High-Level Context
[Write 1-2 sentences about what this system does]

## Vulnerabilities Identified

### Vulnerability 1: Public Access
**Location:** [Public access container (raw-insecure)]
**Risk:** [Anyone can access with the URL]
**Severity:** [High]

### Vulnerability 2: Hardcoded SAS Token
**Location:** Script contains hardcoded SAS token
**Risk:** God Mode, board permissions, expires :2099, token can't be rotated without updating all script
**Severity:** High

### Vulnerability 3: Weak TLS
**Location:** Downstream consumer
**Risk:** Susceptible to attack
**Severity:** High

## Recommendations
[What should be done to fix these issues]
