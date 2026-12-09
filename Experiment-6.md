

# Experiment 6

# Evaluate Line Integrals Using Green's Theorem

## 1. Aim

To evaluate line integrals of vector fields using Green's theorem and visualize the vector fields and the corresponding regions of integration using Python.

## 2. Theory

Green's theorem establishes a relationship between a line integral around a positively oriented, simple closed curve and a double integral over the plane region enclosed by the curve.

Let the vector field be:

```math
\vec{F}(x,y)=P(x,y)\hat{i}+Q(x,y)\hat{j}
```

If $C$ is a positively oriented, simple closed curve enclosing a region $D$, then Green's theorem is given by:

```math
\oint_C P\,dx+Q\,dy
=
\iint_D
\left(
\frac{\partial Q}{\partial x}
-
\frac{\partial P}{\partial y}
\right)dA
```

Here,

- $P(x,y)$ and $Q(x,y)$ are the components of the vector field.
- $C$ is the closed boundary curve.
- $D$ is the region enclosed by the curve.
- $dA$ represents the area element.

For circular regions, polar coordinates can be used to simplify the double integral:

```math
x=r\cos\theta,\qquad y=r\sin\theta
```

```math
dA=r\,dr\,d\theta
```

Green's theorem is useful in calculating circulation around closed curves without directly evaluating the line integral. It also has applications in fluid flow, aerodynamics and other physical systems.

## 3. Algorithm

1. Import the required Python libraries: SymPy, NumPy and Matplotlib.
2. Define the symbolic variables $x$ and $y$.
3. Define the vector field components $P(x,y)$ and $Q(x,y)$.
4. Calculate the partial derivatives using SymPy.
5. Compute the integrand:

   ```math
   \frac{\partial Q}{\partial x}
   -
   \frac{\partial P}{\partial y}
   ```

6. Identify the region enclosed by the given closed curve.
7. Convert the integrand into polar coordinates wherever required.
8. Evaluate the double integral over the specified region using SymPy.
9. Define a numerical grid and calculate the vector field components using NumPy.
10. Visualize the vector field, boundary curve and enclosed region using Matplotlib.
11. Interpret the calculated line integral and the corresponding graphical representation.

## 4. Case

Evaluate the line integral of the vector field

```math
\vec{F}(x,y)=(x^2-y,\ x+y^2)
```

along the positively oriented unit circle $C$ defined by

```math
x^2+y^2=1
```

using Green's theorem.

### Python Code

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the variables
x, y = sp.symbols('x y')

# Define the vector field components
P = x**2 - y
Q = x + y**2

# Compute the partial derivatives
dQ_dx = sp.diff(Q, x)
dP_dy = sp.diff(P, y)

# Apply Green's theorem: double integral of (dQ/dx - dP/dy) over the region D
integrand = dQ_dx - dP_dy

# Define the region D: the unit disk x^2 + y^2 <= 1
# We will use polar coordinates to simplify the integral

r, theta = sp.symbols('r theta')
x_polar = r * sp.cos(theta)
y_polar = r * sp.sin(theta)

# Change of variables: integrand in polar coordinates
integrand_polar = integrand.subs({x: x_polar, y: y_polar}) * r

# Define the limits for r and theta
r_limits = (r, 0, 1)
theta_limits = (theta, 0, 2 * sp.pi)

# Compute the double integral in polar coordinates
area_integral = sp.integrate(integrand_polar, r_limits, theta_limits)

# Display the result
area_integral
```

### Visualization

```python
# Define the vector field components
def P(x, y):
    return x**2 - y

def Q(x, y):
    return x + y**2

# Create a grid of points
x_vals = np.linspace(-1.5, 1.5, 20)
y_vals = np.linspace(-1.5, 1.5, 20)
X, Y = np.meshgrid(x_vals, y_vals)

# Compute the vector field at grid points
U = P(X, Y)
V = Q(X, Y)

# Define the unit circle
theta = np.linspace(0, 2*np.pi, 100)
x_circle = np.cos(theta)
y_circle = np.sin(theta)

# Plot the vector field
plt.figure(figsize=(8, 8))
plt.quiver(X, Y, U, V, color='blue', alpha=0.5)

# Plot the unit circle
plt.plot(x_circle, y_circle, color='red', linewidth=2, label='Unit Circle')

# Shade the area inside the unit circle
plt.fill(x_circle, y_circle, 'red', alpha=0.2)

# Add labels and legend
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Vector Field and Unit Circle')
plt.axhline(0, color='black',linewidth=0.5)
plt.axvline(0, color='black',linewidth=0.5)
plt.grid(color='gray', linestyle='--', linewidth=0.5)
plt.legend()
plt.axis('equal')
plt.show()
```

## 5. Applications

### 5.1 Application Problem

Consider an airflow over a flat plate in a plane, such as in an aerodynamic testing scenario for aircraft wings or flat surfaces. The velocity field of the airflow is given by:

```math
\vec{F}(x,y)=(-y,x)
```

Determine the circulation of this airflow around an elliptical loop with semi-major axis $a$ and semi-minor axis $b$, defined by:

```math
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
```

Understanding this circulation helps in analyzing the aerodynamic properties and the effects of airflow patterns around such shapes, which is crucial for optimizing designs and improving performance.

### Python Code

```python
# Define the variables
x, y = sp.symbols('x y')

