# Damped Driven Oscillator

This repository contains a Jupyter notebook for a PHYS20762 Project 2 numerical simulation study.

The notebook investigates the damped and driven harmonic oscillator, using the system as a test case for numerical integration methods and physical behaviour such as damping, forcing, energy conservation, and resonance.

## Project File

| File | Description |
| --- | --- |
| `Damped Driven Oscillator.ipynb` | Main notebook containing the theory, Python implementation, plots, and discussion. |

## Topics Covered

- Equation of motion for a damped/driven harmonic oscillator.
- Euler method.
- Improved Euler method.
- Euler-Cromer method.
- Verlet method.
- Analytical solutions for underdamped, critically damped, and overdamped motion.
- Numerical accuracy and energy behaviour.
- Gaussian and sinusoidal driving forces.
- Resonance and frequency response.
- Visual comparison between numerical and analytical results.

## Requirements

The notebook uses standard scientific Python libraries.

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Running The Notebook

Start Jupyter from this folder:

```bash
jupyter notebook
```

Then open:

```text
Damped Driven Oscillator.ipynb
```

You can also use JupyterLab:

```bash
jupyter lab
```

## Repository Structure

```text
.
+-- Damped Driven Oscillator.ipynb
+-- README.md
+-- requirements.txt
+-- LICENSE
+-- .gitignore
```

## Notes

This repository is organized as a compact GitHub notebook project. Notebook checkpoints, Python caches, local virtual environments, and generated output folders are ignored by `.gitignore`.

## License

This repository is released under the MIT License. See `LICENSE` for details.
