# HW3: A Robot Manipulation Framework

Student ID: **B123245028**

## Demo

![UR5 pick-and-place demo](demo/manipulation.gif)

A recorded episode of the provided FSM using the implemented FK/IK and corrected
robot description. The white block is picked up with suction and placed inside
the green goal outline. Motion is slowed and idle pauses shortened for viewing.

[Download the MP4](demo/manipulation.mp4)

## Environment and inputs

Use Linux and the released course HW3 template. This implementation was tested
against course commit `d5504bcb8329ce82f46d4d2a80dc2b7427898d62`.
Extract this submission directly into the template's `hw3/` directory, replacing
the submitted files at their original relative paths. The simulator models,
test cases, utilities, grounding program, original robot description, checkers
and FSM come from that template.

Install Pixi using the [official installation instructions](https://pixi.prefix.dev/latest/installation/),
then run from `hw3/`:

```bash
pixi install --locked
```

The supplied `pixi.toml` and `pixi.lock` are unchanged. They provide the Python,
NumPy, SciPy, PyBullet, RDFLib and pySHACL dependencies. A GPU is not required.

## Run the tasks

```bash
pixi run fk
pixi run python ik.py --headless
pixi run fk-diag
pixi run ik-diag
pixi run python fsm_task.py --preflight-only
pixi run fsm
```

The diagnosis commands regenerate the simulator-grounded facts and validate the
original description. The pre-flight checks `semantic/robot_description_fixed.ttl`
and all twenty pick/drop locations. The FSM uses the accepted corrected model.

## Implementation and assumptions

`your_fk` multiplies the six classic D-H transforms and constructs a world-frame
geometric Jacobian from preceding-frame origins and joint axes. The supplied
orientation adjustment is unchanged. Poses use metres and quaternions in
`[qx, qy, qz, qw]` order.

`your_ik` starts from the measured joint angles, uses that FK/Jacobian with
damped least squares, and clips each iterate to the course joint limits.
The damping is 0.01 and the update norm is capped at 0.35 rad. Defaults are
1,000 iterations and a 0.001 stopping threshold. If the budget expires, the
best evaluated configuration is returned. Simulator calls only read joint
states; the solver does not call a library's FK, Jacobian or IK solver.

The eight SHACL constraints restrict violations to description nodes. The two
SPARQL queries return one row per incorrect fact, using joint indices to match
description and grounded joints and a 0.001 numerical tolerance. The corrected
description changes the ten facts identified by those queries, preserving all
identifiers and prefixes.

## Verification

The released checks report FK/Jacobian 20/20, FK diagnosis 15/15, IK 30/30,
IK diagnosis 15/15, and pre-flight plus FSM 20/20. All 497 FK/Jacobian cases
and 496 IK cases have zero error counts; all ten FSM episodes succeed.
These are visible-test results. Hidden grading cases and report assessment
remain subject to the course's evaluation.

`report.pdf` contains the numerical results, diagnosis output, all ten corrected
facts with their effects, and the integrated execution results. Generated
outputs are intentionally excluded from the submission.
