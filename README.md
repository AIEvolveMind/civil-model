# Civilization Model (Civ)
An Open-Ended Symbolic World for Long-Horizon Embodied Tasks

> Design Principles, Runtime Mechanisms, Skill-Library Transfer, and a Robotic Coffee-Making Experiment

**Version**: 1.0  
**Date**: 2026-Oct–Nov  
**Author**: to be completed by the project lead

## Abstract
This repository contains the implementation, experiment logs, artifacts, and acceptance report for the Civilization Model (Civ).

Civ is a symbolic open-ended world designed to study long-horizon embodied tasks: rather than relying on physical simulation or black-box large-model planning, it builds a verifiable recipe graph, discipline gates, phase transitions, and a continuously maintained skill library. Agents discover, diffuse, and reuse knowledge through teaching, public knowledge pool, cultural broadcast, and self-growth.

The paper reports a reproducible 4,000-step autonomous run with up to 500 agents, the emergence of roles and civilization phases, and the transfer path from the symbolic skill library to robot task execution. A simulated coffee-making task demonstrates that the same skill abstraction can support long-horizon planning, curriculum evaluation, and behavior-tree generation for robotic agents.

The core claim: open-ended novelty is valuable only when it can be audited, measured, and reused downstream by robots and embodied agents.

## Highlights
- A deterministic symbolic civilization world with 21 materials, 26 virtual keys, 62 preset recipes, and open-layer self-growth
- Four structural design principles for diagnosable open-ended learning
- A skill library with open admission + maintenance mechanisms, six access points for agent decision-making
- Phase transitions: primitive → agricultural → industrial → information → open
- Full experiment: 4,000-step run, metrics, failure counters, knowledge diffusion statistics
- Robot grafting architecture: cognition / execution / safety separation, task-domain plugin layer
- Simulated coffee task: 26 solvable curriculum tasks, policy comparison, learning from scratch
- Reproducible: fixed seed, `PYTHONHASHSEED=0`, golden log, structural audits

## Repository Structure
