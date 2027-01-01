# HW3: Robot Manipulation

![UR5 pick-and-place](media/manipulation.gif)

UR5 pick-and-place using custom forward and inverse kinematics, with
SHACL/SPARQL checks for the robot description. The white block is placed
inside the green goal outline.

All **497 FK/Jacobian cases** and **496 IK cases** pass. Both diagnosis checks
score **15/15**, and all **10 pick-and-place episodes** succeed.

[Report](report.pdf) and [video](media/manipulation.mp4).

## Run

Copy these files into the [course template](https://github.com/HCIS-Lab/physicalai26-hw/tree/main/hw3)'s
`hw3/` directory. Install [Pixi](https://pixi.prefix.dev/latest/installation/), then run:

```bash
pixi install --locked
pixi run fk
pixi run python ik.py --headless
pixi run fk-diag
pixi run ik-diag
pixi run python fsm_task.py --preflight-only
pixi run fsm
```
