# AI² Robotics | Field Research Guide

- **Visit**: December 15, 2026, morning; meet at Red Bird Square at 8:20; visit 10:00–11:00
- **Company**: AI² Robotics (智平方科技; Shenzhen)
**Purpose**: Understand how robots fit into real work and workflows, and validate specific problems users face. A product's advertised capabilities are not the same as independently verified performance in the field.

## 1. The company in one sentence

AI² Robotics develops general-purpose intelligent robots and embodied-AI models, aiming to combine perception, understanding, planning, and action with robot hardware for manufacturing, semiconductor, biomanufacturing, public-service, new-retail, and other settings.

### Business and users

- **Products/capabilities described publicly**: AlphaBot robots and the AlphaBrain embodied model. The company also describes data collection/teleoperation, model training and real-robot validation, and R&D toolchains.
- **Stated technical approach**: Iterate the model, robot hardware, and application scenario together, using real-world work to accumulate data and improve capability.
- **Potential customers/users**: Manufacturing, semiconductor, and biotechnology companies and their production/operations teams; airport, public-service, and new-retail operators; robotics and embodied-AI research teams. Buyers, operators, and people receiving the service may have different needs.
- **Application directions described publicly**: Loading/unloading, assembly, handling, equipment operation, and solution directions such as airport service and elder care. Confirm deployment maturity, task limits, and customer feedback in person.
- **Possible delivery loop (verify on site)**: Select a task → collect field data/define workflow → train or adapt the model → integrate and validate robot safety → pilot deployment → monitor exceptions and maintenance → iterate using real feedback.

## 2. Possible connections to RBCC themes

The camp material lists five settings and two project paths: Pioneer (0→1) and Iteration (1→N). **Pioneer/Iteration describes the project approach, not the industry.** Confirm your team's exact topic with the official assignment.

- **Closest setting matches**: Equipment Manufacturing & Assembly (robots performing production tasks); Healthcare & Home Care (if studying support work in elder-care institutions, hospitals, or care workflows); Public Services & Urban Spaces (service, guidance, or operations in public venues).
- **Possible secondary matches**: Creative & Content Industries (robots as creative/display tools or interactive endpoints—verify on site); Smart Mobility & Infrastructure (airport operations may fit transport-hub services, but that is not automatically infrastructure management).
- **Pioneer (0→1)**: Start with a specific task a robot cannot yet perform reliably. Test whether users need it, whether automation is appropriate, and how people can safely take over.
- **Iteration (1→N)**: If a product or pilot already exists, investigate success rates, human interventions, maintenance, and total cost across shifts, materials, environments, and exceptions; propose a measurable improvement.

## 3. Pain-point hypotheses: turn “robot intelligence” into testable questions

These are **research hypotheses**, not problems disclosed by the company. Ask about task completion, exception recovery, and user workload—not only model benchmarks.

| Hypothesis | Evidence to seek |
|---|---|
| Changes in the real environment (object position, lighting, people, occlusion, equipment) make task success inconsistent | Task failures, human takeovers, common exceptions, differences by shift or workstation |
| New tasks still require extensive demonstrations, data cleaning, or on-site tuning | Labor and roles required to move from task definition to stable operation; data collection and rework |
| Robot cycle time, accuracy, or reach does not match the production-line pace | Task duration, upstream/downstream waiting, human assistance, bottlenecks, acceptance criteria |
| Human-robot coordination, safety boundaries, and exception takeover are unclear | Who can pause/take over, how alerts are understood, recovery steps, training time |
| Integrating the robot/base, grippers, sensors, MES, or equipment creates delivery work | Interfaces, cross-team handoffs, on-site changes, deployment time, maintenance ownership |
| Runtime, charging, repairs, spare parts, or remote operations affect availability | Continuous operating window, downtime causes, recovery time, staffing and maintenance |
| Customer expectations exceed what can currently be automated | How pilots are scoped, which tasks are excluded, and how return on investment is calculated |

## 4. Interview questions

In the 60-minute visit, prioritize **★** questions. Avoid leading people toward answers that merely prove the technology is advanced.

### Leaders, product, or project owners
1. ★ Describe one real customer task: who requested it, who uses the robot daily, and which step does it replace or support?
2. What success measures matter to the customer—cycle time, task success, human intervention, cost, safety, or something else?
3. What is the hardest or slowest step from initial request to stable deployment? Could you share a non-confidential example?
4. Which tasks are currently suitable for robots, and which are not? What is the basis for that judgment?

