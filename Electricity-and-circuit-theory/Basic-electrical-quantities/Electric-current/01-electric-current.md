# Defination
 - Electric current is the rate at which electric charge flows past a point in a closed circuit.

# Symbols and Units

 - Denoted as : I
 - SI unit : A (ampere)
 - I = Q / t ( Q is charge and t is time in seconds)
 - I = V / R ( V is voltage and R is resistance )
 - 1A = (approx) 6.24 x 10<sup>18</sup> electrons/sec


# Electric current in conductors
 - Electric current in a conductor is the net flow of electric charge—primarily free electrons—through a material when an electric field is applied across it.

## How Current Flows

• Without an electric field. Free electrons move randomly in all directions due to thermal energy. Because their motion is completely random, the average velocity is zero and no net electric current flows.
• With an electric field. Connecting a voltage source (like a battery) creates an electric field inside the conductor. This field pushes the negatively charged electrons toward the positive terminal.

• Drift velocity (\(v_{d}\)). As electrons move, they constantly collide with fixed metal ions. Instead of accelerating endlessly, they move with a slow, steady average speed called drift velocity.

• Conventional current direction. By historical convention, electric current is defined as flowing from the positive terminal to the negative terminal—the exact opposite direction of actual electron movement.

# OHM'S Law

 - Ohm's law states that the electric current (I) flowing through a conductor is directly proportional to the voltage (V) across it, assuming constant resistance (R) and physical conditions

 ![ohms-law-graph](../../images/ohms-law.png)

 ## Core formulas & units

    | Quantity |	Symbol | Formula | SI Unit |
    | --- | --- | --- | --- | --- |
    | Voltage | V | V = I × R | volt (V) |
    | Current | I | I = V / R	| ampere (A) |
    | Resistance | R | R = V / I | ohm (Ω) |
    | Power | P | P =	V × I = I²R = V²/R | watt (W) |

 ## Everyday Examples & Analogy

    • Water-pipe analogy: Voltage is water pressure, current is flow rate, and resistance is how narrow the pipe is


 ## What happens when resistance is not constant?
- Constant resistance: A typical ohmic resistor follows Ohm’s law when its temperature and other relevant conditions remain constant.
    - Changing resistance: A filament bulb heats up as current increases, causing its resistance to increase. It does not follow a single linear voltage-current relationship across all operating conditions.
    - Non-ohmic components: A diode does not have a linear voltage-current relationship, so it does not obey Ohm’s law in the usual sense.

# Limitations of Ohms law

1. Constant physical conditions: It is valid only when temperature and other physical conditions remain constant.

2. Non-ohmic devices: It does not apply directly to devices whose voltage-current relationship is nonlinear, such as diodes and transistors.

3. Electrolytes: It is generally not applicable in its simple form to electrolytes, where the current-voltage relationship may be nonlinear.

4. Gas discharge: It does not generally describe current through ionized gases, such as in fluorescent tubes.

5. Changing resistance: If resistance changes with temperature or applied voltage, current may no longer be directly proportional to voltage.

# Drift current

- Drift current is electric current caused by charged particles (like electrons and holes) moving in response to an electric field.

- Even though carriers bounce around randomly at fast thermal speeds, a voltage or built-in field nudges them into a slow net average motion called drift velocity.

## How It Works

• Opposite pushes, same current direction: In a semiconductor, an electric field pulls negatively charged electrons toward the positive side and positively charged holes toward the negative side. Both movements add up to conventional current along the field direction.
• Collisions set the pace: Carriers constantly collide with atoms and crystal defects, so they don't accelerate forever—they settle into an average drift velocity proportional to the field.
• Temperature sensitivity: Thermal agitation changes carrier concentrations and scattering, so drift current shifts with temperature.



### Key Equations
• Single carrier vs. two carriers: In metals and conductors, only free electrons move, so you only need \(I = n e A v_d\). In semiconductors, both electrons (\(n\)) and holes (\(p\)) contribute, giving \(I = A e (n v_{dn} + p v_{dp})\).
• Substituting drift velocity: Replacing drift velocity with \(v_d = \mu E\) turns \(I = n e A v_d\) directly into \(I = A e n \mu_n E\).

\(n\) is the free electron concentration and \(p\) is the hole concentration

• Drift current density (electrons): \(J_n = q \, n \, \mu_n \, E\)
• Drift current density (holes): \(J_p = q \, p \, \mu_p \, E\)
• Total drift current density: \(J_{\text{drift}} = J_n + J_p = q(n\mu_n + p\mu_p)E = \sigma E\)
Here q is elementary charge (1.6 × 10⁻¹⁹ C), n and p are electron and hole densities, \(\mu _{n}\) and \(\mu _{p}\) are mobilities, E is electric field strength, and σ is conductivity.

# Mobility

mobility (\(\mu \)) as how fast a carrier drifts per unit of electric field, and connects it to microscopic collisions inside the material.

Clean Formula Breakdown

• Definition of mobility (Eq. 3.24):
\(\mu =\frac{|{}v_{d}|{}}{E}\)
Because mobility uses the magnitude \(\vert{}v_d\vert{}\), \(\mu \) is always a positive quantity for both electrons and holes.
• Drift velocity in terms of relaxation time (Eq. 3.17):
\(v_{d}=\frac{eE\tau }{m}\)
• Microscopic formula for mobility (Eq. 3.25): Substituting \(v_{d}\) into Eq. (3.24) cancels out \(E\):
\(\mu =\frac{v_{d}}{E}=\frac{e\tau }{m}\)

## Key Symbols & Units


| Symbol |	Meaning	| Standard Unit |
| --- | --- | --- | --- |
| \(\mu \) | Mobility of charge carrier	|\(\text{m}^2/\text{V}\cdot\text{s}\) (SI) or \(\text{cm}^2/\text{V}\cdot\text{s}\) (practical) |
| \(\vert{}v_d\vert{}\) | Magnitude of drift velocity | \(\text{m/s}\) |
| \(E\) | Applied electric field | \(\text{V/m}\) or \(\text{N/C}\) |
| \(e\) | Magnitude of elementary charge | (\(1.6 \times 10^{-19}\text{ C}\))	\(\text{C}\) |
| \(\tau \) | Relaxation time | (average time between collisions) |
