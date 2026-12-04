# Notation

## Chapter 2

* $[\cdot]_{\times}: \mathbb R\mapsto \mathfrak{so}(2), \mathbb R^3\mapsto \mathfrak{so}(3)$: maps a scalar/vector to its skew-symmetric matrix. $\vee(\cdot):\mathfrak{so}(2)\mapsto\mathbb R,\ \mathfrak{so}(3)\mapsto\mathbb R^3$ is the inverse (also written $\vee_\times$). `skew` and `vex` in the toolbox.
* Three-angle representation (eg Euler or Cardan angles): $\mathbf\Gamma=(\phi,\theta,\psi)\in(\mathbf S^1)^3$.
* $\mathrm{SO}(n)$: special orthogonal group; any rotation matrix $\mathbf R\in\mathrm{SO}(n)$ satisfies $\det\mathbf R=1$. Since $\mathrm{SO}(n)$ is a normal subgroup of $\mathrm O(n)$, it also satisfies $\mathbf R^\top\mathbf R=\mathbf I$. The group operation is matrix multiplication; it is non-abelian for $n>2$. 
* $\mathrm{SE}(n)$: special Euclidean group of rigid transformations that preserve handedness. In homogeneous coordinates, $\mathbf T=\begin{pmatrix}\mathbf R&\mathbf t\\\mathbf 0&1\end{pmatrix}$; $\mathfrak{se}(n)$ is its Lie algebra.
* ${}^{A}\mathbf T_{B}$: pose of frame $\{B\}$ relative to frame $\{A\}$; ${}^{A}\mathbf R_{B}$ and ${}^{A}\mathbf t_{B}$ are its rotation and translation. It maps homogeneous points by ${}^{A}\tilde{\mathbf p}={}^{A}\mathbf T_{B}\,{}^{B}\tilde{\mathbf p}$, where $\tilde{\mathbf p}=(\mathbf p,1)$.
* $\mathbf R_x(\theta),\mathbf R_y(\theta),\mathbf R_z(\theta)$: rotations by angle $\theta$ about the indicated coordinate axes. Euler angles use $(\phi,\theta,\psi)$ (often ZYZ); Cardan/RPY angles use $(\alpha,\beta,\gamma)=(\text{roll},\text{pitch},\text{yaw})$.
* $\hat{\mathbf v}$: unit rotation axis; $\theta$ is its rotation angle. $\theta\hat{\mathbf v}$ are exponential coordinates, with $\mathbf R=\exp(\theta[\hat{\mathbf v}]_\times)$.
* $\breve q=s+\mathbf v\in\mathbb H$: quaternion with scalar part $s$ and vector part $\mathbf v\in\mathbb R^3$. $\mathring q\in S^3$ denotes a unit quaternion; $q^*$ is its conjugate and $\circ$ denotes the Hamilton product. Unit quaternions double-cover 3D rotations: $\mathring q$ and $-\mathring q$ represent the same rotation.
* $\mathbf S\in\mathbb R^3$ (2D) or $\mathbb R^6$ (3D): twist coordinates; $[\mathbf S]\in\mathfrak{se}(n)$ and $\mathbf T=\exp([\mathbf S])$. A Chapter 2 3D twist is ordered $(\mathbf v,\boldsymbol\omega)$, where $\mathbf v$ is the screw-axis moment and $\boldsymbol\omega$ is parallel to the axis.
* $\mathcal C$: configuration space; $\mathbf q\in\mathcal C$ is a configuration and $N=\dim\mathcal C$ is the number of degrees of freedom. $\mathcal T$ denotes task space.

## Chapter 3

* ${}^{A}\boldsymbol\omega_{B}$: angular velocity of frame $\{B\}$ relative to $\{A\}$; ${}^{A}\mathbf v_{B}={}^{A}\dot{\mathbf t}_{B}$ is its linear velocity. The spatial velocity is ${}^{A}\boldsymbol\nu_{B}=({}^{A}\mathbf v_{B},{}^{A}\boldsymbol\omega_{B})\in\mathbb R^6$; this is sometimes called a twist, but differs from the Chapter 2 screw twist.
* $\mathbf J(\cdot)$: Jacobian/interaction matrix for transforming spatial velocities based on relative orientation. $\operatorname{Ad}(\mathbf T)$ is the adjoint matrix for transforming spatial velocities between rigidly attached frames.
* $\delta_t$: time step. $\mathbf R^\Delta$ and $\mathbf T^\Delta$ denote incremental rotation and pose; $\boldsymbol\delta=(\mathbf t^\Delta,\mathbf r^\Delta)\in\mathbb R^6$ is the corresponding small spatial displacement.
* $\mathbf f$: force; $\boldsymbol\tau$ or $\mathbf m$: torque/moment; $\mathbf w=(\mathbf f,\mathbf m)\in\mathbb R^6$ is a wrench. ${}^{B}\mathbf J_B$ denotes the rotational inertia tensor of body $B$.
* $\mathbf q(t)$: configuration trajectory; $\dot{\mathbf q}$ and $\ddot{\mathbf q}$ are its velocity and acceleration. $T$ denotes the trajectory duration.
* $\xi(s)=\sigma(\xi_0,\xi_1,s)$ interpolates between orientations, with $s\in[0,1]$ and endpoint values $\xi_0,\xi_1$. Slerp is spherical linear interpolation between unit quaternions.
* ${}^B\omega_B^\#$: for a triaxial gyroscope, this is the angular velocity vector measured in the body frame $\{B\}$, where $x^\#$ denotes a value of $x$ measured by a sensor.
* $\hat\xi$: the hat explicitly indicates estimation of orientation. Similarly for specific representations, $\hat R$ for a rotation matrix.
* ${}^B\mathbf a_B^\#$: for a triaxial accelerometer, this is the acceleration vector measured in the body frame $\{B\}$.
