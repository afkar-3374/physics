# Projection of Uniform Circular Motion on a Diameter  
## Slider-Based Visualization using Python

---

## Aim
To show that **Simple Harmonic Motion (SHM)** can be obtained as the **projection of a particle executing Uniform Circular Motion (UCM)** on a diameter of a circle, using a **slider-controlled Python visualization**.

---

## Theory

Consider a particle **P** moving uniformly along a circle of radius **A**.

- Centre of the circle: **O**
- Horizontal diameter: **XX′**
- Vertical diameter: **YY′**
- Angular position of particle: **θ**

Coordinates of the particle:
\[
P(A\cos\theta,\; A\sin\theta)
\]

Let:
- **M** be the foot of the perpendicular from **P** to **XX′**
- **N** be the projection of **P** on **YY′**

Then:
\[
OM = A\cos\theta = x
\]
\[
ON = A\sin\theta = y
\]

As the particle moves uniformly along the circle, the projection **N** moves up and down along **YY′**, executing **Simple Harmonic Motion**.

---

## Diagram Description (as per notebook)

- **X, X′** – Ends of horizontal diameter  
- **Y, Y′** – Ends of vertical diameter  
- **O** – Centre of the circle  
- **P** – Particle on the circle  
- **M** – Foot of perpendicular from P to XX′  
- **N** – Projection of P on YY′  
- **OP** – Radius of the circle  
- **θ** – Angle between OP and +X-axis  
- **x** – Displacement along XX′  
- **y** – Displacement along YY′  

Perpendiculars drawn:
- \( PM \perp XX′ \)
- \( PN \perp YY′ \)

---

## Python Code (Slider Controlled)

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider

# Radius
A = 5

# Create figure
fig, ax = plt.subplots(figsize=(7, 7))
plt.subplots_adjust(bottom=0.2)

ax.set_xlim(-6, 6)
ax.set_ylim(-6, 6)
ax.set_aspect('equal')
ax.grid(True)

# Draw circle
theta_circle = np.linspace(0, 2*np.pi, 400)
ax.plot(A*np.cos(theta_circle), A*np.sin(theta_circle))

# Draw diameters
ax.plot([-A, A], [0, 0], 'k--')   # XX'
ax.plot([0, 0], [-A, A], 'k--')   # YY'

# Static labels
ax.text(A+0.2, 0, "X")
ax.text(-A-0.6, 0, "X'")
ax.text(0, A+0.2, "Y", ha='center')
ax.text(0, -A-0.6, "Y'", ha='center')
ax.text(0.1, -0.3, "O")

# Dynamic points
P, = ax.plot([], [], 'bo', markersize=8)
M, = ax.plot([], [], 'ko', markersize=4)
N, = ax.plot([], [], 'ro', markersize=6)

# Lines
PM, = ax.plot([], [], 'b--')   # Vertical projection
PN, = ax.plot([], [], 'r--')   # Horizontal projection
OP, = ax.plot([], [], 'g-')    # Radius
theta_arc, = ax.plot([], [], 'g')

# Labels
lP = ax.text(0, 0, "P")
lM = ax.text(0, 0, "M")
lN = ax.text(0, 0, "N")
lx = ax.text(0, 0, "x")
ly = ax.text(0, 0, "y")
lA = ax.text(0, 0, "A")
lθ = ax.text(0, 0, r"$\theta$")

# Update function
def update(theta):
    px = A * np.cos(theta)
    py = A * np.sin(theta)

    P.set_data([px], [py])
    M.set_data([px], [0])
    N.set_data([0], [py])

    PM.set_data([px, px], [py, 0])
    PN.set_data([px, 0], [py, py])
    OP.set_data([0, px], [0, py])

    lP.set_position((px+0.1, py+0.1))
    lM.set_position((px+0.1, -0.3))
    lN.set_position((0.1, py+0.1))

    lx.set_position((px/2, -0.4))
    ly.set_position((-0.4, py/2))
    lA.set_position((px/2, py/2))

    arc = np.linspace(0, theta, 50)
    theta_arc.set_data(0.8*np.cos(arc), 0.8*np.sin(arc))
    lθ.set_position((0.9*np.cos(theta/2), 0.9*np.sin(theta/2)))

    fig.canvas.draw_idle()

# Slider
ax_slider = plt.axes([0.2, 0.05, 0.6, 0.03])
theta_slider = Slider(
    ax_slider,
    r'$\theta$ (radians)',
    0,
    2*np.pi,
    valinit=0
)

theta_slider.on_changed(update)

# Initial draw
update(0)

plt.title("Projection of Uniform Circular Motion on a Diameter")
plt.show()
