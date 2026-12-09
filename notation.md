# Notation and some definitions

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
* $\boldsymbol\tau$: torque; $\boldsymbol h=\mathbf J\bar\omega\,\hat{\boldsymbol\omega}$ is the angular momentum of a spinning rotor, with inertia $\mathbf J$ and spin speed $\bar\omega$.
* $\oplus$: composition of orientation estimates or increments; $\ominus$ denotes the inverse relative orientation or inverse composition. $k\in\mathbb N_0$ is a discrete time-step index and $\langle k\rangle$ labels its value.
* $\boldsymbol\xi_{\Delta}\langle k\rangle$ or ${}^{B}\boldsymbol\xi_{B\langle k+1\rangle}$: an incremental rotation over one time step.
* $m$: proof mass in an accelerometer; $x_m$ is its displacement, $x_b$ is the sensor-body displacement, $l_0$ is the spring's natural length, $d$ is spring extension, $F_s$ is spring force, and $g$ is local gravitational acceleration.
* $a^\#=a+g$: accelerometer output, including the sensed apparent acceleration due to gravity; ${}^{0}\boldsymbol a_B$ is body acceleration, or the gravitational acceleration vector, expressed in frame $\{0\}$.
* ${}^{0}\hat{\boldsymbol R}_B$, ${}^{0}\hat{\boldsymbol v}_B(t)$, ${}^{0}\hat{\boldsymbol p}_B(t)$: estimated body orientation, velocity, and position in frame $\{0\}$. Velocity and position are obtained by integrating acceleration once and twice, respectively.
* $D$: magnetic declination (variation); $I$: magnetic inclination (dip angle). ${}^{B}\boldsymbol m^\#$ is measured magnetic flux density in the body frame, ${}^{0}\boldsymbol m=B(\cos I,0,\sin I)^\top$ is the field in the local inertial frame, and $B$ is its flux-density magnitude.
* ${}^\mathrm{tn}\hat\gamma$: estimated true-heading yaw after correcting magnetic heading $\hat\gamma$ for declination.
* $s$: sensor scale factor; $b$: sensor bias or offset; $\varepsilon$: random sensor noise. A common sensor model is $x^\#=sx+b+\varepsilon$.
* $k_P>0$, $k_I>0$: proportional and integral gains in the explicit complementary filter.
* $\hat{\boldsymbol b}\langle k\rangle$: estimated gyroscope bias; $\boldsymbol\sigma_R\langle k\rangle$: orientation error from comparing predicted and measured reference vectors.
* ${}^{B}\boldsymbol v_i^\#\langle k\rangle$: measured $i$-th reference vector in the body frame; ${}^{B}\boldsymbol v_i\langle k\rangle=(\ominus{}^{0}\hat{\boldsymbol\xi}_{B\langle k\rangle})\cdot{}^{0}\boldsymbol v_i$ is its predicted body-frame direction. $k_i$ is the weight for that vector in the orientation-error sum.
* ${}^{0}\boldsymbol g$: gravitational acceleration vector in frame $\{0\}$ (for the convention used here, ${}^{0}\boldsymbol g=(0,0,g)^\top$); ${}^{0}\boldsymbol a^\#$ is the total measured acceleration due to gravity and motion.
* $\alpha,\beta,\gamma$: roll, pitch, and yaw angles in ZYX notation; $\hat\alpha,\hat\beta,\hat\gamma$ are their estimates. Sensor fusion uses $\boldsymbol\sigma_R=\sum k_i({}^{B}\boldsymbol v_i^\#\times{}^{B}\boldsymbol v_i)$ to correct orientation.

## Chapter 4

* For the bicycle model of a mobile wheeled robot, generalised coordinates are $\boldsymbol q = (x,y,\theta)\in\mathcal C$ where $\mathcal C\subset\mathbb R^2\times \mathbf S^1$ is the configuration space.
* Holonomic constraint: constraint on system that is a function of only coordinates and time $t$. This excludes velocity and any higher derivatives with respect to $t$.
* Holonomic system: a system in which all constraints are holonomic. Examples: pendulum, robotic arm, gantry crane. Nonexamples: segway, car. Don't need to know either velocities or order that each component moved.

