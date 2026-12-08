---
title: PushQuantum Hackathon 2026 in Munich
description: "Two challenges, by Planqc and Quantinuum: a compiler for a neutral-atom quantum computer and thermal state preparation."
date: 2026-11-20
endDate: 2026-11-22
dateLabel: 20–22 November 2026
location: Research Campus Garching (Munich)
result: 2nd place in the Quantinuum challenge and honourable mention in the Planqc challenge
gallery:
  - src: ./images/team.jpg
    alt: Eight QubiTO members in purple team T-shirts around the PushQuantum roll-up banner, some standing and some sitting on the floor of a campus atrium.
  - src: ./images/stage.jpg
    alt: Four QubiTO members in purple T-shirts on the stage of a lecture hall with four other people, under the words "QubiTO-gether" projected on the screen.
  - src: ./images/certificates.jpg
    alt: Four QubiTO members in purple T-shirts holding second-place certificates and chocolate Santas, in a row on stage with five other people.
---

During the third weekend of November, our team had the opportunity to take part in the PushQuantum Hackathon in Munich, organized by the PushQuantum student team. Over three days, we connected with peers from across Europe and tackled different challenges in quantum technologies, achieving remarkable results.

For the Planqc challenge, where we earned an Honorable Mention, we started from an often-overlooked insight: on a neutral-atom processor, the best circuit on paper is rarely the most efficient one on real hardware. To solve a logistics optimization problem involving bus stops on a two-zone architecture, we worked on two fronts. By exploiting the graph structure, we compressed the encoding from 12 to 8 qubits with no loss of information, designing a custom variational ansatz. In parallel, we developed a compiler that optimizes atom routing by merging movements and minimizing inter-zone shuttling, outperforming the naïve baseline compiler by 79.83% and reducing movement distance by a factor of 54 compared to the provided iHVA circuit.

Quantinuum challenged us to design a scalable algorithm to simulate a mixed state of 16 spin particles at varying temperatures. As temperature increases, qubits accumulate uncertainty, evolving into mixed states that are notoriously difficult to simulate. After reviewing established approaches in the literature, such as VQAs and dissipation algorithms, we developed a solution based on QUBO optimization. By generating a set of pure states and combining them via QUBO into a single mixed state while optimizing for macroscopic variables that are typically lost with conventional methods, we achieved high scores and more realistic simulations. We managed to place second in the challenge with our solution.

Our sincerest thanks go to all the participants, the partner companies, and especially the PushQuantum team for making this an unforgettable experience.
