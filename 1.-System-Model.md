# System Model

This page provides a standalone reference for the Clockwork system model. It covers the orbital mechanics underlying the simulation, the paper's formal provisioning model (Eqs. 1–6), and the evaluation configuration. Every equation here either appears in the paper or is implemented in the codebase; nothing is invented.

The presentation builds from first principles: a single satellite, then an orbital plane, then a full constellation, then the service and provisioning model on top.

## 1. A Single Satellite

### 1.1 Circular Orbit

A satellite in a circular orbit at altitude $h$ above Earth has orbital radius:

$$a = R_E + h$$

Its angular rate around the Earth (mean motion) is:

$$n = \sqrt{\frac{\mu}{a^3}} \quad \text{[rad/s]}$$

The satellite's angular position along its orbit at time $t$ is the **argument of latitude**:

$$u(t) = u_0 + n t$$

where $u_0$ is the argument of latitude at epoch ($t = 0$).

### 1.2 Position in the Inertial Frame

The satellite's position vector $\mathbf{r}(t)$ in the Earth-centered inertial (ECI) frame is determined by its argument of latitude $u$, the right ascension of the ascending node $\Omega$, and the orbital inclination $i$:

$$\mathbf{r}(t) = a \begin{pmatrix} \cos u \cos \Omega - \sin u \cos i \sin \Omega \\ \cos u \sin \Omega + \sin u \cos i \cos \Omega \\ \sin u \sin i \end{pmatrix}$$

This is the standard rotation from the perifocal frame for a circular orbit with argument of perigee $\omega = 0$.

**Code:** `src/substrate/walker.py` — `Walker.position(p, s, t)`.

### 1.3 Earth Rotation and Ground Subpoint

The area of interest (AoI) is fixed to the rotating Earth. To determine which satellites are above the AoI at time $t$, positions are transformed from ECI to the Earth-centered Earth-fixed (ECEF) frame by rotating around the $z$-axis:

$$\mathbf{r}_\mathrm{ECEF}(t) = R_z(-\omega_E t) \, \mathbf{r}_\mathrm{ECI}(t)$$

where $\omega_E = 7.2921159 \times 10^{-5}$ rad/s is Earth's sidereal rotation rate, and:

$$R_z(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix}$$

The sub-satellite point is the projection onto Earth's surface:

$$\mathrm{lat} = \arcsin\left(\frac{z}{|\mathbf{r}|}\right), \qquad \mathrm{lon} = \mathrm{atan2}(y, x) - \omega_E t$$

The longitude subtraction converts inertial longitude to geographic longitude.

**Code:** `src/substrate/dynamics.py` — `ground_subpoint()`; `src/substrate/visibility.py` — `sat_ecef_km()`.

## 2. An Orbital Plane

An orbital plane contains $N_y$ satellites evenly spaced in argument of latitude. Satellite $s \in \{0, \ldots, N_y - 1\}$ in plane $p$ has initial argument of latitude:

$$u_0(p, s) = \frac{2\pi s}{N_y} + \frac{2\pi F p}{N_x N_y}$$

where $F$ is the Walker phasing factor (controls the relative offset between planes).

### 2.1 Intra-Plane Links

Adjacent satellites in a plane are connected by inter-satellite links (ISLs), forming a ring. The chord distance between neighbors is:

$$d_\mathrm{intra} = 2a \sin\left(\frac{\pi}{N_y}\right)$$

**Code:** `src/substrate/walker.py` — `Walker.intra_plane_hop_km()`.

## 3. The Constellation

### 3.1 Walker Parameterization

A Walker constellation is a set of $N_x$ orbital planes, each containing $N_y$ satellites, at a common altitude $h$ and inclination $i$. The planes are spread in right ascension of the ascending node (RAAN):

$$\Omega(p) = \frac{\Omega_\mathrm{span} \cdot p}{N_x}, \qquad p = 0, \ldots, N_x - 1$$

The RAAN spread $\Omega_\mathrm{span}$ determines the constellation topology.

### 3.2 Star and Delta Topologies

| | Star (Type I) | Delta (Type II) |
|---|---|---|
| RAAN spread $\Omega_\mathrm{span}$ | $\pi$ | $2\pi$ |
| Topology | Cylinder with counter-rotating seam | Torus (no seam) |
| Coverage | Full latitude | Capped at inclination |

### 3.3 Inter-Plane Links and the Seam

Adjacent planes are connected by ISLs between same-index satellites: $(p, s) \leftrightarrow ((p+1) \bmod N_x, s)$. The chord distance at the equator is:

