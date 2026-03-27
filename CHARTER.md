Project Charter: Level Up CSU
Project: Level Up Student Engagement Platform

Version: 1.0 (Week 1 Milestone)

Created by: Dorian Gibson

1. Problem Statement
Students at CSU often find it difficult to maintain a consistent fitness routine due to a lack of visible progress and community motivation. The University Recreation Center currently lacks an automated, engaging way to track student participation and provide tangible incentives for healthy habits.

2. Project Goal
To develop a gamified application and kiosk system that automates activity tracking at the CSU Recreation Center. By rewarding students with points for gym visits, "Level Up" aims to increase facility usage and foster a culture of wellness through leaderboard competition and rewards.

3. Key Users
CSU Students, Rec Center Staff, and System Admins,

4. Success Metrics
User Adoption: 100+ unique student registrations within the first 30 days of launch.

System Reliability: 99.9% uptime for the QR scanning API to ensure students never miss points.

Incentive Flow: Successful processing of at least 50 reward "claims" (e.g., shirts or guest passes) during the pilot phase.

5. Scope & Constraints
In-Scope:

User Authentication (CSU ID Integration).

QR Code scanning logic (Check-in/Check-out).

Point-based Gamification (Leaderboards & Challenges).

Basic Rewards Marketplace.

Out-of-Scope:

Integration with external wearables (Apple Watch, Fitbit).

Financial transactions (No real money; points only).

Social media "News Feed" functionality.

6. Technical Stack (Initial)
Frontend: Mobile-responsive Web App (React/HTML5).

Backend: Node.js or Python API hosted on AWS EC2.

Database: PostgreSQL or AWS RDS for user and point tracking.

CI/CD: GitHub Actions for automated testing and "Green" main branch maintenance.

Deliverable Checklist:   
[x] GitHub Repository Created: Initialized with README and License.

[x] Branch Protection Enabled: main branch locked to require Pull Requests.

[x] Issue Board Initialized: Kanban board created 

[x] Project Charter Uploaded: This document (CHARTER.md) is merged into the main branch.

[x] README Skeleton: Basic project overview and tech stack documented.
