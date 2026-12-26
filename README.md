<!-- markdownlint-disable MD033 -->
<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo/aos-cream.svg">
    <img src="assets/brand/logo/aos-ink.svg" width="320"
      alt="AOS in pixel letters, with the robot Pip as the letter O">
  </picture>
</h1>

English · [繁體中文](README.zh_tw.md)

**[AOS Architecture Specification v1](ARCHITECTURE.md)**

![A desktop computer with AOS on the screen.][desktop]

AOS is a proposed operating system for AI agents. The goal is simple:
when you switch tools or computers, your agent can pick up where it left off.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/icon/pip.svg">
  <img src="assets/brand/mascot/pip.png" width="200"
    alt="Pip, a cream robot with green eyes and an orange light on top">
</picture>

Pip is the AOS mascot, carrying a memory chip from one computer to another.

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

[desktop]: assets/aos-desktop.png
[islands]: assets/aos-islands.png
