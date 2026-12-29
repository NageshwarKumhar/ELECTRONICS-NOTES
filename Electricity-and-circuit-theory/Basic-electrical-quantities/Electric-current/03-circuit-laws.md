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