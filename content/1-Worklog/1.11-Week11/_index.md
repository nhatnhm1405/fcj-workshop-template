---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

During Week 11 (23–29 November 2026), I continued as Tech Lead and Full Stack Developer for FCAJ Hackathon System, integrating the team's work, adding AWS v3 infrastructure and improving the AI, demo, email and security flows. From 24 to 27 November, Nguyễn Lê Hữu Khánh and I jointly finalized the AWS architecture for the whole team; the admins approved the diagram on **27 November 2026**. The entries below are supported by my account of these activities and commits in the [project repository](https://github.com/nhatnhm1405/fcaj-hackathon-system), alongside office attendance on 25 and 27 November.

**Office location:** Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City.

### Week 11 Objectives

- Work with Nguyễn Lê Hữu Khánh to finalize the team's AWS architecture for admin approval.
- Integrate the team's backend, frontend and AI changes into the development branch.
- Add v3 infrastructure templates, release automation and OAuth/SES configuration.
- Improve asynchronous AI requests, demo data and access limits.
- Update deployment documentation ahead of the 29 November 2026 project deadline.

### Daily Worklog

| Day | Completed work | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Tuesday–Friday | Worked with Nguyễn Lê Hữu Khánh to refine and finalize the AWS architecture for the whole team from 24 to 27 November. The admins approved the architecture diagram on 27 November 2026. | 24 November 2026 | 27 November 2026 | Direct confirmation from Nguyễn Huỳnh Minh Nhật on 28 November 2026 |
| Tuesday | Integrated the backend contributor's v3 changes and architecture documentation through PR #30, and the frontend contributor's FCAJ landing page and branding through PR #31. Coordinated integration across system components. | 24 November 2026 | 24 November 2026 | [Backend v3 integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/645231f); [Landing page integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/237d654) |
| Wednesday | Attended the office (Completed). Added v3 CloudFormation templates, the backend release script, release workflow and deployment runbook; added an OAuth toggle script. Integrated the frontend dashboard/theme updates and the AI contributor's worker updates, alongside infrastructure/OAuth changes, into develop. | 25 November 2026 | 25 November 2026 | Personal attendance calendar; [V3 infrastructure and pipeline](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/a1d627b); [OAuth](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/72869d7); [Frontend integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3760f17); [AI worker integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/bd76b1b) |
| Thursday | Added the SES sending-domain template and connected the AI Assist UI to the asynchronous AI job API. Added demo waves from registration to awards and prevented their use in draft events. Improved repository reading by selecting up to 50 relevant files and supporting an optional GitHub token. Reserved presentation criteria for human judges, added WAF limits for login/OTP, separated the email sender address and removed urgent headers; added tests for the related flows. Integrated changes through develop and main. | 26 November 2026 | 26 November 2026 | [SES](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/7ce14d4); [AI Assist frontend](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/83d19b6); [Demo waves](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c1eebd8), [Draft guard](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/aade7f8); [Source selection](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/0e849f6), [GitHub token](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/f003b38); [Judge-only criteria](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/865f367); [WAF](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/e6dee56); [Email](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/25e18bf); [Main integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c0f469a) |
| Friday | Attended the office (attendance calendar: Completed). | 27 November 2026 | 27 November 2026 | Personal attendance calendar supplied on 28 November 2026 |
| Saturday | Integrated PR #57 into develop, bringing in the backend contributor's rewritten README with the product overview and AWS v3 deployment guide. | 28 November 2026 | 28 November 2026 | [README integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/259bbe8); [README changes](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/ad6d71f) |

### Results Recorded

- Nguyễn Lê Hữu Khánh and I finalized the AWS architecture for the whole team through our work from 24 to 27 November; the admins approved the diagram on **27 November 2026**.
- Added AWS v3 infrastructure templates and a release pipeline to the repository, with a runbook and OAuth configuration script.
- Connected AI Assist to the AI job API; repository reading supports relevant-file selection and an optional GitHub token.
- Added demo waves and a draft-state guard; presentation criteria remain with the human judges.
- Added SES configuration, WAF limits for login/OTP and email sender adjustments.
- Integrated the team's frontend, backend and AI contributions. The 26 November changes reached main; the 28 November README update is recorded on develop.
- Added frontend/backend/worker tests in the commits. Test execution and deployment results are checked separately against logs, workflow runs and actual evidence.
- Attended the office on 25 and 27 November; total recorded attendance: **12 sessions** as of 28 November 2026.

### Lessons Learned

- The AI flow needs agreement between the frontend, job API and worker; changes in one component should account for the others.
- Keep business processing, demo data and judge permissions distinct to avoid inappropriate demo-state changes.
- Distinguish integration into develop from release through main, and test code from test execution results.

### Attendance Evidence

{{< event-photo src="images/attendance/office-2026-11-25-27.png" alt="Attendance calendar marking 25 and 27 November 2026 as Completed." caption="Two completed office sessions on 25 and 27 November 2026." >}}
