# Vehicle Dynamics – F1 and GP2 Telemetry Analysis

## Project Overview

Academic project focused on the analysis of racing vehicle dynamics through onboard telemetry. Two laps of the Circuit de Catalunya, performed by a Formula 1 (F1) car and a GP2 car, were analyzed to reconstruct vehicle trajectories, characterize cornering behavior, and compare performance in relation to mechanical grip, available power, and aerodynamic effects.

## Objectives

- Process and validate experimental telemetry signals.
- Reconstruct the center-of-mass trajectory from onboard measurements.
- Identify and classify the 16 corners of the circuit.
- Analyze planar vehicle kinematics during cornering.
- Compare F1 and GP2 braking, acceleration, and cornering performance.

## Methodology

### 1. Telemetry processing

The available signals, sampled at 100 Hz, include longitudinal velocity, longitudinal and lateral acceleration, yaw rate, vehicle slip angle, and front steering angle. Data were converted to SI units and adjusted to a consistent vehicle-fixed reference frame. Fourth-order Butterworth low-pass filters were used for signal conditioning, and lateral velocity was reconstructed from longitudinal velocity and slip angle.

### 2. Trajectory reconstruction and corner identification

The planar trajectory was reconstructed by integrating the vehicle kinematic equations using trapezoidal integration. Yaw-rate bias was estimated using the closed-lap heading constraint, reducing integration drift. The residual position closure error was distributed along the trajectory for visualization purposes.

Corners were identified by thresholding filtered lateral acceleration and steering-angle signals.

### 3. Corner classification and grip analysis

Longitudinal and lateral accelerations were analyzed using g-g diagrams, together with speed and steering profiles. Corners were classified as power-limited, grip-limited, or mixed. An additional comparison against an estimated maximum deceleration, accounting for aerodynamic drag and downforce, was used to interpret the cornering regimes.

### 4. Planar rigid-body kinematics

The instantaneous centers of velocity and acceleration, the inflection circle, and the fixed and moving centrodes were computed from the telemetry. A detailed analysis of corner 4 investigated three configurations: corner entry, mid-corner, and exit.

### 5. Comparative performance analysis

The vehicles were compared along the traveled distance using speed, acceleration, steering, slip angle, and yaw-rate profiles. The analysis also considered trail braking, combined longitudinal-lateral grip, and the speed-dependent contribution of aerodynamic forces.

## Results

- Yaw-rate bias correction had a particularly noticeable effect on the reconstructed GP2 trajectory.
- Both vehicles exhibited power-limited, grip-limited, and mixed cornering regimes.
- The F1 car maintained higher speeds over most of the lap, with particularly marked differences in high-speed corners.
- The F1 g-g diagram covered a larger acceleration envelope, indicating better combined longitudinal and lateral acceleration capabilities in the analyzed lap.
- The kinematic analysis of corner 4 showed smooth cornering behavior for both vehicles, without evident instabilities.
- The observed performance differences were interpreted in relation to aerodynamic downforce and drag. The aerodynamic parameters used in the analysis were representative estimates, rather than verified parameters of the specific vehicles.

## Technical Skills

- Vehicle dynamics and planar rigid-body kinematics
- Telemetry analysis and digital signal processing
- Numerical integration and differentiation
- Bias estimation and trajectory reconstruction
- Tire grip and aerodynamic modeling
- Engineering data visualization and comparative performance assessment

## Personal Contribution

Telemetry processing, trajectory reconstruction, corner identification and classification, kinematic analysis, comparative performance assessment, and technical reporting.

## Academic Context

**Course:** Vehicle Dynamics  
**Degree:** MSc in Robotics and Automation Engineering  
**Institution:** University of Pisa  
**Author:** Mattia Giovannini

This repository provides a portfolio overview of the academic project. Original telemetry datasets, source code, and the full academic report are not included.
