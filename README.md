# Task03_Triage_Simulated_Incident
# Task 03: Triage Simulated Incident (synthetic data)

**Cyber Security Analyst (Intern):** Olusegun Olamilekan Olaniyan

## Tools
Google Sheets

## Steps
1. Copied my Task 02 working sheet to a new Triage tab.
2. Added severity_pts, event_pts, score and priority columns.
3. Built a pivot table of alerts by priority and a score total by asset.
4. Wrote triage notes with evidence, uncertainty and next steps.
5. Ran three tests (normal, missing input, invalid value).

## Scoring rule
- Severity: low = 1, medium = 2, high = 3
- Event: health_check = 0, policy_denied = 1, login_failed = 2
- Score = severity points + event points
- Priority: 5 or more = P1, 3 to 4 = P2, below 3 = P3
- Missing or invalid values show UNSCORED. They are not replaced.

## Results
- P1: 2 alerts (ALERT-0014, ALERT-0016)
- P2: 10 alerts
- P3: 12 alerts

## Challenges and resolutions
- The severity_pts formula was not filled down, so every row showed 2. I refilled it from J2.
- The pivot table did not show the priority field. I removed the empty columns and set the range to include it.

## Assumptions
UTC times. The scoring weights are my own choice. All data is synthetic.

## Limitations
No source IP, user or baseline of normal activity, so I can't tell attacks from mistakes. Several high-severity health checks are unexplained. Priorities are indicative only and don't confirm an incident.
