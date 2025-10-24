# Quantum algorithm

## QFT

To make our lives easier, _Qiskit_ already has the `QFT` gate implemented, which
we can easily use. Documentation [here](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.library.QFT)

## Adder gate

The adder gate looks like this:

![adder](./assets/adder.png)

From fig. 2 of the same document, we can see that each circle corresponds to
a phase shift of a qubit. Therefore, when the paper says

> The controlled gates are then classically controlled, and since we know what
a is beforehand, we might as well precompute the product of all gates on each
single qubit and apply only one gate for every single qubit.

It means that we will do exactly the same as the image below, but not in
superposition for `a`

![addition](./assets/addition.png)

For instance, for the first qubit we would do the following:

1. If the bit $a_{n-1}$ is 1, we will have to rotate the qubit by $2^0=1$
2. If the bit $a_n$ is 1, we will have to rotate the qubit by $2^1=2$
3. If the bit $a_{n-2}$ is 1, we will have to rotate the qubit by $2^2=4$

And so on. However, since `a` is a classical bit, we can simply calculate the
whole angle we will rotate and rotate it at once. So basically, for every bit 1
in `a`, sum the corresponding value to the angle and, in the end, rotate.

### Finding the right gate to rotate

We can see that, given `k`, the gate must look like this, without the conditional
part.

![cond_ps](./assets/cond_phase_shift.png)

I believe a good gate would be the [phaseGate](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.library.PhaseGate)
. Therefore, we only need to sum all the angles and rotate.

### Subtraction

The paper also says:

> The unitary inverse of a circuit is obtained by applying
the unitary inverse of each elementary gate in reverse order

This means that, to obtain the inverse gate, we only have to rotate each qubit
by the symmetric angle. Subtraction will likely be used later on.

## Modular adder gate

This gate must look like this:

![mod_add_gate](./assets/mod_add_gate.png)

Although scary looking, it is _relatively_ simple:

1. Apply a doubly controlled $phi$Add(`a`). This is just controlling the gate
we previously built. According to [this post](https://stackoverflow.com/questions/61286903/how-to-build-a-complex-controlled-gate-in-the-qiskit)
we can easily add control bits to our custom gate
2. Perform a subtraction $phi$Add(`a`) (the black sidebar to the right
symbolizes subtraction instead of addition)
3. Perform an inverse `QFT`
4. Simple `CNOT`
5. `QFT`
6. Conditional $phi$Add(`a`)
7. Double conditional subtraction $phi$Add(`a`) (same logic as in `1.` but with
subtraction)
8. Inverse `QFT`
9. `NOT`
10. `CNOT`
11. `NOT`
12. `QFT`
13. Double conditional $phi$Add(`a`)

With the _StackOverflow_ post, we can easily control our previously built gate.
This means that, for each of the angles, we will only apply them if the control
bits are `1`. For the single qubit controlled phase shift there appears to already
exits a gate for it: [this one](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.library.CPhaseGate).
