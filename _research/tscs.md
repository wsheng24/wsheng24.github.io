---
title: "Learning Zero-Shot Coordination via a Scalable Two-Stage Coordination Shaping Framework"
collection: research
type: "AAAI 2027 Conference Paper"
permalink: /research/tscs
venue: "Purdue University, Computer Science"
location: "West Lafayette, IN"
order: 1
---

Two-Stage Coordination Shaping (TSCS) is a research project on zero-shot coordination for human-machine teaming, focused on training AI teammates that can work with people they have never met, without human data in the training loop. Most prior work studies one human with one AI. TSCS extends this to teams of two humans and one AI, where the AI must fit into coordination that is also forming between the humans.

This work was [accepted](https://arxiv.org/abs/2605.15400) as:

Sheng, W., & Paleja, R. (2027). "Learning Zero-Shot Coordination via a Scalable Two-Stage Coordination Shaping Framework." In Proceedings of the AAAI Conference on Artificial Intelligence ([AAAI](https://aaai.org/)).

Motivation
======

<img src="/images/tscs_demo.gif" alt="Three agents passing ingredients in the Pipeline layout" width="540" height="460"> <br>
*Three agents coordinating in the Pipeline layout.*

Zero-shot coordination trains an agent to collaborate with unseen partners at test time. A common recipe has two stages: first simulate a population of partners, then train a best-response agent against that population. Both stages depend on discovering coordination patterns that are diverse and also perform well. When rewards are sparse, this is hard: the intermediate steps of teamwork, such as passing an ingredient across a counter, earn nothing until the whole chain succeeds. The problem grows with team size, where standard cooperative MARL methods fall well short of a simple passing heuristic.

Method Overview
======

<img src="/images/tscs_overview.png" alt="Diagram of the two TSCS stages" width="800" height="379"> <br>
*Overview of TSCS.*

TSCS adds coordination-shaping signals to both stages. Stage 1 builds on [ISCS](/research/iscs): an influence reward encourages actions that create follow-up opportunities for teammates, and a diversity reward keeps teams from collapsing to the same convention, which gives a pool of diverse, cooperative teams. Stage 2 trains a predictor that recognizes which team style an ongoing game resembles, and rewards the best-response agent when the game moves toward the styles of higher-performing teams.

Human Study
======

<img src="/images/tscs_user_study_1.png" alt="Two participants playing Overcooked with an AI teammate" width="49%"> <img src="/images/tscs_user_study_2.png" alt="Another pair of participants playing Overcooked with an AI teammate" width="49%"> <br>
*Participants playing with an AI teammate.*

We evaluated TSCS with 30 participants on a web-based version of Overcooked. Ten participants each played with one AI teammate. The other twenty formed ten pairs, and each pair played with one AI teammate, which is to our knowledge the first Overcooked-AI study with two-human-one-AI teams.

Every participant or pair played with three AI partners, TSCS and two population-based baselines, on three kitchen layouts: Forced Coordination, Pipeline, and Asymmetric Advantages. The partner order was randomized, and participants were not told which AI they were playing with. Talking was not allowed during the games, so coordination had to come from observed actions alone. The game advanced only after every player had acted, so the AI gained no advantage from reacting faster than people.

TSCS gave its clearest gains on the layouts that need long chains of teamwork. With one human teammate, it significantly outperformed both baselines on Pipeline, and with two human teammates, it did so on Forced Coordination. It also reached the highest average score in most of the remaining settings, although those differences were not statistically significant.

Project Outcome
======

This project introduced TSCS, a framework that strengthens both stages of zero-shot coordination with coordination-shaping signals. The results suggest that covering diverse partners is not enough on its own: pairing it with signals that favor productive coordination helps most when rewards are sparse and teamwork is hard to discover. The code and the game logs from the human study are available on [GitHub](https://github.com/SCALE-Robotics-Lab-Purdue/TSCS).

Two directions remain open. The benefit of Stage 2 depends on Stage 1 finding teams that are distinguishable in the first place, so tasks with one dominant strategy leave it little to work with. The human study also covered a single domain without verbal communication, and richer settings, such as teams that can talk to each other, are a natural next step.