### Front-line operators, field engineers, or customer representatives
1. ★ What happened the last time the robot did not complete a task as expected? Who noticed, how was it taken over, and how long did recovery take?
2. What preparation, assistance, supervision, or cleanup do people still do? Has the robot added any work?
3. What happens when materials, workstations, or the environment change, or a person enters the work area? Who decides whether to continue or stop?
4. What is the one improvement you would most like to see first, and why is it more important than other issues?

### R&D, algorithms, hardware, or data teams
1. ★ What data, training, integration, and validation steps are needed to get a new task working reliably?
2. What are the most common failure categories? How does the system distinguish failure, low confidence, and safety risk?
3. How does real-world operating data feed into model/product iteration? What data cannot be collected or used?
4. What integration or debugging issues recur among the robot, end effector, perception, and software interfaces?

### Operations, administration, safety, or after-sales
1. Who handles staffing, training, maintenance, and escalation after deployment?
2. How do you measure availability, downtime, human intervention, and maintenance costs?
3. What safety or confidentiality rules apply to the visit? What information may we record?

## 5. What to observe: follow the full task, not only a demo

- **Task definition**: What are the object, start/end points, acceptable error, time limit, and definition of failure?
- **End-to-end flow**: Robot starts → perceives/plans → acts → verifies result → handles an exception or hands control to a person.
- **Human role**: Where is the person and what do they do? Is continuous supervision required? Is the takeover path clear when the robot fails?
- **Exceptions**: Ask how shifted objects, failed grasps, obstacles, network loss, low battery, or people entering the area are handled—only within the information-sharing rules.
- **Deployment measures**: How is the success-rate denominator defined? Are human retries, downtime, maintenance, and changeover time counted?
- **Evidence labels**: A demo shows what happened under demo conditions; it does not prove reliability in every environment. Label observation, interview statement, and team inference separately.
- **Confidentiality**: The schedule explicitly says **NO PHOTO, NO VIDEO**. Do not photograph the robot, screens, code, work area, staff, or documents. Do not record audio without explicit permission from the organizers and interviewees. Confirm what notes are permitted.

Quick note template:

> User/role: ____  Real task: ____  Steps assigned to robot: ____<br>
> Definition of success: ____  Human involvement/takeover points: ____<br>
> Observed exception or friction: ____  Frequency/impact: ____<br>
> Current workaround: ____  Evidence: observation / interview / inference<br>
> Still to verify: ____

## 6. Team roles and contingencies

**Morning split rule**: The event material requires every team to split across both companies, with **at least two members from the same team on each route (TA excluded)**. The AI² Robotics visit runs 10:00–11:00; confirm transfers, entry, and regrouping in advance.

- **AI² Robotics route (at least two people)**: Interviewer asks about real tasks and exception cases; observer/note-taker records task flow, human involvement, outcomes, and evidence.
- **Chengzhi route (at least two people)**: Use the same note template so the team can compare the two morning visits.
- **Team coordinator**: Confirm route members, transport, common problem framing, and note format before departure; combine observations in the afternoon.
- **After returning**: Everyone first writes their own observations, then discusses conclusions. Do not misattribute another route's observation as your own.

**Possible situations**

- **Only a product demonstration is available**: Ask for inputs, success criteria, exceptions, and human takeovers in a real task; mark what you could not observe.
- **Every demo attempt succeeds**: Ask about long-term operation, failure recovery, and maintenance; do not equate demo success with field reliability.
- **Customer or field data is unavailable**: Ask for a public/typical workflow and acceptance measures; do not ask for customer names, production data, or model/code details.
- **The visit is shortened**: Get one task example, one hard problem, one human workaround, and one outcome measure.
- **The team disagrees**: Preserve multiple hypotheses with their evidence and confidence; do not turn an inference into a fact by vote.

## 7. Presentation structure for faculty

Allow 3–5 minutes for this company:

1. **Company and users**: Who is the robot helping, and with what work?
2. **One end-to-end task**: What do the person, robot, and surrounding systems each do?
3. **Problem statement**: `[User type] doing [task] in [context] needs [human intervention/extra time] because of [specific obstacle], affecting [observable outcome]; the current workaround is [method].`
4. **Evidence quality**: Was it directly observed? Did it come from one interviewee? What additional data is needed?
5. **Topic mapping**: Choose the most relevant camp setting and explain why; state whether the team is exploring a new task (0→1) or improving an existing workflow.
6. **Next validation**: Name a user, a metric, and a minimum experiment—for example, compare task time or human interventions with and without robot assistance, with permission and without disrupting operations.

## 8. Public sources (accessed December 14, 2026)

- AI² Robotics official website: https://ai2robotics.com/
- Company profile and product/application descriptions: https://ai2robotics.com/about/
- English company profile: https://ai2robotics.com/en/about/

These are company-published descriptions. Verify deployment scope, performance measures, and customer cases during the visit.
