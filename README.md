# 3-Bit Down Counter

A Logisim circuit that counts backward through all eight 3-bit binary values. Three D flip-flops hold the current value, combinational gates calculate the next value, and three LEDs show the outputs.

![Completed counter in Logisim](Screenshot%202023-09-18%20140525.png)

## At a glance

| Item | Description |
| --- | --- |
| Circuit | [`3 bit counter.circ`](3%20bit%20counter.circ) |
| Built with | Logisim 2.7.1 |
| Count range | 7 down to 0, then repeats |
| Storage | Three D flip-flops |
| Output | Three LEDs, one for each bit |

## How the count works

The three stored bits form a number **Q₂Q₁Q₀**. A clock edge loads the next number into the flip-flops. Subtracting one from `000` wraps around to `111`, so the circuit repeats every eight clock edges.

```mermaid
flowchart LR
    C[Clock] --> F[Three D flip-flops<br/>current state Q₂ Q₁ Q₀]
    F --> L[Three LEDs<br/>binary output]
    F --> G[Next-state logic<br/>subtract 1 modulo 8]
    G -->|D₂ D₁ D₀| F
```

### State cycle

Read each group from most significant bit to least significant bit. A `1` represents an active output; a `0` represents an inactive output.

```text
Decimal:    7    6    5    4    3    2    1    0
Binary:    111 →110 →101 →100 →011 →010 →001 →000
             ↑                               │
             └────────── wraps around ───────┘
```

| Current value | Next value | What changes |
| :---: | :---: | --- |
| `111` (7) | `110` (6) | Lowest bit turns off |
| `110` (6) | `101` (5) | Borrow into the middle bit |
| `101` (5) | `100` (4) | Lowest bit turns off |
| `100` (4) | `011` (3) | Borrow through both lower bits |
| `011` (3) | `010` (2) | Lowest bit turns off |
| `010` (2) | `001` (1) | Borrow into the middle bit |
| `001` (1) | `000` (0) | Lowest bit turns off |
| `000` (0) | `111` (7) | Wrap around |

## Circuit logic

Each flip-flop stores one bit. The left, middle, and right flip-flops form the three stages of the counter. An XNOR gate computes the middle bit's next value; AND and OR gates combine the conditions for the highest bit.

For a 3-bit decrement, the next-state equations are:

```text
D₀ = ¬Q₀
D₁ = Q₁ XNOR Q₀
D₂ = Q₂ XOR (¬Q₁ AND ¬Q₀)
```

The lowest bit changes on every edge. The middle bit changes when the lowest bit is `0`. The highest bit changes only when both lower bits are `0`. This is binary subtraction's borrow rule expressed as gate logic.

```mermaid
flowchart TB
    Q0[Q₀] --> N0[Invert] --> D0[D₀]
    Q0 --> XN[XNOR] --> D1[D₁]
    Q1[Q₁] --> XN
    Q0 --> B[Both lower bits are 0]
    Q1 --> B
    B --> T[Toggle Q₂] --> D2[D₂]
    Q2[Q₂] --> T
```

The diagram summarizes the logic. Open the `.circ` file to inspect the exact gate wiring and feedback paths.

## Run it in Logisim

1. Open **Logisim 2.7.1**.
2. Open [`3 bit counter.circ`](3%20bit%20counter.circ).
3. Use **Simulate → Tick Once** to advance one clock edge at a time, or enable **Simulate → Ticks Enabled** for continuous counting.
4. Watch the flip-flop values and the three output LEDs. After eight edges, the same state appears again.

The project has no dedicated reset input. If you need a specific starting state, use Logisim's simulation controls to clear the circuit before stepping the clock. Starting at `000`, the next count is `111`.

## Screenshots

The image at the top shows the completed circuit with the clock, three flip-flops, feedback logic, and output LEDs. The images below show the circuit during construction.

<details>
<summary>View construction stages</summary>

| Flip-flops and middle-bit logic | Completed feedback network |
| --- | --- |
| ![Early construction with three flip-flops and XNOR gate](Screenshot%202023-09-18%20010256.png) | ![Counter before LEDs were added](Screenshot%202023-09-18%20011808.png) |

</details>

## Project files

- [`3 bit counter.circ`](3%20bit%20counter.circ) — editable Logisim circuit.
- `Screenshot 2023-09-18 *.png` — construction and simulation screenshots.

The circuit file is the source of truth; the diagrams here explain its intended counting behavior.
