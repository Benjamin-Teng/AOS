<!-- markdownlint-disable MD033 MD041 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/poster/hero-dark.png">
  <img src="assets/poster/hero-light.png" width="100%"
    alt="AOS. One agent. Many computers. Pip, a cream pixel robot in a red scarf,
    waves beside a desktop computer. A matching pair of green eyes
    looks out from its screen.">
</picture>

# AOS: a proposed operating system for AI agents

English · [繁體中文](README.zh_tw.md)

**[AOS Architecture Specification v1](ARCHITECTURE.md)**

The goal is simple: when you switch tools or computers, your agent can
pick up where it left off.

Pip is the AOS mascot, carrying a memory chip from one computer to another.

## The vision

These three ideas are where AOS is headed. None of them is built yet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/poster/vision-dark.svg">
  <img src="assets/poster/vision-light.svg" width="100%"
    alt="Pictures of the three ideas. 1: Pip on a desktop screen, then on a
    laptop. 2: a memory chip with a clock, between filled and empty
    blocks. 3: a computer wired to a phone, an AI server, and a storage box.">
</picture>

1. **Identity**: your agent would stay the same agent on every computer.
2. **Memory**: work history and schedule would travel with the agent, like a chip
   it carries.
3. **Infrastructure**: a computer would connect to many kinds of hardware
   nodes. The AI server in the picture is only an example.

## Roadmap

> **Project vision** — The capabilities below are planned.
> None are available yet.

![An agent watches an orca, carries a chip, then connects devices.][islands]

### Short term · Observe how work happens

Orca would remain the main development tool. AOS would run in the
background with read-only access, observing the workflow without changing
files or taking action.

### Medium term · Keep the same agent across tools

An agent would keep its identity, work history, and schedule when you
switch tools. For example, you could schedule a task in one tool and
check it in another.

### Long term · Coordinate work across computers

The long-term goal is a standalone operating system built on the Linux
kernel. Each device would be a node an agent could use for a task.
An agent could work on your desktop and send a compute-intensive job
to an AI server, for example.

[islands]: assets/aos-islands.png
