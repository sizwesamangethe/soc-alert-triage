
# SOC Alert Classification

## True Positive (TP)

An alert correctly identifies suspicious
or malicious activity.

Example:
A confirmed unauthorised login attempt
identified through supporting evidence.

## False Positive (FP)

An alert identifies activity as suspicious
when investigation establishes that it
was legitimate or expected.

Example:
An approved administrator login incorrectly
flagged as suspicious.

## Benign Positive (BP)

An alert identifies real activity that
matches a detection rule, but the activity
is legitimate and authorised.

Example:
An approved administrator performs a
security-related action that triggers
a detection rule.

## Undetermined

There is insufficient evidence to make
a reliable classification.

Example:
Multiple failed login attempts with
no additional account or network context.

## Important

Never classify an alert as a True Positive
or False Positive without sufficient evidence.

Document what you know, what you do not know,
and what additional investigation is required.
