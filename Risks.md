Data Quality
Some property records arrive incomplete, which can impact the accuracy of analyses.
Mitigation: Use sensible defaults, strengthen validation, and clearly document assumptions.
Status: Monitoring.

Environment Drift
Differences in Python/venv versions continue to cause setup and installation issues.
Mitigation: Pin Python (3.11–3.12), rebuild environments, and add CI environment checks.
Status: Action needed.

External Dependencies
APIs such as RentCast and Firebase occasionally experience outages that affect core features.
Mitigation: Implement fallbacks, retry logic, and feature flags.
Status: In progress.

Auth & Security
A few actions (e.g., favoriting) may still occur without full authentication.
Mitigation: Enforce login-first routing and server-side validation.
Status: Mostly resolved.

UX Consistency
Readability varies between light and dark mode in certain areas.
Mitigation: Standardize theme tokens and apply updated dark-mode variants.
Status: Complete.

Performance
Large property lists slow down when relying on client-side filtering.
Mitigation: Add pagination, move filters server-side, and apply debouncing.
Status: Partially complete.

PDF Fidelity
Browser-based printing isn’t fully consistent across devices.
Mitigation: Improve print-optimized styles; evaluate server-generated PDFs long-term.
Status: Acceptable.