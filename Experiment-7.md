
# Experiment 7

# Evaluating Surface Integrals Using Stokes' Theorem

## 1. Aim

To evaluate the surface integral of the curl of a vector field using Stokes' theorem and visualize the given surface and vector field using Python.

## 2. Theory

Stokes' theorem establishes a relationship between the surface integral of the curl of a vector field over a surface and the line integral of the vector field along the closed boundary curve of that surface.

If $\vec{F}$ is a continuously differentiable vector field defined over an oriented surface $S$ bounded by a closed curve $C$, then Stokes' theorem is given by:

```math
\iint_S (\nabla \times \vec{F})\cdot \hat{n}\,dS
=
\oint_C \vec{F}\cdot d\vec{r}
```

where:

- $\vec{F}$ is the given vector field.
- $\nabla \times \vec{F}$ represents the curl of the vector field.
- $S$ is the oriented surface.
- $C$ is the closed boundary curve of the surface.
- $\hat{n}$ is the unit normal vector to the surface.
- $dS$ is the surface area element.

The curl of a vector field $\vec{F}=P\hat{i}+Q\hat{j}+R\hat{k}$ is defined as:

```math
\nabla \times \vec{F}
=
\begin{vmatrix}
\hat{i} & \hat{j} & \hat{k}\\
\frac{\partial}{\partial x} &
\frac{\partial}{\partial y} &
\frac{\partial}{\partial z}\\
P & Q & R
\end{vmatrix}
```

For a parametrized surface $\vec{r}(u,v)$, the normal vector is obtained using the cross product of its partial derivatives:

```math
\vec{n}
=
\frac{\partial \vec{r}}{\partial u}
\times
\frac{\partial \vec{r}}{\partial v}
```

In this experiment, the surface is the part of the plane:

```math
z=1-x-y
```

lying in the first octant. The surface is parametrized as:

```math
\vec{r}(u,v)=(u,v,1-u-v)
```

where $0\leq u\leq 1$ and $0\leq v\leq 1-u$.

Stokes' theorem is widely used in electromagnetism, fluid mechanics and the study of circulation in vector fields.

## 3. Algorithm

1. Import the required Python libraries: SymPy, NumPy and Matplotlib.
2. Define the symbolic variables $x$, $y$ and $z$ using SymPy.
3. Define the given vector field.
4. Calculate the curl of the vector field using partial differentiation.
5. Define the surface equation $z=1-x-y$.
6. Parametrize the surface using two parameters $u$ and $v$.
7. Calculate the partial derivatives of the position vector with respect to $u$ and $v$.
8. Determine the normal vector by taking the cross product of the partial derivatives.
9. Calculate the dot product of the curl and the normal vector.
10. Evaluate the surface integral over the specified region using SymPy.
11. Generate a numerical grid using NumPy and visualize the surface using Matplotlib.
12. Evaluate the vector field at the grid points and display it using a 3D quiver plot.
13. Repeat the procedure for the application problem using the given vector potential.

## 4. Case

Evaluate the surface integral of the curl of the vector field:

```math
\vec{F}(x,y,z)=(y,z,x)
```

over the surface $S$, which is the part of the plane $z=1-x-y$ in the first octant, using Stokes' theorem.

### Solution

### Python Code

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Define the variables
x, y, z = sp.symbols('x y z')

# Define the vector field components
F = sp.Matrix([y, z, x])

# Define the surface z = 1 - x - y
z_surf = 1 - x - y

# Define the parametrization of the surface using u and v
u, v = sp.symbols('u v')
param_x = u
param_y = v
param_z = 1 - u - v

# Compute the curl of F
curl_F = sp.Matrix([
    sp.diff(F[2], y) - sp.diff(F[1], z),
    sp.diff(F[0], z) - sp.diff(F[2], x),
    sp.diff(F[1], x) - sp.diff(F[0], y)
])

# Parametrize the surface
r = sp.Matrix([param_x, param_y, param_z])

# Compute the partial derivatives of the parametrization
r_u_diff = r.diff(u)
r_v_diff = r.diff(v)

# Compute the normal vector to the surface
normal_vector = r_u_diff.cross(r_v_diff)

# Compute the dot product of the curl and the normal vector
integrand = curl_F.dot(normal_vector)

# Compute the surface integral over the region D
# in the uv-plane
integral_uv = sp.integrate(
    integrand,
    (v, 0, 1 - u),
    (u, 0, 1)
)

integral_uv
```

### Visualization

```python
# Define the vector field components
def F(x, y, z):
    return np.array([y, z, x])

# Define the grid for the surface
u_vals = np.linspace(0, 1, 20)
v_vals = np.linspace(0, 1, 20)
U, V = np.meshgrid(u_vals, v_vals)

