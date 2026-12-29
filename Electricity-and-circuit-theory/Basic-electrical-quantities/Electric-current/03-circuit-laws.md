# Kirchhoff's Laws

Kirchhoff’s Laws — these are super important for solving electrical circuits, especially when circuits have multiple batteries, resistors, and junctions.

There are two Kirchhoff’s laws:
1. Kirchhoff’s Current Law (KCL) — based on conservation of electric charge.
2. Kirchhoff’s Voltage Law (KVL) — based on conservation of energy.

# 1. Kirchhoff’s Current Law (KCL)

**Statement**: The total current entering a junction equals the total current leaving that junction.

![Kichhoff's-law](../../images/kcl-law.png)

**Formula**

$$
\boxed{\sum I_{\text{in}}=\sum I_{\text{out}}}
$$

Or, using signed currents:

$$
\boxed{\sum I=0}
$$

# 2. Kirchhoff’s Voltage Law (KVL)

**Statement**: The algebraic sum of all potential differences around any closed loop in a circuit is zero. This follows from the conservation of energy.

**Formula**

$$
\sum V=0
$$

Or, equivalently:

$$
\boxed{\text{Voltage rises} = \text{Voltage drops}}
$$

- Zero-sum form: $V_\text{1} + V_\text{2} + \dots + V_\text{n} = 0$ around a closed path returning to the starting node.

- With Ohm’s Law: For a single resistor loop driven by a battery $\text{E}$, $E - IR = 0 \implies I = \frac{E}{R}$.

![kvl-law](../../images/kvl-law.png)

# Quick cheat sheet of sign convention

| Componenet | Direction you travel | Sign
| --- | --- | --- |
| Resistor | Same direction as current | $-\text{ IR}$ |
| Resistor | Opposite direction as current | $+\text{ IR}$ |
| Battery | - to + | $+\mathcal{E}$ |
| Battery | + to - | $-\mathcal{E}$ |
| Inductor | Across it | Depends on its voltage polarity |


# Wheatstone bridge?
- A Wheatstone bridge is an electrical circuit arranged as two parallel resistor branches (a diamond network) that measures an unknown resistance by balancing the legs until a galvanometer across the middle reads zero.

- It consists of four resistors arranged in a diamond shape, a battery connected across one pair of opposite corners, and a galvanometer connected across the other pair.

- Invented by Samuel Hunter Christie in 1833 and popularized by Sir Charles Wheatstone in 1843, it works as a null-balance detector that stays accurate even if supply voltage drifts.

![wheatstone-bridge](../../images/wheatstone-bridge.png)

- $R_\text{1},R_\text{2},R_\text{3}$: known resistances.
- $R_\text{x}$: unknown resistance.
- $\text{G}$: galvanometer, which detects small currernts.
- Battery: provides the potential difference.

A bridge is balanced when the two points connected to the galvanometer have the same electric potential.

Therefore,

$$
V_\text{B}=V_\text{D}
$$

And the galvanometer current is zero:

$$
\boxed{I_G=0}
$$

That means no current flows through the middle branch. The four resistors still carry current in their respective outer branches.

$$
\frac{R_{2}}{R_{1}}=\frac{R_{x}}{R_{3}}\implies R_{x}=R_{3}\frac{R_{2}}{R_{1}}
$$