$$d_\mathrm{inter} = 2a \sin\left(\frac{\Delta\Omega}{2}\right), \qquad \Delta\Omega = \frac{\Omega_\mathrm{span}}{N_x}$$

**Star topology exception:** the link between plane $N_x - 1$ and plane $0$ is dropped. These planes are separated by the full RAAN spread and counter-rotate, making a permanent link impractical. This creates a **seam** — a gap in the +Grid that forces cross-seam paths through the long way around.

**Delta topology:** wraps around (torus). No seam.

Each satellite thus has four ISL neighbors: two intra-plane and two inter-plane (except at the Star seam).

### 3.4 ISL Propagation

ISL propagation time is the Euclidean distance divided by the speed of light (laser ISL, vacuum propagation):

$$d_t(s, s') = \frac{|\mathbf{r}_s(t) - \mathbf{r}_{s'}(t)|}{c}$$

Shortest paths on the ISL graph are computed by Dijkstra with propagation time as edge weight. The ISL transmission rate is $r_\mathrm{ISL}$.

**Code:** `src/substrate/walker.py` — `hop_ms()`, `links()`; `src/substrate/graph.py` — `build_graph()`, `shortest_path_ms()`.

### 3.5 Repeat-Ground-Track Altitude

Clockwork places each shell at an altitude where the constellation returns to the same ground-track geometry after one sidereal day $T = 86{,}164.0905$ s. For a shell completing $R$ revolutions per sidereal day, the orbital period is $T/R$ and the altitude follows from Kepler's third law:

$$a = \left(\frac{\mu (T/R)^2}{4\pi^2}\right)^{1/3}, \qquad h = a - R_E$$

This periodicity is the foundation of Clockwork: the provisioning problem repeats every sidereal day, so a cyclic schedule suffices.

**Code:** `src/lab/cycle.py` — `repeat_track_altitude_km()`.

### 3.6 Planning Cycle

The planning cycle is one sidereal day. The cycle is discretized into $N$ evenly spaced snapshots:

$$t_j = \frac{(j-1) \cdot T}{N}, \qquad j = 1, \ldots, N$$

**Code:** `src/lab/cycle.py` — `epochs()`, `grid()`.

## 4. Visibility and Access

### 4.1 Ground Point

The AoI is represented as an Earth-fixed point at geodetic latitude $\varphi$ and longitude $\lambda$. Its ECEF position on the spherical Earth is:

$$\mathbf{g} = R_E \begin{pmatrix} \cos\varphi \cos\lambda \\ \cos\varphi \sin\lambda \\ \sin\varphi \end{pmatrix}$$

### 4.2 Elevation Angle

The elevation of satellite $s$ above the ground point's local horizon:

$$\varepsilon = \arcsin\left(\frac{\mathbf{d} \cdot \hat{\mathbf{u}}}{|\mathbf{d}|}\right)$$

