# Resistance
- Resistance is the property of a material that opposes the flow of electric current through it.

- Symbol: R

- SI unit: Ohm ($\Omega$)

- **Formula:** 

$$ 
R = \frac{V}{I}
$$

# Resistivity
- Resistivity is a property of a material that tells us how strongly it opposes the flow of electric current.

- Symbol: $\rho$ (rho)
- SI unit: ohm-metre ($\Omega \cdot m$).
- **Formula:** 

$$
\rho = \frac{RA}{L}
$$

Where: \(R\) = resistance, \(A\) = cross-sectional area, and \(L\) = length of the conductor

## Temperature Dependence of Resistivity

The resistivity $\rho$ of a material changes with temperature. The effect depends on the type of material.

1. Conductors (Metals)
For metals such as copper, silver and aluminium, resistivity increases as temperature increases.
- At higher temperatures, atoms vibrate more strongly.
- Free electrons collide with the vibrating atoms more frequently.
- This makes the flow of electric current more difficult.
2. Semiconductors
For semiconductors such as silicon and germanium, resistivity generally decreases as temperature increases.
- More charge carriers become available at higher temperatures.
- Electrical conductivity increases, so resistivity decreases.
3. Insulators
Insulators generally have very high resistivity. Their resistivity often decreases as temperature increases, although the exact behaviour depends on the material.
Formula for temperature dependence
For many metals, over a limited temperature range:

$$
\rho_T = \rho_0 [1 + \alpha (T - T_0)]
$$

Where:
- $\rho_T$ = Resistivity at temperature $\text{T}$
- $\rho_0$ = Resistivity at reference temperature $T_\text{0}$
- $\alpha$ = Temperature coefficient of resistivity
- $\text{T}$ - $T_\text{0}$ = Change in temperature


**Important for exams**: Metals usually have a positive temperature coefficient of resistivity, while semiconductors generally have a negative temperature coefficient.

## 1. What does the temperature coefficient signify?

The temperature coefficient of resistivity tells us how much the resistivity of a material changes when its temperature changes by $1^\circ C$ (or 1 Kelvin).

# Electric energy and Power

- Electrical energy is the amount of energy consumed or transferred by an electrical device when electric current flows through it.

- For example, when you switch on a fan, electrical energy is converted into mechanical energy. In a bulb, it is converted into light and heat.

Units of electrical energy :

| Unit | Meaning |
| --- | --- |
| Joule (J) | SI unit |
| Watt-hour (Wh) | Energy used by a 1 W device in 1 hour |
| Kilowatt-hour (kWh) | Energy used by a 1 kW device in 1 hour |

Remember:
$1\text{ kWh}=3.6\times10^6\text{ J}$

**Formula**

$$
  E = VIt
$$

Where:
- \(E\) = Electrical energy (joules, J)
- \(V\) = Voltage (volts, V)
- \(I\) = Current (amperes, A)
- \(t\) = Time (seconds, s)

using Ohm's law, we  can also write:

$$
E = I^2Rt = \frac{V^2t}{R}
$$

# Electric Power

- Electric power is the rate at which electrical energy is consumed or transferred.

- In simple words, power tells us how quickly a device uses energy.

**Formula**

$$
\text{P} = \frac{E}{t}
$$

Since $\text{E} = \text{VIt} \colon$

$$
\text{P} = \text{VI}
$$

Using Ohm's law, we also get:

$$
P = I^2R = \frac{V^2}{R}
$$

# What is an electric cell?
- An electric cell is a device that converts chemical energy into electrical energy and provides a potential difference that can drive current through a circuit.

- Examples: a dry cell, an AA battery cell, and a rechargeable lithium-ion cell.

![battery-diagram](../../images/battery.png) ![battery-circuit-diagram](../../images/battery-diagram.png)


A cell has two terminals:
- Positive terminal (+)
- Negative terminal (−)
When the circuit is closed, the cell drives current through the external circuit.

# What is EMF?
- EMF (electromotive force) is the energy supplied by a cell per unit charge passing through it.

- Despite its name, EMF is not actually a force. It is measured in volts (V).

- The formula is:

$$
 \mathcal{E} = \frac{W}{Q}
$$

Where:
- $\mathcal{E}$ = EMF of the cell (volts)
- \(W\) = Energy supplied by the cell (joules)
- \(Q\) = Charge (coulombs)

- For example, a cell with an EMF of 1.5 V supplies 1.5 joules of energy per coulomb of charge.

- **Important**: EMF represents energy supplied per unit charge, not necessarily the voltage measured across the terminals when current is flowing.

# What is internal resistance?

Every real cell has some resistance inside it. Internal resistance is the resistance to current flow within the cell itself, mainly due to its electrolyte and internal components

Think of a cell as having two parts:
- An EMF source that supplies energy to charges.
- An internal resistance that causes some energy to be dissipated as heat.

![internal-resistance](../../images/internal-resistance.png)

## Why does internal resistance matter?
- When current flows through a real cell, some voltage is lost inside the cell due to its internal resistance.

- The terminal voltage while the cell supplies current is:

$$
 V = \mathcal{E} - Ir
$$

Where:
- \(V\) = Terminal voltage (V)
- \($\mathcal{E}$\) = EMF (V)
- \(I\) = Current (A)
- \(r\) = Internal resistance \($\Omega$\)

The current in a circuit with external resistance \(R\) is:

$$
\text{I} = \frac{\mathcal{E}}{R + r} 
$$

These formulas assume the cell is supplying current and its EMF and internal resistance are approximately constant

| Property | EMF | Terminal voltage  | Internal resistance |
|--- | --- | --- | --- |
| Meaning | Energy supplied per unit charge | Voltage across cell terminals | Opposition to current inside the cell |
| Symbol | $\mathcal{E}$ | V | r |
| Unit | Volt (V) | Volt (V) | Ohm \($\Omega$\)| 
| Ideal measurement | Open circuit | Across terminals | Determined from circuit measurements |  

# Cells in series and parallel

The key idea is that connecting cells differently changes the total EMF and internal resistance of the battery.

## 1. Cells connected in series
Cells are connected in series when the positive terminal of one cell is connected to the negative terminal of the next cell.

![cell-in-series](../../images/cell-in-series.png)

- For \(n\) identical cells, each having EMF \($\mathcal{E}$\) and internal resistance \(r\)

$$
\mathcal{E}_{\text{total}} = n\mathcal{E}
$$

For $n$ identical cells connected in series, the equivalent internal resistance is::

$$
r_{\text{eq}} = r+r+r+\cdots+r
$$

Therefore,

$$
\boxed{r_{\text{eq}}=nr}
$$

## 2. Cells connected in parallel

Cells are connected in parallel when all positive terminals are connected together and all negative terminals are connected together.

![cell-in-parallel](../../images/cell-in-parallel.png)

For \(n\) identical cells, each having EMF \(\mathcal{E}\) and internal resistance \(r\):

$$
\mathcal{E}_{\text{total}}=\mathcal{E}
$$


$$
r_{\text{total}}=\frac{r}{n}
$$

The current through an external resistance \(R\) is:

$$
I=\frac{\mathcal{E}}{R+\frac{r}{n}}
$$

for \(n\) identical cells connected in parallel, the equivalent internal resistance is:

$$
\frac{1}{r_{\text{eq}}}
= \frac{1}{r}+\frac{1}{r}+\cdots+\frac{1}{r}
$$

Since there are \(n\) identical cells:

$$
r_{\text{eq}}=\frac{r}{n}
$$