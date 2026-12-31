
# Alert SOC-001: Multiple Failed Logins

## 1. Alert Information

Alert ID: SOC-001

Alert Name: Multiple Failed Logins

Category: Authentication

Username: admin

Source IP: 198.51.100.23

Target Host: SRV-01

## 2. Alert Description

Multiple failed authentication attempts
were recorded against the admin account.

## 3. Investigation

The alert indicates repeated unsuccessful
authentication attempts against a potentially
privileged account.

The activity could indicate password guessing
or a legitimate authentication problem.

## 4. Evidence

- Multiple failed authentication attempts.
- The same account was targeted.
- The same source IP was involved.

Additional authentication records should be
reviewed to establish whether a successful
login occurred afterwards.

## 5. Classification

Status: Suspicious - Requires Investigation

Severity: Medium

Verdict: Undetermined

## 6. Recommended Actions

1. Review related authentication logs.
2. Verify the source IP.
3. Check whether the account owner recognises
   the activity.
4. Investigate subsequent successful logins.
5. Escalate if unauthorised access is suspected.

## 7. Conclusion

Repeated failed authentication attempts
against an administrative account warrant
further investigation.

The available evidence does not independently
confirm a brute-force attack.