where $\mathbf{d} = \mathbf{r}_s^\mathrm{ECEF} - \mathbf{g}$ is the ground-to-satellite vector and $\hat{\mathbf{u}} = \mathbf{g}/|\mathbf{g}|$ is the local up direction (radial from Earth's center).

### 4.3 Visible Set and Access Latency

A satellite $s$ of shell $k$ is **visible** from AoI $A$ at time $t$ when $\varepsilon \geq \varepsilon_\mathrm{min}$:

$$\mathcal{V}_k(A, t) = \{s \in \mathcal{S}_k : \varepsilon_t(A, s) \geq \varepsilon_\mathrm{min}\}$$

**Access latency** (slant range divided by speed of light):

$$\alpha_t(A, s) = \frac{|\mathbf{r}_s^\mathrm{ECEF}(t) - \mathbf{g}|}{c}$$

**Code:** `src/substrate/visibility.py` — `elevation_deg()`, `access()`.

## 5. Service Model

### 5.1 Workflow

A service request consists of an AoI $A$, a compound AI workflow $\mathcal{C} = (c_1, \ldots, c_m)$, and a latency SLO $\delta$.

Each component $c_i$ has:
- **Demand** $\rho_i$: fraction of normalized satellite capacity ($\kappa_s = 1$ for all satellites)
- **Execution latency** $\ell_i(\tau)$: wall-clock time on hardware class $\tau$; $\ell_i(\tau) = \infty$ for incompatible hardware
- **Output size** $b_i$: payload transmitted to the next component

The input payload is $b_0$.

**Code:** `src/lab/workflow.py`, `src/lab/profiles.py`.

### 5.2 Hardware

Each satellite $s$ has a hardware class $\tau_s$ drawn from a finite set of device classes (e.g., CPU, small accelerator, large accelerator). Different classes offer different execution latencies for each component and carry different provisioning cost rates.

### 5.3 Provider

A provider operates one or more Walker shells $\mathcal{K}$. Each shell $k \in \mathcal{K}$ has satellites $\mathcal{S}_k$ organized into planes $\mathcal{P}_k$. Each satellite $s$ belongs to a plane $p(s)$, has hardware class $\tau_s$, and capacity $\kappa_s$.

> **Example: evaluation configuration.**
>
> The evaluation uses two shells:
>
> | | Star | Delta |
> |---|---|---|
> | Configuration | $12 \times 16$, 561 km, $87°$ | $12 \times 16$, 888 km, $53°$ |
> | Revolutions per sidereal day | 15 | 14 |
> | CPU satellites | 168 | 179 |
> | Small accelerator satellites | 20 | 12 |
> | Large accelerator satellites | 4 | 1 |
>
> Star: 3 planes carry 4 small accelerators each; 2 planes carry 4 small + 2 large each. Delta: 3 planes carry 3 small accelerators each; 1 plane carries 3 small + 1 large. Remaining planes are CPU-only.
>
> The reference workflow is a wildfire monitoring pipeline with three components (detector, classifier, LLM). Execution profiles are measured at batch-1 median wall-clock latency on representative hardware:
>
> | Component | $\rho_i$ | $b_i$ (MB) | CPU (ms) | Small acc. (ms) | Large acc. (ms) |
> |-----------|----------|-----------|---------|----------------|----------------|
> | Detector | 0.50 | 2.80 | 90.1 | 96.6 | 9.0 |
> | Classifier | 0.25 | 0.04 | 18.7 | 24.6 | 2.1 |
> | LLM | 0.75 | 0.01 | n/a | 900 | 117 |
>
> Input payload: $b_0 = 8$ MB. Network: $r_\mathrm{ISL} = 100$ Gbps, $r_\mathrm{down} = 1$ Gbps, $\varepsilon_\mathrm{min} = 25°$. AoI: $48°$N, $16°$E. Default SLO: $\delta = 300$ ms.

## 6. Provisioning State and Feasibility (Paper Eqs. 1–5)

### 6.1 Provisioning State (Eq. 1)

$$q = (k, \pi, \mathcal{Y}), \qquad \pi : \mathcal{C} \to \mathcal{S}_k, \qquad \mathcal{Y} \subseteq \mathcal{P}_k$$

- $k$: shell
- $\pi$: component-to-satellite mapping ($s_i = \pi(c_i)$)
- $\mathcal{Y}$: set of active planes

### 6.2 Provisioning Cost Rate (Eq. 2)

$$C(q) = \sum_{p \in \mathcal{Y}} \phi_p + \sum_{s \in \mathcal{U}(q)} \chi(\tau_s)$$

- $\mathcal{U}(q)$: set of distinct satellites hosting at least one component (charged once even with colocation)
- $\phi_p$: plane activation cost rate
- $\chi(\tau_s)$: satellite cost rate, determined by hardware class

> **Example: evaluation cost rates.** $\phi_p = 5$ units/hr for all planes. $\chi$: CPU = 1, small accelerator = 4, large accelerator = 10 units/hr.

### 6.3 Placement Constraints (Eq. 3)

$$\begin{aligned}
p(s_i) &\in \mathcal{Y} && \forall\, i = 1, \ldots, m \\
\ell_i(\tau_{s_i}) &< \infty && \forall\, i = 1, \ldots, m \\
\sum_{i : s_i = s} \rho_i &\leq \kappa_s && \forall\, s \in \mathcal{S}_k \\
s_0, s_{m+1} &\in \mathcal{V}_k(A, t) \\
p(s_0), p(s_{m+1}) &\in \mathcal{Y}
\end{aligned}$$

where $s_0$ is the ingress satellite and $s_{m+1}$ is the egress satellite.

### 6.4 Transfer Latency

Between consecutive components $c_i$ and $c_{i+1}$ placed on satellites $s_i$ and $s_{i+1}$:

$$T_{i,t}(s_i, s_{i+1}) = \begin{cases} 0 & \text{if } s_i = s_{i+1} \\ d_t(s_i, s_{i+1}) + b_i / r_\mathrm{ISL} & \text{otherwise} \end{cases}$$

### 6.5 End-to-End Latency (Eq. 4)

$$L_t(q, s_0, s_{m+1}) = \sum_{i=1}^{m} \ell_i(\tau_{s_i}) + \sum_{i=0}^{m-1} T_{i,t}(s_i, s_{i+1}) + d_t(s_m, s_{m+1}) + \frac{b_m}{r_\mathrm{down}} + \alpha_t(A, s_{m+1})$$

where $r_\mathrm{down} \leq r_\mathrm{ISL}$ is the downlink rate.

### 6.6 Feasible Set and Per-Snapshot Objective (Eq. 5)

$\mathcal{Q}_t$: the set of states $q$ for which there exists a visible ingress-egress pair $(s_0, s_{m+1})$ satisfying the placement constraints and $L_t \leq \delta$.

$$q_t^\star \in \arg\min_{q \in \mathcal{Q}_t} C(q)$$

## 7. Cyclic Provisioning Schedule (Paper Eq. 6)

Snapshots $0 = t_1 < \cdots < t_N < T$, with $t_{N+1} = T$ and $\Delta_j = t_{j+1} - t_j$.

A schedule $\Gamma = (q_1, \ldots, q_N)$ assigns a provisioning state to each snapshot, with cyclic wrap $q_{N+1} = q_1$.

**Reprovision indicator:**

$R(q, q') = 1$ when the transition incurs reprovisioning (component placement changes or a new plane is activated). Deactivation and release to $\varnothing$ are free. $C(\varnothing) = 0$.

**Cyclic objective:**

$$\Gamma^\star \in \arg\min_\Gamma \sum_{j=1}^{N} C(q_j) \Delta_j + \lambda \sum_{j=1}^{N} R(q_j, q_{j+1})$$

subject to:
- $q_j \in \mathcal{Q}_{t_j}$ when $\mathcal{Q}_{t_j} \neq \varnothing$ (serviceable snapshot)
- $q_j \in \mathcal{Q} \cup \{\varnothing\}$ when $\mathcal{Q}_{t_j} = \varnothing$ (unserviceable snapshot)
- $q_{N+1} = q_1$ (cyclic boundary)

> **Example: evaluation parameters.** Reprovisioning cost $\lambda = 5$ units. Release cost = 0. Pollux uses $N = 1{,}440$ snapshots (60 s resolution) with 3 seeded hardware assignments. Castor uses $N = 8$ snapshots with 10 seeded hardware assignments and cost-rate margin $\eta = 5$ units/hr.

## 8. Assumptions

1. Stateless workflow executions; no mutable state across requests.
2. Provider pre-stages software and model artifacts before scheduled use.
3. Fixed ISL connections; variable propagation latency with orbital motion.
4. Fixed transmission rates; signal degradation and link failures omitted.
5. Uncongested ISLs with pipelined forwarding (payload serialized once per transfer).
6. Shells not connected by ISLs (one shell per provisioning state).
7. Satellites in inactive planes may still forward ISL traffic.
8. AoI represented by a fixed ground point (also the ground station).
9. $r_\mathrm{down} \leq r_\mathrm{ISL}$.
10. Feasibility evaluated at snapshot times only; not guaranteed between snapshots.
11. Circular two-body motion with Earth rotation; drag and J2 perturbations omitted.
12. Seeded hardware assignments preserve shell-level counts and per-plane configurations.

## 9. Physical Constants

All constants are defined in `constants/constants.yaml` with provenance tags.

| Symbol | Value | Provenance |
|--------|-------|-----------|
| $\mu$ | $3.986 \times 10^{14}$ m³/s² | spec |
| $R_E$ | 6,371 km | spec |
| $c$ | $2.998 \times 10^8$ m/s | spec |
| $\omega_E$ | $7.2921159 \times 10^{-5}$ rad/s | spec (IERS) |
| $T$ (sidereal day) | 86,164.0905 s | spec |

## 10. Notation

| Symbol | Meaning |
|--------|---------|
| $\mathcal{K}$ | Set of Walker shells |
| $k$ | A shell ($k \in \mathcal{K}$) |
| $\mathcal{S}_k$ | Satellites of shell $k$ |
| $\mathcal{P}_k$ | Orbital planes of shell $k$ |
| $N_x, N_y$ | Number of planes, satellites per plane |
| $F$ | Walker phasing factor |
| $h$ | Orbital altitude |
| $i$ | Orbital inclination |
| $a$ | Orbital radius ($R_E + h$) |
| $\Omega_\mathrm{span}$ | RAAN spread ($\pi$ Star, $2\pi$ Delta) |
| $\Omega(p)$ | Right ascension of ascending node of plane $p$ |
| $u_0(p,s)$ | Argument of latitude at epoch |
| $n$ | Mean motion ($\sqrt{\mu/a^3}$) |
| $\mathbf{r}(t)$ | Satellite ECI position at time $t$ |
| $\omega_E$ | Earth's sidereal rotation rate |
| $R_E$ | Earth's mean radius |
| $\mu$ | Earth's gravitational parameter |
| $c$ | Speed of light |
| $T$ | Planning cycle (one sidereal day) |
| $N$ | Number of snapshots per cycle |
| $t_j$ | Time of snapshot $j$ |
| $\Delta_j$ | Duration $t_{j+1} - t_j$ |
| $p(s)$ | Plane of satellite $s$ |
| $\tau_s$ | Hardware class of satellite $s$ |
| $\kappa_s$ | Capacity of satellite $s$ (normalized to 1) |
| $d_t(s, s')$ | ISL shortest-path propagation latency at time $t$ |
| $r_\mathrm{ISL}$ | ISL transmission rate |
| $r_\mathrm{down}$ | Downlink transmission rate |
| $\varepsilon$ | Elevation angle |
| $\varepsilon_\mathrm{min}$ | Minimum elevation for visibility |
| $\mathcal{V}_k(A, t)$ | Visible satellites of shell $k$ from AoI $A$ at time $t$ |
| $\alpha_t(A, s)$ | Access latency (ground-to-satellite propagation) |
| $A$ | Area of interest (AoI) |
| $\mathcal{C} = (c_1, \ldots, c_m)$ | Workflow components |
| $\rho_i$ | Capacity demand of component $c_i$ |
| $\ell_i(\tau)$ | Execution latency of $c_i$ on hardware class $\tau$ |
| $b_i$ | Output payload size of component $c_i$ ($b_0$ = input) |
| $\delta$ | End-to-end latency SLO |
| $q = (k, \pi, \mathcal{Y})$ | Provisioning state |
| $\pi$ | Component-to-satellite mapping |
| $\mathcal{Y}$ | Set of active planes |
| $s_0, s_{m+1}$ | Ingress and egress satellites |
| $C(q)$ | Provisioning cost rate |
| $\mathcal{U}(q)$ | Satellites hosting $\geq 1$ component |
| $\phi_p$ | Plane activation cost rate |
| $\chi(\tau)$ | Satellite cost rate by hardware class |
| $T_{i,t}$ | Transfer latency between consecutive components |
| $L_t$ | End-to-end latency |
| $\mathcal{Q}_t$ | Feasible states at snapshot $t$ |
| $\Gamma = (q_1, \ldots, q_N)$ | Provisioning schedule |
| $R(q, q')$ | Reprovision indicator |
| $\lambda$ | Reprovisioning cost |
| $\eta$ | Castor cost-rate margin |

## 11. Code–Math Reference

| Symbol | Code location | Code name |
|--------|--------------|-----------|
| $a$ | `substrate/walker.py` | `Walker.a_km` |
| $n$ | `substrate/walker.py` | `Walker.mean_motion()` |
| $u_0$ | `substrate/walker.py` | `Walker._u0()` |
| $\Omega$ | `substrate/walker.py` | `Walker._raan()` |
| $\mathbf{r}(t)$ | `substrate/walker.py` | `Walker.position()` |
| $d_\mathrm{intra}$ | `substrate/walker.py` | `Walker.intra_plane_hop_km()` |
| $d_\mathrm{inter}$ | `substrate/walker.py` | `Walker.inter_plane_equator_hop_km()` |
| $\omega_E$ | `substrate/dynamics.py` | `omega_earth()` |
| $\mathbf{r}_\mathrm{ECEF}$ | `substrate/visibility.py` | `sat_ecef_km()` |
| $\mathbf{g}$ | `substrate/visibility.py` | `ground_point_ecef_km()` |
| $\varepsilon$ | `substrate/visibility.py` | `elevation_deg()` |
| $\alpha_t$ | `substrate/visibility.py` | `access()` → element [2] |
| $G(t)$ | `substrate/graph.py` | `build_graph()` |
| $d_t(s, s')$ | `substrate/graph.py` | `shortest_path_ms()` |
| $T$ (cycle) | `lab/cycle.py` | `cycle_s()` |
| $t_j$ (epochs) | `lab/cycle.py` | `epochs()` |
| $h$ (repeat-track) | `lab/cycle.py` | `repeat_track_altitude_km()` |
| $q = (k, \pi, \mathcal{Y})$ | `lab/pollux.py` | `State(compute, planes)` |
| $C(q)$ | `lab/pollux.py` | `rate_of()` |
| $L_t$ | `lab/service.py` | `evaluate()` |
| $\ell_i(\tau)$ | `lab/profiles.py` | `exec_ms_per_image()` |
| $R(q, q')$ | `lab/pollux.py` | `is_reprovision()` |
| $\Gamma$ | `lab/pollux.py` | `Calendar` |
