## Contents

- **`Orbit_integrator_comparison.ipynb`**: a short list of numerical methods for integrating ODEs, and a comparison of them.
- **`Theory_part_2.pdf`**: theory carrying on from the last meeting.

You can also watch **videos 11–13 and 39–49** in the playlist shared in `Resources.md`, as they cover the same content. The PDF contains optional sections that are included in the videos.

## Tasks

The main task this week is to go through the material above and understand it.

### Extra theory tasks

1. Find a simple way to calculate **Feigenbaum’s constant**.
   > **Hint:** use the superstable nature of $x = 0.5$.
2. Take a look at the **bifurcation diagram of the Lorenz system**.
3. Research **stable manifolds** and **homoclinic bifurcation** in the Lorenz system.

### Extra coding tasks

1. Find the **period-doubling values of $r$** for the logistic map.
2. Generate the **bifurcation diagram of the Lorenz system**: plot the local maxima of $z$ against $r$, and make sure to discard the transients!
3. Plot **3D trajectories of the Lorenz system**. Try animating the path from an initial condition (you can use Manim if you know it, or Matplotlib works as well).