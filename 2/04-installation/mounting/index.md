# Mounting on a robot

The gripper mounts by its coupler connector, the round part on the back of the body. The repository has three,
for PAROL6, PAR6 and the UR5 flange, and a STEP template for your own.

| Robot | Part | Where |
|---|---|---|
| PAROL6 | `coupler_connector_PAROL6.STL` | [Print files/Couplers](https://github.com/Source-Robotics/SSG-48-adaptive-electric-gripper/tree/main/Print%20files/Couplers) |
| PAR6 | `coupler_connector_PAR6.STL` | the same folder |
| UR5 | `UR_coupler_gripper.STEP` | [STEP files/Couplers](https://github.com/Source-Robotics/SSG-48-adaptive-electric-gripper/tree/main/STEP%20files/Couplers) |
| your own | `coupler_connector_generic_STEP.STEP`, the template | the same folder |

![The generic coupler connector template: the bolt circle of the gripper on the outside, your flange's pattern in the middle](https://docs.source-robotics.com/SSG48-gripper-docs/2/assets/Capture.webp){ width="520" }
![The generic coupler connector template: the bolt circle of the gripper on the outside, your flange's pattern in the middle](https://docs.source-robotics.com/SSG48-gripper-docs/2/assets/Capture_dark.webp){ width="520" }

## PAROL6

The PAROL6 coupler connector carries a shaft coupler with an 8 mm bore and two M4 clamp screws for the robot's
last joint, and the homing tab that joint 5 homes against.

1. Fit `coupler_connector_PAROL6` to the gripper, with the homing tab on the same side as the gripper's cable
   connector and an M3 × 12 screw in the marked hole, as the last pages of the
   [assembly manual](https://github.com/Source-Robotics/SSG-48-adaptive-electric-gripper/blob/main/Assembly%20manual/Gripper_assembly_manual.pdf)
   show.
2. Slide the gripper onto the J6 motor shaft.
3. Tighten the two screws of the shaft coupler, one on each side, with blue threadlocker.
4. Connect the [PAROL6 gripper cable](https://source-robotics.com/products/gripper-cable) to the gripper and to
   the robot's gripper port ([The cable](https://docs.source-robotics.com/SSG48-gripper-docs/2/04-installation/cable/)).

<div class="grid" markdown>
![The gripper on the J6 shaft](https://docs.source-robotics.com/SSG48-gripper-docs/2/assets/gripper_parol1.webp){ width="400" }
![The coupler screws](https://docs.source-robotics.com/SSG48-gripper-docs/2/assets/gripper_parol4.webp){ width="400" }
</div>

The PAROL6 software needs to know the gripper is there, and the control board firmware needs the joint 5
homing offset for it: [On PAROL6 and PAR6](https://docs.source-robotics.com/SSG48-gripper-docs/2/06-operation/robots/).

## PAR6

`coupler_connector_PAR6` is screwed to the gripper body. The gripper then slides onto the shaft of the PAR6 wrist,
the key of the shaft in the keyway of the shaft coupler, and the two set screws of the coupler hold it; the PAR6
gripper cable, wired differently from the PAROL6 one, goes to the robot's tool connector.

## Another robot

Adapt the template to your flange, or use the UR5 adapter plate as a starting point. Keep the gripper's connector
reachable, and route the cable so that it cannot be pulled by the robot's motion.

## On the bench

For testing, clamp the body, not the jaw plates or the rail, and leave the whole stroke free: calibration moves
the jaws from one end stop to the other without any command from you.
