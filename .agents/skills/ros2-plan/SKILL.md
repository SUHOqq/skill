---
name: ros2-plan
description: Decompose robot goals into verifiable ROS 2 execution plans with interfaces, dependencies, success criteria, safety gates, timeouts, cancellation, and failure recovery. Use when a natural-language robot task must be analyzed before implementation or execution.
metadata:
  short-description: Decompose robot goals into safe ROS 2 plans
---

# ROS 2 Task Decomposer

Turn a natural-language robot goal into an implementation-independent, reviewable ROS 2 task plan. This skill plans and validates the work; it does not send commands to a robot, invent unavailable interfaces, or replace the robot controller's safety functions.

## Establish the planning boundary

First state:

- the requested outcome and how completion will be observed;
- the robot, environment, objects, people, and resources involved;
- what information is known, what is assumed, and what must be discovered;
- whether the user wants a conceptual decomposition, an implementation plan, or an executable artifact;
- whether the task may move hardware, speak to people, or affect an external system.

If a required fact is missing, make the smallest explicit assumption or ask a focused question. Never turn an unknown topic, service, action, package, message type, goal field, frame, or preset into a made-up concrete name. Use `unknown` or an interface-discovery step until the real ROS 2 workspace or interface documentation is available.

## Discover capabilities before composing steps

Build the plan from capabilities that are actually available. When a ROS 2 workspace is accessible, inspect package manifests, action/service/message definitions, launch and parameter files, controller configuration, and existing adapters. Confirm names and field types with the workspace or commands such as `ros2 interface show`, `ros2 action list`, `ros2 service list`, and `ros2 topic list` when those commands are appropriate. Record the evidence used for each binding.

Represent a capability by its purpose and its real ROS 2 binding. Keep these separate:

- **Action**: a long-running operation that needs feedback, a terminal result, or cancellation, such as navigation, arm motion, or speech playback;
- **Service**: a bounded request/response operation whose response contract really indicates completion;
- **Topic**: telemetry, state, event, or streaming data. Do not use a topic as a command interface unless the robot's documented contract says so;
- **Parameter or lifecycle transition**: configuration and node readiness, not a substitute for a motion or task result.

A goal being accepted, a command being sent, or a service returning successfully is not automatically proof that the physical operation completed. State the evidence required for completion.

## Decompose the goal

Split the goal into atomic steps that have one operational purpose and one observable terminal outcome. Use a dependency graph when steps can run in parallel; use a sequence only when a real dependency exists. For each step, specify:

1. `purpose`: what this step achieves;
2. `capability`: the robot capability it consumes;
3. `binding`: transport, package/interface type, name, and goal/request mapping when known;
4. `preconditions`: required state, resources, permissions, controller readiness, transforms, and scene facts;
5. `start_evidence`: how the executor knows the operation was accepted and started;
6. `progress`: useful feedback or state to monitor;
7. `success`: an observable terminal condition, including tolerances where relevant;
8. `failure`: rejection, aborted result, invalid data, lost server, safety stop, or contradictory feedback;
9. `timeout`: a bounded wait for discovery, acceptance, and execution, with each timeout's meaning;
10. `cancellation`: how to cancel and how to confirm the operation reached a cancelled or stopped terminal state;
11. `retry`: whether retry is safe, its limit, and what must be rechecked first;
12. `compensation`: how to leave the robot and world in a known state after partial completion;
13. `observability`: logs, feedback, result identifiers, and state needed to diagnose the step.

Do not hide validation or readiness inside a vague “execute” step. Put input validation, server availability, lifecycle state, calibration, localization, motion permission, collision scene freshness, and resource ownership in explicit preconditions or guard steps.

## Handle safety and physical actions

For arms, bases, grippers, or any motion near people, include a motion-readiness gate before the command. It should cover the applicable controller state, enable/permission state, emergency-stop state, limits, collision or keep-out constraints, required transforms, and a valid motion preset or trajectory. Treat the robot's controller and hardware safety layer as authoritative; the plan must not bypass them.

Do not automatically retry a physical action after an unknown terminal state. If a timeout, communication loss, or cancellation leaves the final pose or world state uncertain, report `execution_state: unknown`, preserve the operation identifier, and require state reconciliation before starting a new attempt. A compensation action is allowed only when its preconditions are known and it is safe.

## Choose failure behavior deliberately

For every edge in the plan, state what happens if the preceding step fails. Stop dependent steps by default. Retry only idempotent or explicitly safe operations; do not blindly repeat speech, navigation, grasping, or motion. Distinguish at least:

- invalid command or missing parameter;
- capability or server unavailable;
- goal/request rejected;
- operation failed or was aborted;
- execution timeout;
- external cancellation;
- safety stop or precondition lost;
- result not observable, leaving state unknown.

The final plan must have a result contract that reports overall success, terminal status, completed steps, failed step, execution state, and any operation identifier needed for diagnosis. `success` means the requested physical or logical outcome is confirmed, not merely that the request was accepted.

## Present the result

Unless the user asks for JSON, YAML, or another machine format, present a readable plan with:

1. goal and completion definition;
2. assumptions and unresolved interface facts;
3. ordered steps or a dependency graph;
4. each step's ROS 2 binding, preconditions, success evidence, timeout, cancellation, and failure path;
5. safety and resource gates;
6. final result states and validation questions.

Respond in the user's language unless they request another language. Keep ROS 2 names, interface types, field names, and status constants exactly as documented.

Use structured fields internally when useful, but do not force a JSON output. If the user requests an executable artifact, first validate the plan and then emit the requested format without silently changing the semantics.

## Validate before handing off

Before calling a plan complete, check that:

- every capability binding is documented or explicitly marked unresolved;
- every step has a reachable success and failure outcome;
- dependencies reflect the real causal and resource constraints;
- acceptance, execution completion, cancellation, and timeout are distinct;
- all waits are bounded or have a stated reason to be unbounded;
- a failed prerequisite cannot trigger a dependent action;
- physical actions have readiness and safety gates;
- retries cannot duplicate an unsafe side effect;
- partial and unknown states are diagnosable;
- the final result can be determined from observable ROS 2 feedback, results, state, or a documented completion event.

When the plan is intended for PlanSys2, BehaviorTree.CPP, OmniPlan, or another executor, map the same semantics to that framework only after the framework and ROS 2 distribution are known. Do not claim that this skill itself executes, validates, or guarantees a robot motion.
