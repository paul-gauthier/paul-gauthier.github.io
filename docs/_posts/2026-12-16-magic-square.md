---
title: "The quantum magic square game"
date: 2026-12-16
excerpt: "I played the quantum magic square game on ibm_phoenix, IBM's 120-qubit cloud quantum computer. Using just the 4 qubits that the game requires, Phoenix won 99.19% of 450,000 rounds. Using 8 qubits, it won 99.47%."
image: "/assets/magic-square/fig3-search.png"
social_image: "/assets/magic-square/fig3-search-social.png"
image_alt: "Every game played on ibm_phoenix as a dot, by game number and win rate, next to the chip with the layouts of the two circled scores"
unlisted: true
---

On December 13 and 14, 2026, I played the quantum magic square game on `ibm_phoenix`, IBM's 120-qubit cloud quantum computer.
Using just the 4 qubits that the game requires, Phoenix won 99.19% of 450,000 rounds.
Using 8 qubits, it won 99.47%.
The 4 extra qubits are helpers that hold copies of the answers to reduce readout errors,
and I'm not aware of any earlier magic square game that tried this.
The best earlier score I could find was 98.30%, from a 4-qubit game on Google's Willow processor,
which was part of a broader paper on quantum-classical separation.

This was a quick, fun project.
Phoenix did great out of the box, winning 98.70% of the 4-qubit rounds in its very first game, on carefully chosen qubits.
That first job also included a version of the game with helper qubits to mitigate readout errors, which gave a big step up, to 99.19%.
Then less than a day of hill climbing found a few more winning improvements.

![Magic square scores reported by other groups, next to the two scores from this post](/assets/magic-square/fig1-scores.png)

*Figure 1. Scores reported by groups who have played the magic square game on a quantum computer,
next to the two scores from this post.
Each bar starts at 88.9%, the limit for classical players.*

## The game

The magic square game is played by two cooperating players, Alice and Bob, who can't communicate once the game starts.
A referee picks a random row of a 3x3 grid for Alice and a random column for Bob.
Alice fills in her row with three values of +1 or -1 whose product is +1,
and Bob fills in his column with three values whose product is -1.
They win if they put the same value in the square where the row and the column cross.