# Define the vector field components
P = -y
Q = x

# Compute the partial derivatives
dQ_dx = sp.diff(Q, x)
dP_dy = sp.diff(P, y)

# Apply Green's theorem: double integral of (dQ/dx - dP/dy) over the region D
integrand = dQ_dx - dP_dy

integrand
```

### Evaluation of the Double Integral

```python
# Define the region D: the elliptical region x^2/a^2 + y^2/b^2 <= 1
# Since integrand is 2, the value of the double integral becomes 2*area of the ellipse
# Let a=3 and b=4. Then area of the ellipse is pi*a*b=12*pi

a = 3
b = 4
Area_ellipse = sp.pi*a*b

# Compute the double integral
circulation = integrand * Area_ellipse

# Display the result
circulation
```

### Visualization

```python
# Define the vector field components
def P(x, y):
    return -y

def Q(x, y):
    return x

# Create a grid of points
x_vals = np.linspace(-5, 5, 20)
y_vals = np.linspace(-5, 5, 20)
X, Y = np.meshgrid(x_vals, y_vals)

# Compute the vector field at grid points
U = P(X, Y)
V = Q(X, Y)

# Define the ellipse
theta = np.linspace(0, 2*np.pi, 100)
x_ellipse = 3*np.cos(theta)
y_ellipse = 4*np.sin(theta)

# Plot the vector field
plt.figure(figsize=(8, 8))
plt.quiver(X, Y, U, V, color='blue', alpha=0.5)

# Plot the ellipse
plt.plot(x_ellipse, y_ellipse, color='red', linewidth=2, label='Ellipse')

# Shade the area inside the ellipse
plt.fill(x_ellipse, y_ellipse, 'red', alpha=0.2)

# Add labels and legend
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Vector Field and Ellipse')
plt.axhline(0, color='black',linewidth=0.5)
plt.axvline(0, color='black',linewidth=0.5)
plt.grid(color='gray', linestyle='--', linewidth=0.5)
plt.legend()
plt.axis('equal')
plt.show()
```

### 5.2 Application Problem

Evaluate the line integral of the vector field

```math
\vec{F}(x,y)=(y^2-x,\ x^2+y)
```

along the positively oriented circle

```math
C:x^2+y^2=4
```

using Green's theorem.

### Python Code

```python
import sympy as sp

# Define variables
x, y = sp.symbols('x y')

# Define vector field
P = y**2 - x
Q = x**2 + y

# Compute partial derivatives
dQ_dx = sp.diff(Q, x)
dP_dy = sp.diff(P, y)

# Green's theorem integrand
integrand = dQ_dx - dP_dy

# Convert to polar coordinates
r, theta = sp.symbols('r theta')
x_polar = r * sp.cos(theta)
y_polar = r * sp.sin(theta)

integrand_polar = integrand.subs({x: x_polar, y: y_polar}) * r

# Limits: circle of radius 2
area_integral = sp.integrate(
    integrand_polar,
    (r, 0, 2),
    (theta, 0, 2*sp.pi)
)

area_integral
```

### Visualization

```python
import numpy as np
import matplotlib.pyplot as plt

# Define vector field
def P(x, y):
    return y**2 - x

def Q(x, y):
    return x**2 + y

# Grid
x_vals = np.linspace(-2.5, 2.5, 20)
y_vals = np.linspace(-2.5, 2.5, 20)
X, Y = np.meshgrid(x_vals, y_vals)

U = P(X, Y)
V = Q(X, Y)

# Circle of radius 2
theta = np.linspace(0, 2*np.pi, 200)
x_circle = 2 * np.cos(theta)
y_circle = 2 * np.sin(theta)

# Plot
plt.figure(figsize=(8, 8))
plt.quiver(X, Y, U, V, color='blue', alpha=0.5)

plt.plot(x_circle, y_circle, color='red', linewidth=2, label='x² + y² = 4')
plt.fill(x_circle, y_circle, 'red', alpha=0.2)

plt.xlabel('X')
plt.ylabel('Y')
plt.title('Vector Field and Circular Region')
plt.axhline(0, color='black', linewidth=0.5)
plt.axvline(0, color='black', linewidth=0.5)
plt.grid(True, linestyle='--', alpha=0.6)
plt.legend()
plt.axis('equal')
plt.show()
```

## 6. Result and Discussion

The line integrals were successfully evaluated using Green's theorem. The corresponding vector fields and enclosed regions were visualized using Python, demonstrating the relationship between line integrals and double integrals over a plane region.

Google Colab File: [Colab File](https://colab.research.google.com/drive/1Qp8YW5uNBxgA_OxZO8qN794wCk-51zHQ)
