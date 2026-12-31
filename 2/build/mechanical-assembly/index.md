# Mechanical assembly

The repository's assembly manual, page by page: the jaws, the gear and magnet on the motor, the motor into the
body, the connector and its wires, the driver and the thermistor, the calibration, the linear guide, the lid, the
coupler connector, the cable. Read it once before you start: some steps cannot be undone without taking the body
apart again. Static electricity damages the driver: touch earthed metal before you handle it, and hold it by the
edges. The assembly manual in 3D shows the same build step by step in the browser, with the V2 printed parts.

<object data="../../assets/pdf/SSG48_assembly_manual.pdf#view=FitH&amp;navpanes=0" type="application/pdf" width="100%" height="820">
  <p>Your browser does not show PDFs inline: <a href="../../assets/pdf/SSG48_assembly_manual.pdf">download the assembly manual (PDF, 3 MB)</a>.</p>
</object>

[The assembly manual in 3D](https://docs.source-robotics.com/assembly/ssg-48/)
[Download the assembly manual (PDF, 3 MB)](https://docs.source-robotics.com/SSG48-gripper-docs/2/assets/pdf/SSG48_assembly_manual.pdf)
[The assembly video](https://www.youtube.com/watch?v=127zXHKuqIg)

## The thermistor

The motor has a 100K NTC thermistor in its windings; the driver stops the gripper when it reads 75 °C. Put the
bead between the windings and fix it with a drop of thermal cement, which sets hard and conducts the heat:
thermal paste stays soft and lets the bead move, ordinary glue insulates it. Solder the leads to the driver's
TERM and 3V3 pads and keep them clear of the rotor. The thermistor and the cement are in the
[Bill of materials](https://docs.source-robotics.com/SSG48-gripper-docs/2/build/bill-of-materials/#electronics), and the starter kit has the thermistor;
[Thermistor](https://docs.source-robotics.com/Spectral-BLDC-docs/latest/04-mounting/thermistor/) on the
Spectral Micro site has photos of it on the board and in a gimbal motor.

## Calibrate on the way

The motor is calibrated during the assembly, not before it: once the motor and the driver are in the body, the
wires soldered and the thermistor in the windings, and before the linear guide with the jaws goes on (page 22
of the manual), connect the serial adapter and run [Driver setup and first run](https://docs.source-robotics.com/SSG48-gripper-docs/2/build/first-run/). The racks would
block the calibration's turns, so the order matters.

## The cable

The gripper's cable is not in the box. [The cable](https://docs.source-robotics.com/SSG48-gripper-docs/2/04-installation/cable/) has the parts, the wiring
diagrams for PAROL6 and PAR6, and the warning that the two are not interchangeable; the repository's
[cable guide](https://github.com/Source-Robotics/SSG-48-adaptive-electric-gripper/blob/main/Assembly%20manual/Building_cables.md)
is the original.

## The fingers

The fin-ray and pinch fingers, and fingers of your own on the jaw plate: [Jaws](https://docs.source-robotics.com/SSG48-gripper-docs/2/04-installation/jaws/).
