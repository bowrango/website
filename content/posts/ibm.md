+++
title = 'MATLAB goes Quantum'
date = 2025-06-16T22:59:00-04:00
draft = false
weight = 3
+++

I previously led development of the MATLAB Quantum Computing Library. People are surprised to hear MATLAB does quantum. I started in late 2021 and drove the initial R2023a release, enabling support for simulating and running gate-based quantum circuits. I met with the IBM/AWS teams regularly and did several industry projects exploring quantum for machine learning and optimization. Here is an example stabilizer code written in MATLAB:
```MATLAB
% prepare logical qubit using repetition code
gates = [hGate(1)
         cxGate(1,2)
         cxGate(2,3)];
c = quantumCircuit(gates);
% stabilizer
s = observable(["ZZI" "IZZ"], [1 1]);
% measure
ev = observe(c, s)
d = quantum.backend.QuantumDeviceIBM('ibm_fez');
job = run(c, d, Observable=s);
ev = fetchOutput(job)
```

The `observe` function computes expectations on CPU/GPU and `run` [compiles](https://arxiv.org/pdf/2308.07581) to [quantum assembly](https://arxiv.org/abs/2104.14722) for hardware execution.
The `quantumCircuit` also supports symbolic parameters which use codegen pragmas for efficient server-side batch processing. This makes "variational" algorithms easy to program and treats quantum circuits like neural networks.

Prior to release, I met with Jay Gambetta at the 2022 IBM Quantum Summit conference. Good food and drink. They wanted us on stage next year to highlight integration with the Qiskit Runtime service. 
I gave a featured talk during the 2023 Summit.

![](/ibm-speakers-me.png)
![](/ibm2023a.png)

The 2024 Summit was hosted at IBM Research for an in-depth look at the hardware. It’s very exciting to see how QPUs will be used in hetergeneous compute.

![](/ibm2024a.png)
![](/ibm2024b.png)