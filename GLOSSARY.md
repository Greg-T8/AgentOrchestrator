# Agent Orchestration

The shared vocabulary for coordinating AI agents through approved, evidence-backed tasks, and for the trial that evaluates the tools that do it.

## Coordination

**Orchestration platform**:
The persistent coordination layer that runs scheduled work, memory, and messaging.

**Task owner**:
The system of record for a delegated task's identity, approval status, lifecycle, and **human acceptance**. It is public and separate from both the **orchestration platform** and the **coding execution layer**.
_Avoid_: board, tracker

**Coding execution layer**:
The layer that performs bounded software development tasks within an approved scope.

**Specialist profile**:
A distinct agent identity with a defined domain of expertise and operating scope. It is not itself a security boundary.

## Tasks and approval

**Task handoff contract**:
The execution-independent specification of an approved delegated task, including its scope and acceptance criteria.

**Approved specification revision**:
The version of a **task handoff contract**'s specification that an execution approval references.

**Material scope change**:
A change to an approved **task handoff contract** that alters its authorized scope, tools, sources, or acceptance criteria.

**Approval gate**:
A point at which the human owner must authorize a specified action before work proceeds.
_Avoid_: sign-off

**Readiness gate**:
An evidence-based prerequisite that must pass before a dependent activity can proceed. Unlike an **approval gate**, it establishes readiness rather than authorization.

**Manual handoff**:
The transfer of an approved task to a **coding execution layer** by the human owner rather than through automated dispatch.

**Run**:
One attempt to carry out an approved task against a single **approved specification revision**. Rework continues the same run; a retry after a failure is a new one.
_Avoid_: job, attempt

**Lead agent**:
The agent that carries a **run** from start to finish, planning the work and starting any sub-agents that do parts of it.
_Avoid_: main agent, parent, orchestrator

**Ticket**:
One independently verifiable slice of an approved task, fixed by the **approved specification revision** and worked within a **run**. A question on the planning map is a decision ticket instead.
_Avoid_: subtask, issue (for a slice of a task)

**Intervention**:
An action the human owner has to take during a **run**, before its **worker result** is posted, for it to continue or stay on track. Starting the run, reviewing its result, and looking without acting are not interventions.
_Avoid_: touchpoint, manual step

**Worker result**:
An execution outcome and its associated **source evidence**, distinct from **human acceptance**.

**Human acceptance**:
The human owner's confirmation that a task meets its acceptance criteria and may be closed.
_Avoid_: done, complete (for a worker's own report)

**Execution reconciliation**:
Verification of the final state and affected artifacts of a prior execution before continuing or retrying.

**Source evidence**:
The original artifacts and records that support a **worker result**, distinct from references and acceptance status.

## Data

**Data boundary**:
The set of information classes permitted within the orchestration environment.

**Approved source**:
An information source explicitly authorized for a task or **specialist profile**.

**Unclassified information**:
Information whose eligibility under the **data boundary** has not been determined.

## Skills

**Shared skill**:
A reusable capability approved for use across one or more agent platforms.

**Operational skill release**:
An approved, versioned collection of **shared skills** that the human owner writes or modifies, available to an operational agent.

**Run skill set**:
The unmodified third-party **shared skills** a worker uses inside a **run**, identified by the upstream commit recorded on that run.

**Skill distribution**:
The process of making an approved **shared skill** available to a target agent platform.

**Platform qualification**:
Evidence that a specific **operational skill release** or **run skill set** meets the acceptance criteria for a particular agent platform.

**Practice task**:
A small task in a throwaway repository that provides **platform qualification** for a **run skill set** before the **orchestration pilot**.
_Avoid_: canary, pilot

**Practice assessment**:
A small **module suitability assessment** with made-up requirements that provides **platform qualification** for the Azure specialist's **operational skill release** before its first real task.
_Avoid_: canary, practice task

**Canary task**:
The first real task given to a **specialist profile**, kept small so that its result shows whether the profile can be trusted with more.
_Avoid_: pilot, practice assessment

## Delivery

**Trial**:
This whole effort: a public, hands-on evaluation of candidate orchestration tools, which ends at the **orchestration pilot**.
_Avoid_: pilot (for the whole effort), proof of concept

**Orchestration pilot**:
A bounded demonstration of the coordination and execution workflow on one application task. It ends once the **pilot report** is published and any accepted result is handed off to application delivery.
_Avoid_: trial

**Pilot report**:
The public record of the **orchestration pilot**'s outcome: the comparison of its **runs**, the verdict on the **coding execution layer**, and the lessons learned.
_Avoid_: retrospective (for the whole report), write-up

**Baseline run**:
The **orchestration pilot** task carried out by the **orchestration platform** acting as its own coder, without a separate **coding execution layer**, so that layer's contribution can be measured.

**Interruption drill**:
A deliberate stop of a worker partway through, outside the **orchestration pilot**'s own **runs**, to show whether **execution reconciliation** and a fresh start work.
_Avoid_: failure test, recovery test

**Application delivery plan**:
The authoritative plan for implementing a specific application, separate from the **orchestration pilot**.

**Module suitability assessment**:
An evidence-based assessment of whether one exact version of an infrastructure module meets a task's requirements, resulting in suitable, suitable with exceptions, or unsuitable.
