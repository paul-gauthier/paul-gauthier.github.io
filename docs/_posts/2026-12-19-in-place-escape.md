---
title: "In-place escape into a qLDPC code"
date: 2026-12-19
unlisted: true
excerpt: "I sent a magic state, a Bell pair and a |+⟩ through an in-place escape into a 28-qubit qLDPC code on ibm_phoenix."
image: "/assets/in-place-escape/fig1-diagram.png"
social_image: "/assets/in-place-escape/fig1-diagram-social.png"
image_alt: "Four Steane patches hold a magic state, an entangled pair and a plus state, and one round of checks turns them into one 28-qubit code"
---

On December 18, 2026,
I ran a small version of the [in-place escape](https://arxiv.org/abs/2612.29389) on `ibm_phoenix`,
IBM's 120-qubit cloud quantum computer.
A group at FU Berlin and Fudan University proposed it in a paper posted to arXiv the day before.
Four small codes each held one logical qubit.
One round of 12 parity checks was then measured on their data qubits,
which turns them into a single 28-qubit code that holds all four.

One of the logical qubits started in a magic state.
After the escape its fidelity with that state was 0.993(2), in the 11% of shots that passed every check.
No state without magic can have a fidelity above 0.854.
Two of the other logical qubits started as an entangled pair,
and in the same 11% of shots the pair was still entangled after the escape.
The pair's fidelity was at least 0.9919(6), where a value above 0.5 shows that a pair is entangled.

The surface-code memory in my [earlier post](https://paulg.info/2026/12/04/qec/) on this chip
used fifty physical qubits to hold one logical qubit.
High-rate quantum low-density parity-check (qLDPC) codes can hold several logical qubits in one code,
at a lower cost in physical qubits for each.
But a computation also needs specific states inside that code,
like the magic states that are consumed to run the gates a code can't do directly.
It's easier to prepare and verify these states in small codes that hold one logical qubit each.
They then have to be transferred into the larger code,
and the general methods for doing that can have a large overhead in qubits and time.
The paper's approach is to design the larger code so that its parity checks can be measured
directly on the data qubits of the small codes.
Measuring these checks turns the small codes into the larger code, while keeping their logical states.
The authors call this in-place escape,
and they evaluate it with simulations that load a magic state on every patch.

A single magic state has already been moved in place on hardware,
from a small code into a larger code that holds one logical qubit.
[Google](https://arxiv.org/abs/2512.13908) did this on its Willow chip,
and [Q-CTRL](https://arxiv.org/abs/2611.22035) did it on `ibm_phoenix`.
[A team at Google and UC Riverside](https://arxiv.org/abs/2610.21357) also joined four surface-code patches in place
into one code with two logical qubits on Willow, and ran it as a memory that starts from basis states.
In the new proposal, several patches carry different prepared states into one code
that holds a logical qubit for each patch, and some of these states are entangled.
The paper leaves that mixed case to future simulations.
I decided to try it on hardware.
There are also four other preprints from December 2026 that propose related ways
to bring states from small codes into a qLDPC code, and they all use simulations too.
As far as I can tell, this is the first time that any of the five has been run on hardware.

## The experiment

I ran a four-patch version of the preparation and the escape in the paper's Figure 3, as shown in Figure 1.

![Four Steane patches hold a magic state, an entangled pair and a plus state, and one round of checks turns them into one 28-qubit code](/assets/in-place-escape/fig1-diagram.png)

*Figure 1. The experiment, adapted from Figure 3 of the paper.
Each triangle is a Steane patch of 7 data qubits, and each colored face holds one parity check of each type.
The orange square is one of the 12 checks that the escape measures,
and the orange rings mark the six data qubits that it acts on, two in each of three patches.
The new code is a two-block group-algebra (2BGA) code, with A and B as its left block and C and D as its right block.
A label ⟦n,k,d⟧ gives the number of data qubits, the number of logical qubits and the distance of a code.*

Each patch is a Steane code at distance 3.
Patch A holds the magic state |H⟩ = cos(π/8)|0⟩ + sin(π/8)|1⟩, which lies halfway between |0⟩ and |+⟩.
I encoded this state into the patch directly from one physical qubit,
and didn't use the cultivation procedure that the paper's figure uses to prepare a magic state at a high fidelity.
Patches B and C start in |+⟩ and |0⟩.
A CNOT gate is then applied from each qubit of B to the matching qubit of C,
which leaves B and C in the entangled state |Φ<sup>+</sup>⟩.
Patch D holds |+⟩, so the four patches have the same three kinds of input
as the six patches in the paper's figure.

The escape is one round in which 12 parity checks of the new code are measured, six of each type.
This uses 12 more qubits as their measure qubits.
In the ideal circuit the 28 data qubits then form a single two-block group-algebra code,
which holds four logical qubits at distance 5.
The paper gives the conditions under which each patch's logical qubit
becomes one logical qubit of the new code with its state unchanged,
and this 28-qubit code satisfies them.
Its ideal escape distance, the paper's measure of protection during the escape,
is 3, the same as the distance of the patches.
The data qubits are read out right after this one round.
As a reference, I also ran the same circuits without the escape,
where the four patches are prepared and then read out.

`ibm_phoenix` only has CZ gates between neighboring qubits on its 12 × 10 grid,
so the routed circuit uses extra gates to move the data qubits around the grid.
The paper simulates the escape of six Steane patches into a 42-qubit code, with three rounds of checks,
and it supplies that circuit.
Routed for `ibm_phoenix`, that circuit came to 10,722 CZ gates.
So I used the paper's construction to make a smaller code from four patches,
which isn't one of the codes in the paper, and measured a single round of checks.
The routed circuit with the escape has 574 CZ gates on 40 qubits.
By IBM's calibration data, these gates have an average error of 1.4 × 10<sup>−3</sup> each.
Without the escape, the circuit has 148 CZ gates.

## Results

At the end of each shot, all 28 data qubits are read out in the X basis or all in the Z basis.
This readout gives the logical value of each patch, and the same bits also give the parity checks of the matching type.

The checks show the change of code without any shots being discarded.
Without the escape, each Steane check passed in 88% to 98% of the shots,
and each of the 12 checks that the escape measures passed half the time, as random outcomes do.
After the escape each Steane check passed about half the time,
and each measured check agreed with its measure qubit in 72% to 82% of the shots.

For the logical states, a shot was kept only if every check of the matching type passed.
Without the escape, these are the checks of the four Steane codes.
After the escape, six of them are the measured checks of the new code,
and each one has to agree with the random outcome of its measure qubit.
The other six are products of Steane checks from different patches that the new code keeps.

Table 1 gives the results in the kept shots,
out of 50,000 shots in each basis without the escape and 200,000 after it.
To be clear, this is error detection in a single round, and the new code wasn't run as a memory.

| | Without the escape | After the escape | Noise model, after the escape |
|---|---|---|---|
| Shots kept | 67% | 11% | 14% |
| A, fidelity with \|H⟩ | 0.998(2) | 0.993(2) | 0.993 |
| B and C, bound on the fidelity of the pair | 0.9988(2) | 0.9919(6) | 0.991 |
| D, fidelity with \|+⟩ | 0.9998(1) | 0.9981(3) | 0.998 |

*Table 1. Results for the four logical qubits in the shots that passed every check, without the escape and after it.
A number in parentheses is one standard error in the last digit, from shot noise.
The last column is the prediction of a noise model built from IBM's calibration data for that day.*

I scored the pair on B and C from its XX and ZZ correlations, which are both +1 for the ideal pair.
The average of the two measured correlations is a lower bound on the pair's fidelity with the ideal entangled state,
and any pair with a fidelity above 0.5 is entangled.
I combined X and Z readouts to estimate the fidelity of A and the bound for the pair.
This assumes that the shots kept in the two bases describe the same logical state,
even though each basis keeps its shots on its own checks.

![The measured X and Z values of logical qubit A at eight prepared angles, without the escape and after it](/assets/in-place-escape/fig2-states.png)

*Figure 2. Logical qubit A at eight prepared angles, without the escape (left) and after it (right).
Each point is the measured ⟨X⟩ and ⟨Z⟩ of A for one prepared state.
An ideal state lies on the circle, at the end of one of the eight spokes.
The filled points use the shots that passed every check, and the open points use every shot.
The shaded square holds the stabilizer states and their mixtures, which are the states without magic,
and |H⟩ lies outside it.
The error bars are smaller than the points.*

To test more states than |H⟩,
I also prepared patch A at eight angles in the plane of ⟨X⟩ and ⟨Z⟩, one of which is |H⟩.
As shown in Figure 2, logical qubit A follows the prepared state at all eight angles after the escape.
In the kept shots its fidelity with the prepared state was between 0.986 and 0.997,
compared to between 0.990 and 0.999 without the escape.

The circuits, raw shots and code needed to reproduce these results
are available [on GitHub](https://github.com/paul-gauthier/in-place-escape).
Before routing, the circuit is equivalent to a 62-line Qiskit program.
As with the earlier posts,
AI agents wrote the code and ran the experiments under my direction.
This one day project cost $94 in processor time.

## Related work

- Gu and co-workers, [arXiv:2612.29389](https://arxiv.org/abs/2612.29389),
  introduced in-place escape, gave the conditions under which it preserves the logical states,
  and simulated escapes into 42-qubit and 170-qubit codes.
- Yu and co-workers, [arXiv:2612.05984](https://arxiv.org/abs/2612.05984),
  Liu, Xu and Ding, [arXiv:2612.17257](https://arxiv.org/abs/2612.17257),
  and Butt and co-workers, [arXiv:2612.17243](https://arxiv.org/abs/2612.17243),
  proposed loading magic states from several small codes into one qLDPC code, each with simulations.
- Lee, [arXiv:2612.16440](https://arxiv.org/abs/2612.16440),
  proposed cultivating a magic state in a small code and growing it in place into a larger high-rate qLDPC code
  such as the gross code, also with simulations.
- Lin and Pryadko, [arXiv:2306.16400](https://arxiv.org/abs/2306.16400),
  introduced the two-block group-algebra codes.
- Gidney, Shutty and Jones, [arXiv:2409.17595](https://arxiv.org/abs/2409.17595),
  introduced magic state cultivation, where a magic state is grown in a small code and then escapes into a larger one.
- Rosenfeld and co-workers at Google, [arXiv:2512.13908](https://arxiv.org/abs/2512.13908),
  cultivated a magic state in a distance-3 color code on Willow and grafted it in place into a distance-5 code.
- Liao and co-workers at Q-CTRL, [arXiv:2611.22035](https://arxiv.org/abs/2611.22035),
  cultivated a magic state in a Steane code on `ibm_phoenix` and moved it into a distance-5 code,
  both in place and by lattice surgery, with up to ten rounds of error correction after the escape.
- Shalby and co-workers at Google and UC Riverside, [arXiv:2610.21357](https://arxiv.org/abs/2610.21357),
  joined four surface-code patches in place into one code with two logical qubits, as a memory experiment.
- Brown and co-workers, [arXiv:2612.02257](https://arxiv.org/abs/2612.02257),
  teleported resource states from a Steane code into one logical qubit of a 30-qubit code that holds eight,
  on Quantinuum's Helios.
- Wang and co-workers, [arXiv:2505.09684](https://arxiv.org/abs/2505.09684),
  and Liu and co-workers, [arXiv:2612.22522](https://arxiv.org/abs/2612.22522),
  ran an 18-qubit qLDPC code with four logical qubits on superconducting chips with long-range couplers,
  and Liu and co-workers prepared an entangled pair inside that code.
