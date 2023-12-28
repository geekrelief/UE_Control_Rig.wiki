Research: http://www.cemyuksel.com/research/interpolating_curves/ A class of C2 interpolating splines as an alternative to B-Splines and Hermites
---
To setup the spine, the rig has as a function that calculates the inner control points of a B-Spline that goes through 4 points. The following explains how that's calculated by solving for $C_1, C_2$ where $D_0, D_1, D_2, D_3$ would be the positions of the bones. $C_0, C_3$ would match the positions of the $D_0, D_3$ bones, and $C_1, C_2$ map to the IK controls. In the Mannequin the number of bones is 4, if we change that then the calculation would need to change to calculate a different number of control points.

If you have 4 control points and 4 data points, and you want to fit a cubic B-spline curve through these points, you can set up a system of linear equations to determine the control points. The cubic B-spline curve can be represented as:

<p align="center">$P(u) = (1-u)^3 \cdot P_0 + 3u(1-u)^2 \cdot P_1 + 3u^2(1-u) \cdot P_2 + u^3 \cdot P_3$</p>

Let the 4 control points be $C_0, C_1, C_2, C_3$, and the 4 data points be $D_0, D_1, D_2, D_3$. The goal is to find the control points such that the B-spline curve passes through the given data points.

The system of equations can be set up by equating the B-spline curve to the corresponding data points:
<p align="center">
$P(u_0) = D_0$  <br/>
$P(u_1) = D_1$  <br/>
$P(u_2) = D_2$  <br/>
$P(u_3) = D_3$  <br/>
</p>

Here, $u_0, u_1, u_2, u_3$ are parameter values corresponding to the respective data points. For simplicity, you can use the parameter values $0, 1/3, 2/3, 1$ as mentioned in a previous example.

Now, substitute the B-spline curve equation into these equations:
<p align="center">
$(1-u_0)^3 \cdot C_0 + 3u_0(1-u_0)^2 \cdot C_1 + 3u_0^2(1-u_0) \cdot C_2 + u_0^3 \cdot C_3 = D_0$  <br/>
$(1-u_1)^3 \cdot C_0 + 3u_1(1-u_1)^2 \cdot C_1 + 3u_1^2(1-u_1) \cdot C_2 + u_1^3 \cdot C_3 = D_1$  <br/>
$(1-u_2)^3 \cdot C_0 + 3u_2(1-u_2)^2 \cdot C_1 + 3u_2^2(1-u_2) \cdot C_2 + u_2^3 \cdot C_3 = D_2$  <br/>
$(1-u_3)^3 \cdot C_0 + 3u_3(1-u_3)^2 \cdot C_1 + 3u_3^2(1-u_3) \cdot C_2 + u_3^3 \cdot C_3 = D_3$  <br/>
</p>

This system of equations can be solved to find the values of $C_0, C_1, C_2, C_3$, which are the control points for the cubic B-spline that passes through the given data points.

Note: The specific parameter values and degree of the B-spline may vary based on your requirements. Adjust them accordingly in the equations.

For an arbitrary number of points (from chatgpt):
There are algorithms to generalize the calculation of control points for a B-spline that passes through an arbitrary number of data points. One common approach is to use the least-squares fitting method. The idea is to formulate the problem as a least-squares optimization, where you seek to minimize the squared differences between the B-spline curve and the given data points.

Here's a general algorithm for fitting a B-spline through an arbitrary number of data points:

1. **Input:**
   - Set of data points: $D_0, D_1, \ldots, D_n$.
   - Degree of the B-spline: $k$ (commonly cubic, $k=3$).
   - Knot vector: $(t_0, t_1, \ldots, t_m\)$ (you may use uniform knots).

2. **Set Up Linear System:**
   - For each data point $D_i$, set up an equation in terms of the B-spline curve:
     $$P(u_i) = \sum_{j=0}^{n} N(j, k, u_i) \cdot C_j$$
     where $N(j, k, u_i)$ is the B-spline basis function for control point $C_j$.
   - This results in a system of linear equations.

3. **Least-Squares Solution:**
   - Formulate the least-squares problem to minimize the sum of squared differences between the data points and the B-spline curve:
     $$\text{minimize} \sum_{i=0}^{n} \left\| P(u_i) - D_i \right\|^2$$
   - Solve this least-squares problem to obtain the values of the control points $C_0, C_1, \ldots, C_n$.

4. **Construct B-Spline Curve:**
   - Use the obtained control points and the knot vector to define the B-spline curve:
     $$P(u) = \sum_{j=0}^{n} N(j, k, u) \cdot C_j$$

This algorithm can be implemented using numerical optimization techniques, such as the Gauss-Newton method or the Levenberg-Marquardt algorithm, to solve the least-squares problem. Many numerical computing libraries provide tools for solving such optimization problems.

The key is to generalize the basis functions and coefficients for an arbitrary number of control points based on the desired degree of the B-spline. This way, the algorithm can handle different numbers of data points while ensuring a smooth fit through the least-squares approach.nts while ensuring a smooth fit through the least-squares approach.