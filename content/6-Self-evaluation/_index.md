---
title: "Self-Assessment"
date: 2026-11-28
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

I am participating in Workforce Bootcamp - First Cloud AI Journey at Amazon Web Services Vietnam Company Limited, in Class FCAJ - FPT - Season 4, during the internship period from 14 September to 14 December 2026. This assessment covers my work and experience as of 28 November 2026.

My initial goal was to explore work in the direction of a DevOps Engineer and understand how AWS supports application deployment and operations. In SEAL Hackathon Management System on AWS, I serve as Tech Lead and Full Stack Developer, combining technical contributions with coordination across frontend, backend and AI work.

### Contributions and Development

During preparation, I defined scope, created issues assigning proposal inputs and clarified dependencies between contributors. In Weeks 8–10, I prepared demo scenarios and data, reviewed frontend–backend flows, permissions and business states, discussed AI-assisted scoring presentation, rehearsed the demo and prepared architecture explanations. This helped me view the system through a complete usage flow rather than only separate code components. Details appear in [Week 8]({{< relref "1-Worklog/1.8-Week8" >}}), [Week 9]({{< relref "1-Worklog/1.9-Week9" >}}) and [Week 10]({{< relref "1-Worklog/1.10-Week10" >}}).

In Week 11, I contributed AWS v3 infrastructure templates, release scripts and workflows, OAuth/SES configuration, and changes to AI Assist, the demo, repository reading, email and security. I also integrated teammates' changes through GitHub. Integration work helped me understand that a Tech Lead's responsibilities include checking how components fit together and following shared outcomes, alongside individual implementation.

From 24 to 27 November, Nguyễn Lê Hữu Khánh and I jointly finalized the team's AWS architecture; the admins approved the diagram on 27 November 2026. A concrete lesson was to explain service choices through application requirements: RDS fits SEAL's relationships and constraints, while EC2 and the direction toward ECS need to be assessed through deployment and operations. This represents progress in my design reasoning; diagram approval and code integration still need to be distinguished from testing and operational results. These contributions are summarized in [Week 11]({{< relref "1-Worklog/1.11-Week11" >}}).

Alongside the project, I published two personal blogs about database bottlenecks behind an ALB and path-based routing. Blog 3 (Group blog), published by KT Trang, is recorded separately as a team contribution. Writing helped me analyze a scenario and explain a solution's limits. I also attended four events and have 12 recorded office sessions. These activities appear in [Blogs Posted]({{< relref "3-BlogsPosted" >}}), [Events Participated]({{< relref "4-EventParticipated" >}}) and the [Worklog]({{< relref "1-Worklog" >}}).

### Self-Assessment Table

The ratings below are my self-assessment, with comments on completed work and areas for further improvement.

| No. | Criterion | Comments and evidence | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | Professional knowledge & skills | I connected SEAL business requirements with AWS design, particularly the choice of RDS for relationships between events, rounds, tracks, roles and submissions. I still need deeper knowledge of operations, performance and verification of failure scenarios. | ☐ | ✅ | ☐ |
| 2 | Ability to learn | Most of the program required self-directed learning. I combined AWS study with project work and incorporated architecture feedback from the admins; events also exposed me to practical knowledge and experience. | ✅ | ☐ | ☐ |
| 3 | Proactiveness | I created proposal assignment issues, prepared demo scenarios and participated in team integration. I need to track dependencies more proactively and communicate with each contributor more regularly. | ☐ | ✅ | ☐ |
| 4 | Sense of responsibility | I contributed infrastructure code, AI and demo changes, and documentation while coordinating integration. I need to follow tasks through to verified outcomes and report risks to shared milestones early. | ☐ | ✅ | ☐ |
| 5 | Discipline | I have 12 recorded office sessions, but still need greater consistency in self-study and work management. I need to follow a personal schedule, provide regular progress updates and maintain agreed commitments. | ☐ | ☐ | ✅ |
| 6 | Progressive mindset | I incorporated admin feedback while refining the architecture with Hữu Khánh and reviewing compute choices. ECS is recorded as an opportunity to improve operations, requiring further assessment before migration. | ✅ | ☐ | ☐ |
| 7 | Communication | I wrote two personal blogs, prepared demo explanations and discussed technical decisions. I need to communicate blockers, selection reasons and coordination needs more clearly and concisely. | ☐ | ✅ | ☐ |
| 8 | Teamwork | Teamwork generally went smoothly; an early disagreement with one teammate was addressed through direct discussion. I need to delegate more regularly and keep every member involved. | ☐ | ✅ | ☐ |
| 9 | Professional conduct | I value respectful communication with admins and teammates and remain willing to consider different viewpoints. When disagreements occur, I aim for direct discussion focused on improving collaboration. | ✅ | ☐ | ☐ |
| 10 | Problem-solving skills | I examined how RDS fits business constraints, coordinated frontend/API/worker integration and adjusted AI, demo, email and security flows. A lesson to apply consistently is to evaluate solutions using verification results. | ✅ | ☐ | ☐ |
| 11 | Contribution to project/team | I contributed AWS v3 templates, release automation, OAuth/SES configuration and application changes, and integrated teammates’ work. Hữu Khánh and I finalized the architecture approved by the admins on 27 November 2026. | ✅ | ☐ | ☐ |
| 12 | Overall | I progressed in connecting software engineering with cloud and contributing to the team project. My Fair rating reflects the need to improve personal discipline, task follow-through and coordination across the whole team. | ☐ | ✅ | ☐ |

### Areas for Improvement and Actions

- Personal discipline is my first priority. I need a consistent study and work schedule, a defined output for each session and a review of what was completed. I should track agreed commitments proactively and report risks early so the team can adjust. Office attendance should be accompanied by concrete work and progress.
- Delegation and team inclusion need more regular attention. For each task, I should agree on its owner, output, deadline and dependencies, then follow up with each teammate. I need to ensure nobody is left out of assignments or information updates and give everyone room to raise difficulties and contribute ideas.
- Technical verification should accompany each significant change. I need to record scenarios, execution conditions and relevant results such as logs or workflow outputs, distinguishing what has been verified from what still requires checking. This makes integration outcomes easier to assess against evidence.
- Progress management should follow integration points across the frontend, backend, AI and infrastructure. I need to break down tasks and check dependencies before assembling the demo flow, rather than tracking only individual completion.
- Communication and documentation should enable others to continue the work. When reporting an issue, I should explain its context, reproduction steps and the help needed. When presenting an AWS approach, I should explain service choices and tradeoffs in security, cost and operations, keeping instructions aligned with the current code.