![One round of the magic square game, with Alice's row, Bob's column and the referee's check](/assets/magic-square/fig2-game.png)

*Figure 2. One round of the game.
Alice gets row 2 and Bob gets column 3, and each fills in their own line without seeing the other's.
The referee compares the square where the row and the column cross, and they win because both put -1 there.*

Suppose Alice and Bob each fill out their own copy of the 3x3 grid before the game starts.
If you multiply Alice's 9 numbers together you get +1, since each of her 3 rows multiplies out to +1.
Doing the same thing with Bob's 3 columns gives -1.
So there's at least one square where they disagree.
The best they can do is agree on 8 of the 9 squares, winning 88.9% of the time.
This limit holds no matter what classical information the players share before the game starts.

But quantum mechanics allows Alice and Bob to win every round if they share two pairs of entangled qubits
and make the measurements described by Mermin and Peres.
Alice holds one qubit from each pair and Bob holds the other two.
Each player applies a few gates to their own two qubits, depending on their question, and then reads them out.
This gives two of their three answers, and the third one follows from the product rule.

## The first game

Phoenix won 98.70% of 45,000 rounds in its very first game,
on four qubits that were picked using a noise model built from IBM's calibration data and my own earlier test jobs on Phoenix.
This was already a bit better than any of the published results I'm aware of.

That first job also ran a 10-qubit version of the game using the same 4 qubits and 6 helper qubits.
It won 99.19% of its rounds, 0.49 points more than the plain 4-qubit game.

Alice and Bob lost some rounds because a 0 was read out as a 1 or vice versa.
In the 10-qubit game, three of the four answer qubits each had two neighboring helpers.
Just prior to readout, each of these three bits was copied to its two helpers.
For example, if Alice reads a 0 from one of her qubits and a 1 from both copies, she uses the 1.
This majority vote corrects a single readout error in any of the three qubits.
Of course, if the answer was wrong to begin with, Alice has simply made two copies of the wrong answer.

Alice and Bob each make their own copies, so none of the gates involving the helper qubits connect Alice to Bob.

## Hill climbing

Two AI agents, Neon and then Fable, did the hill climbing by running a closed loop of jobs against Phoenix,
19 more jobs over the next 16 hours.
Typically they'd try several variations side by side in one job and keep the ones that did best.
As shown in Figure 3, most of the improvement came in the first 100 games.

![Every game played on ibm_phoenix as a dot, by game number and win rate, next to the chip with the layouts of the two circled scores](/assets/magic-square/fig3-search.webp)

*Figure 3. Every game played on `ibm_phoenix`.
Each dot is the win rate of one version of the game in one job.
Most of the improvement came in the first 100 games.
The circled dots are the two scores at the top of this post.
Each layout was picked from earlier, shorter games and then played again for 450,000 rounds.
Most of the higher dots are short games, where chance moves the score more.*

One of the first things they tried was playing the game on different sets of 4 qubits on Phoenix.
A 12-qubit version of the game with 8 helpers scored 0.26 points higher than the original 10-qubit version when they were run side by side.

But the best result in the longer runs that night was obtained with just 4 helpers.
This only allows for one copy of each answer bit, so there's no way to break a tie with a majority vote.
If Alice reads a 0 from her qubit and a 1 from the copy, which should she use?

Normally IBM returns a 0 or a 1 when you measure a qubit.
But you can also ask for the analog signal used to decide if it was a 0 or a 1.
Alice's 0 might have barely qualified as a 0, while the 1 was very clearly a 1.
By using both signals to decide which answer was more likely, the 8-qubit version won 99.47% of 450,000 rounds.

The same 8-qubit layout only won 96.63% the next morning.
The searches that day found other layouts with helpers that came close, but none that did clearly better.
As shown in Figure 4, the 8-qubit layout copies each answer bit to a neighboring qubit.

![The 4-qubit and 8-qubit layouts on the ibm_phoenix chip](/assets/magic-square/fig4-layouts.png)

*Figure 4. The 4 and 8 qubit layouts on `ibm_phoenix`.
Each layout is shown on a 5x5 section of the 120-qubit chip.
Each thick black line connects the two qubits of an entangled pair.
The colored lines connect each player's own qubits and helpers.
Unused qubits are shown in gray, along with the couplers between neighboring qubits.
The short gray lines around the edges connect to the rest of the chip.*

The plain 4-qubit game reached 99.19% in the final run, up from 98.70% in the first game.
To two decimal places, that's the same score the 10-qubit version got on the very first try.

Three of the four changes that improved the 4-qubit score had to do with readout.
Even without any copies it helped to decode the 0's and 1's from the analog signals.
IBM also provides an alternate readout pulse called `measure_terminal`, which worked better in the 4-qubit game.
The decoding was further improved by taking into account the possibility that a qubit started out as a 1
and decayed to a 0 while it was being read out.
The other improvement was to apply the gates that depend on each player's question as early as possible.
In separate comparisons, each change was worth between 0.09 and 0.17 points.

The code and data to recompute my scores are [on GitHub](https://github.com/paul-gauthier/magic-square).
Scores based on 450,000 rounds have a standard error of about 0.01%.

## AI-assisted workflow

Unlike my other recent projects, this one ran mostly on autopilot.
AI agents wrote the code and ran the experiments in a loop much like Karpathy's
[autoresearch](https://github.com/karpathy/autoresearch), but against a cloud quantum computer instead of a GPU.
It cost about $300 in processor time.

## Related work

- The magic square game: [Mermin](https://doi.org/10.1103/PhysRevLett.65.3373),
  [Peres](https://doi.org/10.1016/0375-9601%2890%2990172-K),
  [Cabello](https://doi.org/10.1103/PhysRevLett.86.1911)
  and [Aravind](https://doi.org/10.1023/A:1021272729475).
- Google Quantum AI and collaborators, [Science 394, 870](https://doi.org/10.1126/science.aec3042),
  won 98.30% on 4 Willow qubits.
- Kirpitch, in a [report on Zenodo](https://doi.org/10.5281/zenodo.24534399),
  won 96.23% on IBM's Kingston chip.
- Westrick, in a [report on Zenodo](https://doi.org/10.5281/zenodo.22150808),
  won 94.61% on IBM's Fez chip.
- Kelleher and Holweck, [arXiv:2505.21243](https://arxiv.org/abs/2505.21243),
  won 93.50% on IBM's Marrakesh chip.
- Günther and co-workers, [Quantum Sci. Technol. 7, 015009](https://doi.org/10.1088/2058-9565/ac3386),
  and Hicks and co-workers, [Phys. Rev. A 105, 012419](https://doi.org/10.1103/PhysRevA.105.012419),
  copied qubits onto extra qubits before readout to reduce readout errors on IBM chips.
- D'Anjou and Coish, [Phys. Rev. Lett. 113, 230402](https://doi.org/10.1103/PhysRevLett.113.230402),
  showed how to combine the analog readout signals of a qubit and its copies.
- Zhang and co-workers, [arXiv:2610.18482](https://arxiv.org/abs/2610.18482),
  classified the analog readout signals of a qubit and its copy together on IBM chips.
- Gambetta and co-workers, [Phys. Rev. A 76, 012325](https://doi.org/10.1103/PhysRevA.76.012325),
  studied how a qubit's decay during readout affects the measurement.
- Nation and Treinish, [PRX Quantum 4, 010327](https://doi.org/10.1103/PRXQuantum.4.010327),
  used IBM's calibration data to rank the possible placements of a circuit on a chip.
