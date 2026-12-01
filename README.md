# PeoplePulse · Team 5

PeoplePulse is a classroom performance management system for NexaWorks, a fictional company. HR can review 24 profiles across six functions. An employee can see their own goals, pay illustration, feedback and development plan. Open `index.html` in a current browser. The demo runs offline after download and starts at the login screen.

## What to show in class

1. **Start as HR.** In Overview, select a department bar to filter the directory. Open a profile, compare quarters, then open Talent & growth for the 9-box matrix. Potential is a separate fictional input. Ask Pulse “Who needs coaching?” or “How is the Engineering department performing?”
2. **Open Reward & coaching.** The HR queue counts completed appraisals that are ready for calibration and flags those that still need evidence. Select Baani Singh. Her compensation illustration, manager feedback and follow-up action appear together, so HR can discuss what happened before considering an award.
3. **Log out and sign in as Baani.** Ask “How am I performing?” and “What should I improve?” The first answer gives her Q4 score of 80/100 and her strongest dimension, competencies at 86%. The second identifies learning and development at 60%, suggests applying a course to a work task and gives the next coaching date. Ask for Neha Rao’s salary to demonstrate the employee access limit.
4. **Close the feedback loop.** Open Baani’s 30-day plan. Tick a milestone, choose **Record follow-up feedback**, save a fictional observation and ask Pulse “What is my latest feedback?” The note appears in Reviews and in the reply for that quarter. Move the score simulator’s learning slider to 100. The simulated score reaches 84 while the recorded score stays at 80.

## How rewards connect to performance

Each employee can inspect annual base pay, annual target incentive, an indicative quarterly award, medical cover, an annual learning allowance and a recognition prompt. The recognition prompt identifies a recorded strength and asks for a work example. The learning allowance gives the employee a way to fund the development action discussed with the manager.

Our classroom formula is **annual target incentive ÷ 4 × quarterly goal achievement**. For Baani in Q4 the annual base is ₹6,24,000 and the annual target is ₹49,920. At 80% goal achievement, the illustrative quarter award is ₹9,984. Benefits are available independently of ratings. Human review covers role expectations, evidence, equity and budget. The demo displays a review stage and cannot approve or pay an award.

The overall PMS score uses goals (50%), competencies (25%), combined 360° feedback (15%) and learning (10%), rounded to the nearest whole number. The incentive uses only the goal component. Moving the simulator changes neither value in the underlying record.

## How coaching and mentoring work

A manager gives feedback on a specific work example, agrees a measurable action and follows up at a fortnightly check-in. A monthly mentor conversation connects the same work to a longer-term skill. For example, Baani trials an onboarding checklist with two new starters, counts missed handoffs and brings the result to her mentor. In Engineering, the exercise instead asks the employee to time a handover drill. Each plan shows an owner, a due date and three milestones. The seeded calendar gives one example cycle for each selected quarter. It sends no invitations or reminders.

## Where the ideas came from

| Official source | What we learned | How Team 5 used it |
| --- | --- | --- |
| [CIPD, Reward](https://www.cipd.org/en/knowledge/factsheets/reward-factsheet/) | A reward package can include base pay, variable pay, benefits and non-financial recognition. | Put these elements side by side. Label the incentive as an estimate and show the inputs behind it. |
| [CIPD, Coaching and mentoring](https://www.cipd.org/en/knowledge/factsheets/coaching-mentoring-factsheet/) | Coaching and mentoring are related development approaches, with different purposes and time horizons. | Give the manager a near-term work experiment and the mentor a longer-term skill discussion. |
| [Oracle Touchpoints](https://www.oracle.com/human-capital-management/employee-experience/oracle-me/touchpoints/) | Managers and employees can prepare for regular one-to-ones and keep track of past conversations and follow-up items. | Link a dated observation to a manager check-in, action checklist and follow-up note. |

The original project also credits [Deloitte People Analytics](https://www.deloitte.com/in/en/services/consulting/services/human-capital/people-analytics.html) for the function-level view, [IBM AskHR](https://www.ibm.com/case-studies/ibm-askhr) for employee self-service and [SAP SuccessFactors](https://www.sap.com/products/hcm/performance-goals.html) for connecting goals, feedback and reviews. Team 5 chose the example amounts, weights, thresholds, meeting intervals and dates. None is presented as a vendor formula or policy.

## Accounts and data

Use the seven exact email/password pairs supplied privately for the presentation. The HR Head login and Anubhav’s employee login are separate accounts. Baani is a People Operations Associate, Manan a Budget Analyst, Mahika a Campaign Strategist, Sharan a Reliability Engineer, Sri Vidya a Process Analyst and Anubhav an Account Specialist. Their jobs, scores, benefits and pay are fictional classroom examples. The other 18 directory records have no login.

The browser compares a digest of the entered email and password with seven precomputed entries. A match selects an HR view or a single employee ID. The directory, selectors, exports and local assistant draw from that account’s display scope. Logging out or refreshing returns to sign-in. Incorrect credentials display “Invalid login – not a member of the organisation TEAM 5.”

**Everything shipped in the HTML is public**, including the credential digests, employee records and compensation inputs. Anyone inspecting or modifying the page can read the records or bypass the login. Browser-side hashing does not make a shared password secure. Use fictional data only. A real deployment would need server-side authentication, authorization on every data request, protected storage and audit logging.

New goals, check-ins and checklist progress use browser storage. They may be visible to someone with access to that browser and do not sync across devices. A local file and a hosted site may have separate storage. Pulse matches supported questions against local rules. It uses no external AI service, supports a limited vocabulary and can misunderstand an unfamiliar question.

## Publish to GitHub Pages

Extract the ZIP and upload its contents so that `index.html`, `README.md` and `LICENSE` are at the repository root. In the repository settings, choose Pages, deploy from a branch and select the publishing branch and its root folder. Save and open the site address GitHub displays after deployment. The same files work in a new repository or as an update to the existing one. [GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

## Verification and source

The build was exercised as a standalone file in Chrome. All seven valid logins opened the expected scope. Four invalid credential cases stayed on the login screen. Across all six employee accounts, the visible pages, goal and reward selectors, and chatbot responses were checked for other employees’ records. Each employee’s suggested questions produced distinct replies. Further checks covered logout, Baani’s follow-up note, checklist and score simulator. Live GitHub deployment is a separate publishing step.

This revision uses the supplied PeoplePulse-open-source.zip HTML as its baseline. It retains the original workforce and dashboard structure and reconstructs the dark member login, scrolling PULSE wordmark and other v2 features described in the earlier conversation. The separate v2 attachment was unavailable for an exact visual comparison. The original MIT license is included.
