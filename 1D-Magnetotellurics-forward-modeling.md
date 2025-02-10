The magnetotelluric (MT) response is computed based on the equations from Ward and Hohmann (1988). The primary parameters involved are frequency $f$, resistivity $\rho$, and thickness $h$ of the subsurface layers.

### Magnetic Permeability

The free-space permeability is given by:

$$
\mu_0 = 4\pi \times 10^{-7} \quad \text{(H/m)}
$$

### Conductivity and Angular Frequency

The conductivity $\sigma$ of a material is the reciprocal of resistivity:

$$
\sigma = \frac{1}{\rho}
$$

The angular frequency $\omega$ is defined as:

$$
\omega = 2\pi f
$$

### Impedance Calculation

The intrinsic impedance $Z$ of the bottom half-space is given by:

$$
k = \sqrt{-i \omega \mu_0 \sigma_n}
$$

$$
Z = \frac{\omega \mu_0}{k}
$$

where $k$ is the complex wavenumber.

For each layer in the model, moving from the bottom layer ($n$) to the surface, the recursive impedance equation is applied:

$$
k_i = \sqrt{-i \omega \mu_0 \sigma_i}
$$

$$
Z_i = \frac{\omega \mu_0}{k_i}
$$

$$
\tanh \text{ term} = \tanh(i k_i h_i)
$$

The impedance is then updated recursively using:

$$
Z = Z_i \frac{Z + Z_i \tanh \text{ term}}{Z_i + Z \tanh \text{ term}}
$$

This follows from the recursive relation (Ward and Hohmann, 1988, Eq. 3.121).

### Apparent Resistivity and Phase Calculation

The apparent resistivity $\rho_a$ is given by:

$$
\rho_a = \frac{|Z|^2}{\omega \mu_0}
$$

The phase $\phi$ of the impedance is:

$$
\phi = \tan^{-1} \left( \frac{\text{Im}(Z)}{\text{Re}(Z)} \right) \times \frac{180}{\pi}
$$

where $\text{Im}(Z)$ and $\text{Re}(Z)$ are the imaginary and real parts of the impedance, respectively.

These equations are based on Ward and Hohmann (1988), *Electromagnetic Methods in Applied Geophysics* Volume 1, Theory.
