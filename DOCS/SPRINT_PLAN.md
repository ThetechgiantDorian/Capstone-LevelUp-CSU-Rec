Sprint 1 Goal (Weeks 3–4)
Goal Statement: "Establish the 'Walking Skeleton' of the Level Up platform by completing User Authentication (CSU Login) and the core Kiosk Scanning API."

What success looks like:

A student can log in to a blank dashboard.

A "Check-in" scan successfully creates a new record in the database.

The GitHub "Green" build passes with at least 2 basic logic tests.

Top Risks & Mitigation
Every project has "Danger Zones." Identifying them early prevents failure.

Authentication Delay (High) We will use a simplified mock-login if the official CSU OAuth takes too long to approve our API access.
Database Connectivity (Medium) The backend lead will set up a local SQLite database first so the team can code while the AWS RDS is being configured.
Scope Creep	(Medium) We have labeled 13 stories as 'Should' or 'Could.' If we fall behind, we will strictly ignore those to finish the 12 'Must' story
Team Bottleneck	(Low)	We have cross-trained: two members know the backend logic so the project doesn't stop if one person is sick.
