# 🌀 Aizawa Attractor Visualization

This project provides an interactive, real-time visualization of the Aizawa Attractor, a system of three coupled, non-linear ordinary differential equations. It uses WebGL (via Three.js) to render the attractor's path in 3D space and includes a user interface for visualizing and adjusting the system's parameters.

## 🔬 Mathematical Formulation

The Aizawa Attractor is defined by the following system of equations, where the rates of change for $x$, $y$, and $z$ over time $t$ are given:

$$
\begin{aligned}
\frac{dx}{dt} &= (z - b)\,x - d\,y \\
\frac{dy}{dt} &= d\,x + (z - b)\,y \\
\frac{dz}{dt} &= c + a z - \\frac{z^3}{3} - (x^2+y^2)(1 + e z) + f z x^3
\end{aligned}
$$

These equations describe the evolution of a point $(x(t), y(t), z(t))$ through 3D space, often resulting in complex, fractal-like structures (strange attractors).

### Adjustable Parameters

The behavior of the attractor is highly dependent on six tunable parameters:

*   **\(a\)**: Controls the linear dependence of $dz/dt$ on $z$.
*   **\(b\)**: Acts as a shifting influence in the $x$ and $y$ equations.
*   **\(c\)**: An offset constant influencing the overall $z$ dynamics.
*   **\(d\)**: Controls the coupling strength between $x$ and $y$ movements.
*   **\(e\)**: Determines the non-linear dependency on the $x^2+y^2$ radial term.
*   **\(f\)**: Controls a higher-order coupling term involving $z$ and $x^3$.

## ✨ Features

*   **3D Visualization**: Uses Three.js (WebGL) for highly performant rendering of the attractor in a large 3D environment.
*   **Interactive Controls**: Sliders allow real-time modification of all key parameters $(a, b, c, d, e, f)$, immediately demonstrating how parameter changes affect the attractor's shape.
*   **Aligned Equations**: The primary equations are displayed using MathJax with LaTeX alignment for crystal-clear mathematical presentation.
*   **Following Sphere**: A glowing sphere tracks the current position of the simulation state, providing an intuitive visual guide to the system's real-time evolution.
*   **Performance**: Utilizes Runge-Kutta 4th Order (RK4) integration for stable and accurate time-stepping of the differential equations.

## 🚀 Getting Started

### Prerequisites

You need a modern web browser (Chrome, Firefox, etc.) to run this visualization.

### Project Structure (Conceptual)

*   `index.html`: Main entry point containing the structure, styling, and JavaScript logic for the simulation.

### How to Run

1.  **Clone the Repository:** (Assuming the project structure is ready)
    ```bash
    git clone <repository-url>
    cd aizawa-attractor
    ```
2.  **Open in Browser:** Open the `index.html` file directly in your web browser.

The simulation will initialize automatically using default parameters and start drawing the path.

### Interaction

*   **Adjust Parameters**: Use the sliders in the bottom panel to change $(a, b, c, d, e, f)$. The simulation will adapt in real-time.
*   **Reset View**: The "Reset View" button resets the camera and simulation focus to the origin $(0, 0, 0)$.
*   **Clear Trail**: The "Clear Trail" button erases the historical point cloud, allowing you to restart the path visualization without reloading the page.
*   **Camera Controls**: Use the mouse/touch gestures (Pinch to Zoom, Drag to Orbit) to explore the attractor from any angle.

## 🛠️ Technical Deep Dive

### Simulation Core

The simulation uses the Runge-Kutta 4th Order (RK4) method to approximate the solution to the system of ODEs.
*   **Time Step**: Implemented with a fixed time step ($\Delta t = 0.0075$).
*   **Data Structure**: The path is stored as a dynamic buffer geometry, efficiently updating the trail and point cloud in every frame.

### Rendering Pipeline

The visualization employs a dual-renderer strategy:

1.  **`THREE.WebGLRenderer`**: Handles the 3D scene (attractor, axes, grid, point cloud).
2.  **`THREE.CSS2DRenderer`**: Handles the 2D overlay elements (Titles, Parameter Labels, Status text) ensuring they remain visually locked to the camera view.

