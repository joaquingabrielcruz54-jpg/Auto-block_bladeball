# Predictive Kinematics & Burst-Response Engine

A real-time spatial tracking and predictive control utility written in Luau. Evaluates moving objects in 3D space, computes time-to-impact using vector projection, and dynamically scales response timing based on measured velocity.

### Key Engineering Features
- **Trajectory & Closest-Approach Math:** Filters non-threatening entities using velocity dot-products (`vel:Dot(toTarget) > 0`) and perpendicular aim tolerance before computing time-to-impact.
- **Speed-Adaptive Parameterization:** Dynamically scales burst frequency and reaction-time floors across velocity tiers (from <200 to 500+ units/s) so response windows overlap impact frames.
- **State Decay & Failsafe Guards:** Implements decaying detection windows, idle resets, and conditional secondary failsafes triggered only after primary execution.
