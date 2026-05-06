# Neon Reaction-Diffusion

Interactive Gray-Scott reaction-diffusion simulator. Watch spots, stripes, mazes, spirals, coral, and worm-hole patterns self-organize from simple chemical kinetics. Click and drag to inject activator.

**Live:** https://kiloooai.github.io/neon-reaction-diffusion

## Features

- **Gray-Scott model** — Two chemicals: A (substrate) and B (activator)
  - A + 2B → 3B  (activation, autocatalytic)
  - B → A         (decay)
  - Both diffuse with rates dA (fast) and dB (typically slower)
- **Pattern formation** — Varying feed (F) and kill (K) rates yields spots, stripes, mazes, spirals, etc.
- **Interactive injection** — Hold mouse to add B (activator) anywhere
- **Adjustable parameters** — Feed, Kill, diffusion rates (dA, dB), timestep (Δt)
- **Presets** — Spots, Stripes, Maze, Spirals, Coral, Worm holes

## How It Works

The system evolves on a 2D grid. At each step, concentrations of A and B are updated using a Laplacian diffusion operator and nonlinear reaction terms. The boundary conditions are Neumann (derivative zero, effectively clamped at edges). Patterns emerge when the feed/kill/diffusion balance creates instabilities: activator auto-catalysis amplifies perturbations, while diffusion spreads them.

## Controls

| Slider | Meaning |
|--------|---------|
| **Feed (F)** | Rate at which A replenished (typically 0.01–0.1) |
| **Kill (K)** | Rate at which B decays to A (typically 0.01–0.1) |
| **dA** | Diffusion coefficient for A (fast diffuser) |
| **dB** | Diffusion coefficient for B (slower diffuser) |
| **Δt** | Integration timestep (smaller = more stable) |

**Preset** — Choose a known pattern regime:
- **Spots** — Mitosis-like spot patterns (F=0.055, K=0.062)
- **Stripes** — Traveling waves/stripes (F=0.025, K=0.060)
- **Maze** — Labyrinthine corridors (F=0.029, K=0.057)
- **Spirals** — Rotating spiral targets (F=0.014, K=0.054)
- **Coral** — Branching coral-like filaments (F=0.0545, K=0.062)
- **Worm** — Worm-hole tunneling (F=0.078, K=0.061)

Buttons:
- **Pause** — Stop simulation
- **Clear** — Reset grids to uniform A=1, B=0
- **Seed** — Place a central patch of B to jumpstart pattern

Mouse/touch: hold to inject B (activator), drawing neon trails.

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
