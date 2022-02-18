# Project Ideas for Mitiq
Program Details: [summerofcode.withgoogle.com/](summerofcode.withgoogle.com/)
See for reference also the QuTiP GSoC project ideas: [github.com/qutip/qutip/wiki/Google-Summer-of-Code-2021](github.com/qutip/qutip/wiki/Google-Summer-of-Code-2021)

## Google Summer of Code
Unitary Fund is applying to Google Summer of Code (GSoC) 2022. Read more about the timeline. 
You need to apply directly on the GSoC website in order to be considered as a GSoC candidate.

### Pre-Requirements
Students are expected to demonstrate interaction with the Mitiq project and community in their GSoC project proposal (submitted through the GSoC website). There are several ways to get involved in the project:
You can join the Mitiq dev meeting that is every Friday at 6:00 pm CET or one of the Wednesday’s meetings at 6:30 pm CET (which can be Mitiq office hours, a guest talk, or a journal club event). 
You can get familiar with quantum error mitigation in the Mitiq documentation, here.
We encourage you to get in touch with the Mitiq team on the Unitary Fund Discord server (there is #mitiq channel).
You can email the UF technical staff about your interest in a specific project idea and share a draft proposal of yours ahead of time for feedback or a chat. 
Please consider solving one of the open issues on Mitiq with a pull request; some are labeled as “good first issue”. 


## Project Ideas
### 1. Finalize the implementation of Readout Error Mitigation
#### Description
Readout error mitigation (REM) is an important error mitigation technique [1][2][3]. Its aim is to reduce errors that may happen in the last part of a quantum computation, i.e., when qubits are measured and the result is returned to the user as classical bitstring.

REM is in the Mitiq roadmap and it is planned for quarters Q3 and Q4 of 2022.
If this GSoC project is successful, the implementation of REM in Mitiq can be anticipated.

The general scope of this project is to finalize the implementation of REM in Mitiq. 
REM should become a new error mitigation technique that Mitiq’s users can apply in a similar way as other supported techniques (ZNE, PEC, CDR).

#### Read the relevant issues and discussions -
- [#815](https://github.com/unitaryfund/mitiq/issues/815)
- [#1002](https://github.com/unitaryfund/mitiq/issues/1002)

#### Expected outcomes
Implementing functions and tools to estimate “confusion matrices”, i.e., stochastic matrices modeling measurement errors.
Given a confusion matrix, mitigate measurement errors. E.g. via matrix inversion.
Implement standard Mitiq functions for interfacing with the user:
- `execute_with_rem()`
- `mitigate_executor()`
- `rem_decorator()`

#### Skills
Git, Python, basic knowledge of quantum computing. 

#### Mentors
- Andrea Mari (andrea@unitary.fund)
- Misty Wahl
- Aaron Robertson
- Sarah Kaiser (sarah@unitary.fund)
- Nathan Shammah (nathan@unitary.fund)

#### Difficulty
Medium

#### References
[1] S. Bravyi, S. Sheldon, A. Kandala, D. C. McKay, and J. M. Gambetta,
Mitigating measurement errors in multi-qubit experiments, Phys. Rev. A 103, 042605 (2021).
https://arxiv.org/abs/2006.14044

[2] F. B. Maciejewski, Z. Zimborás, M. Oszmaniec,
Mitigation of readout noise in near-term quantum devices by classical post-processing based on detector tomography Quantum 4, 257 (2020).
https://arxiv.org/abs/1907.08518

[3] Qiskit tutorial on measurement error mitigation

### 2. Increase supported gates compatible with Mitiq
#### Description
Some Qiskit gates are not supported (during the internal conversion to Cirq). It would be good to support more gates. Since we are relying on Cirq conversion functions, a possible way to do achieve can be via up-streaming these requests to Cirq. 

#### Read the relevant issues and discussions -
- [#1073](https://github.com/unitaryfund/mitiq/issues/1073)
- [#558](https://github.com/unitaryfund/mitiq/issues/558)

#### Expected outcomes
A successful project would increase the supported quantum gates in Mitiq from Qiskit, such as the phase gate 

#### Skills
Git, Python, basic knowledge of quantum computing, Qiskit. 

#### Mentors
- Sarah Kaiser (sarah@unitary.fund)
- Nathan Shammah (nathan@unitary.fund)
- Andrea Mari (andrea@unitary.fund)
- Misty Wahl
- Aaron Robertson

#### Difficulty
Easy/Medium. (would work well with a shorter project in GSoC)
