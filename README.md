# Interactive-B-zier-Curve-with-Physics-Sensor-Control
This project highlights a cubic Bézier curve that behaves like a flexible rope. We utilize the classic Bézier equation to sample the curve, and we animate two middle control points using a spring-damping physics model that reacts to mouse movements.

Math Used:
- Cubic Bézier equation for crafting the curve
- Analytical derivative to determine tangent vectors
- Vector normalization for visualizing those tangents

Physics Model:
- Spring force derived from Hooke’s law
- Velocity damping to ensure smooth motion
- Explicit Euler integration for calculations

Interaction:
- Mouse movements adjust the target position
- Control points glide smoothly thanks to the physics model
- Real-time rendering at approximately 60 FPS

Output Video:-
https://github.com/user-attachments/assets/8a02d932-a0f6-4d79-84c6-ffef396d8465
