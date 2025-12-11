Data Quality
Some property records arrive incomplete, which can impact the accuracy of analyses.
Mitigation: Use sensible defaults, strengthen validation, and clearly document assumptions.
Status: Monitoring.

Environment Drift
Differences in Python/venv versions continue to cause setup and installation issues.
Mitigation: Rebuild environments, and add environment checks.
Status: Complete

External Dependencies
APIs such as RentCast and Gemini occasionally experience outages that affect core features.
Mitigation: Implement fallbacks, retry logic, and feature flags.
Status: Monitoring

Auth & Security
A few actions  may still occur without full authentication.
Mitigation: Enforce only user-specific actions.
Status: Complete.

UX Consistency
Readability varies between light and dark mode in certain areas.
Mitigation: Standardize theme tokens and apply updated dark-mode variants.
Status: Complete.

Performance
Large property lists slow down when relying on client-side filtering.
Mitigation: Add pagination, move filters server-side, and apply debouncing.
Status: Acceptable