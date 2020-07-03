Welcome to the mitiq wiki!

## Mitiq Roadmap

### High-level topics: Code
- Binary

### High-level topics: QEM
- Zero-noise extrapolation
- Probabilistic Error Correction (PEC)
- Dynamical decoupling
- Non-Markovian noise mitigation
- Subspace expansions

### QEM techniques: implementation
- **Current**: ZNE with linear and nonlinear methods in `mitiq.zne`+`mitiq.factories`. Unitary Folding in `mitiq.folding`. 
- **Future**: PEC
### Integrations / APIs
- Current integrations: Cirq, Qiskit (Terra, Aer, Aqua), PyQuil (WIP)
- Possible future integrations: 
    - QuTiP: via Qasm, interfacing with QubitCircuit, integrating with `qutip.qip.device.Processor` for pulse-level control. `Qiskit.Ignis`? `OpenPulse`? 
    - Q#
    - AWS Braket
    - XaCC / other DoE ARQC projects
    - Other hardware providers: IonQ, Quantum Circuit Inc, ApexQubit, Pasqal, DoE testbeds

### Infrastructure
- Smooth tests for PyQuil and other APIs. 
- Decide if we want intermediate-representation
### Documentation 
- Once public, host website (e.g., with readthedocs) 
- [JupyterHub](https://github.com/unitaryfund/mitiq/wiki/Mitiq-alpha-preview:-remote-workshop)
- Enhance the knowledge-base for the documentation (with Sphinx) and consider a Jupyter Book.
- Add cloud access with MyBinder, useful for talks and jump-start usage. Include Jupyter Labs together with Jupyter Notebooks 
- Sphinx-Gallery

### Milestones (detailed summary)
- Milestone 1: Basic alpha functionality. Read for alpha testing.
- Milestone 2: TBD
    - Potential: increase number of mitiq-examples, more back-ends, integration with qutip, software design discussions and decisions, (angle sampling?)
- Future milestones TBD: [public?] readthedocs website, my-binder examples. Further integrations with back-ends as they become available, and purpose specific-tools. For example: with [`Krotov`](https://qucontrol.github.io/krotov/v1.1.0/) for optimal control, with [`pyGSTi`]( https://www.pygsti.info/).

### Personal commitments / ideas

#### Andrea

#### Nathan
- QuTiP integration: existing fearures + non-Markovian solvers + upcoming GSoC projects
- (Nathan + ...): Explore integration with non-quantum libraries for native statistical tools and visualization: 
[`scikit-learn`](https://scikit-learn.org/stable/), [`seaborn`](https://seaborn.pydata.org/)
- Collective noise
#### Ryan
...
#### Will
...
#### Tudor
...
#### Yousef
...