X = U.copy()
Y = V.copy()
Z = 1 - U - V

# Mask the values that are out of the first octant
mask = (U + V > 1)
X[mask] = np.nan
Y[mask] = np.nan
Z[mask] = np.nan

# Create the 3D plot
fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')

# Plot the surface
ax.plot_surface(
    X, Y, Z,
    color='lightblue',
    alpha=0.6,
    edgecolor='w',
    linewidth=0.5
)

# Create a grid for the vector field arrows
x_vals = np.linspace(0, 1, 10)
y_vals = np.linspace(0, 1, 10)
X, Y = np.meshgrid(x_vals, y_vals)
Z = 1 - X - Y

# Mask the values that are out of the first octant
mask = (X + Y > 1)
X[mask] = np.nan
Y[mask] = np.nan
Z[mask] = np.nan

# Compute the vector field components at the grid points
U, V, W = F(X, Y, Z)

# Plot the vector field arrows
ax.quiver(
    X, Y, Z, U, V, W,
    length=0.1,
    normalize=True,
    color='r'
)

# Add labels and title
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('Surface and Vector Field')

plt.show()
```

## 5. Application Problem

In an electromagnetic field, the magnetic vector potential is given by:

```math
\vec{A}(x,y,z)=(z,x,y)
```

Let $S$ be the part of the plane $z=1-x-y$ lying in the first octant.

- Use Stokes' theorem to evaluate:

```math
\iint_S (\nabla \times \vec{A})\cdot \vec{n}\,dS
```

- Visualize the surface and the vector field $\vec{A}$ on it.

### Python Code

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Define the variables
x, y, z = sp.symbols('x y z')

# Define the vector field components
A = sp.Matrix([z, x, y])

# Define the surface z = 1 - x - y
z_surf = 1 - x - y

# Define the parametrization of the surface using u and v
u, v = sp.symbols('u v')
param_x = u
param_y = v
param_z = 1 - u - v

# Compute the curl of A
curl_A = sp.Matrix([
    sp.diff(A[2], y) - sp.diff(A[1], z),
    sp.diff(A[0], z) - sp.diff(A[2], x),
    sp.diff(A[1], x) - sp.diff(A[0], y)
])

# Parametrize the surface
r = sp.Matrix([param_x, param_y, param_z])

# Compute the partial derivatives of the parametrization
r_u_diff = r.diff(u)
r_v_diff = r.diff(v)

# Compute the normal vector to the surface
normal_vector = r_u_diff.cross(r_v_diff)

# Compute the dot product of the curl and the normal vector
integrand = curl_A.dot(normal_vector)

# Compute the surface integral over the region D
# in the uv-plane
integral_uv = sp.integrate(
    integrand,
    (v, 0, 1 - u),
    (u, 0, 1)
)

integral_uv
```

### Visualization

```python
# Define the vector field components
def A(x, y, z):
    return np.array([z, x, y])

# Define the grid for the surface
u_vals = np.linspace(0, 1, 20)
v_vals = np.linspace(0, 1, 20)
U, V = np.meshgrid(u_vals, v_vals)

X = U.copy()
Y = V.copy()
Z = 1 - U - V

# Mask the values that are out of the first octant
mask = (U + V > 1)
X[mask] = np.nan
Y[mask] = np.nan
Z[mask] = np.nan

# Create the 3D plot
fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')

# Plot the surface
ax.plot_surface(
    X, Y, Z,
    color='lightblue',
    alpha=0.6,
    edgecolor='w',
    linewidth=0.5
)

# Create a grid for the vector field arrows
x_vals = np.linspace(0, 1, 10)
y_vals = np.linspace(0, 1, 10)
X, Y = np.meshgrid(x_vals, y_vals)
Z = 1 - X - Y

# Mask the values that are out of the first octant
mask = (X + Y > 1)
X[mask] = np.nan
Y[mask] = np.nan
Z[mask] = np.nan

# Compute the vector field components at the grid points
U, V, W = A(X, Y, Z)

# Plot the vector field arrows
ax.quiver(
    X, Y, Z, U, V, W,
    length=0.1,
    normalize=True,
    color='r'
)

# Add labels and title
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('Surface $z = 1 - x - y$ and Vector Field')

plt.show()
```

## 6. Result and Discussion

The surface integrals of the curl of the given vector fields were successfully evaluated using Stokes' theorem. The corresponding surfaces and vector fields were visualized using Python, demonstrating the relationship between surface integrals and line integrals along closed boundary curves.

Google Colab File: [Colab File](https://colab.research.google.com/drive/1ZfCsNkjVX9BZ4np3y978wmj-pwtexlYn)
