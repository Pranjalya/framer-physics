# Framer-physics

# Bouncing Circle Tones

URL: https://pranjalya.github.io/framer

## Physics & Mathematical Model

1. Coordinate Decoupling

To ensure the physics simulation behaves identically regardless of the user's
screen resolution, we normalize our physical system:

  - Simulation Coordinate Space: Centered at (0,0).
  - Boundary Radius R = 1.0.
  - Ball Radius r_{\text{ball}} = 0.04.
  - Effective bounce boundary R_{\text{eff}} = R - r_{\text{ball}} = 0.96.

During the rendering phase, we translate and scale these normalized units to
actual screen pixels dynamically based on the device width and height.

2. Continuous Collision Detection (CCD)

A common issue in step-based physics engines is "tunneling," where a fast-moving
ball skips past the boundary. To solve this, we compute the exact time of impact
t_c during the frame step dt.

Let the ball's position at the start of the frame be \mathbf{p}_0 = (x_0, y_0)
(safely inside) and its velocity be \mathbf{v} = (v_x, v_y). Over a step dt, we
find t_c \in [0, dt] such that the ball's center reaches the boundary:
\|\mathbf{p}_0 + \mathbf{v} \cdot t_c\|^2 = R_{\text{eff}}^2

Expanding this into a quadratic equation A t_c^2 + B t_c + C = 0:
A = \|\mathbf{v}\|^2 = v_x^2 + v_y^2
B = 2(\mathbf{p}_0 \cdot \mathbf{v}) = 2(x_0 v_x + y_0 v_y)
C = \|\mathbf{p}_0\|^2 - R_{\text{eff}}^2 = x_0^2 + y_0^2 - R_{\text{eff}}^2

Since the ball starts inside, C < 0. The physical, forward-looking collision
time is the positive root: t_c = \frac{-B + \sqrt{B^2 - 4AC}}{2A}

3. Exact Reflection

At the collision position \mathbf{p}_c = \mathbf{p}_0 + \mathbf{v} \cdot t_c,
the surface normal vector pointing inward is:
\mathbf{n} = -\frac{\mathbf{p}_c}{\|\mathbf{p}_c\|}

The incoming velocity component parallel to the normal is
v_n = \mathbf{v} \cdot \mathbf{n}. The reflected velocity \mathbf{v}' is:
\mathbf{v}' = \mathbf{v} - (1 + e) v_n \mathbf{n} Where e is the coefficient of
restitution (elasticity).

  - e = 1.0: Perfectly elastic bounce.
  - e > 1.0: Velocity multiplier (the ball speeds up on every bounce, common in
    viral videos).

The remaining frame time is integrated using the new velocity:
\mathbf{p}_{\text{final}} = \mathbf{p}_c + \mathbf{v}' \cdot (dt - t_c)

## Audio Spectrum Design

To make the sound sequence harmonious, we map the angle of impact \theta
dynamically to a specific musical scale.

1.  Impact Angle Calculation: \theta = \text{atan2}(y_c, x_c) \in [-\pi, \pi]
2.  Scale Mapping: We map \theta to 3 octaves of a C-Major Pentatonic Scale (C,
    D, E, G, A) or A-Minor Pentatonic. Pentatonic scales prevent discordant
    harmonies, ensuring any sequence of bounces sounds pleasant.
3.  Synthesizer Implementation: We use an oscillator combined with a
    fast-attack, exponential-decay amplitude envelope. Adding a subtle second
    oscillator at twice the frequency (first overtone) mimics the natural
    acoustic dispersion of a struck metallic bar or bell.
