# Subject-Oriented Model of the Claude Code Agent Architecture

A subject-oriented process model of the **Claude Code** agent system (state 2026), described in the
modeling language **PASS** (Parallel Activity Specification Schema).

Every component of Claude Code is modeled as an active entity, a **subject**. Subjects cooperate only
by exchanging **messages**. The model has a **Subject Interaction Diagram (SID)** of the whole system
and a **Subject Behavior Diagram (SBD)** for each fully specified subject, for example the
Query (Loop): the agent core that calls the model, asks for permission, runs tools and feeds the
results back until the model answers without tool calls.

## Interactive model

**Open the model in the browser: https://matthesElstermann.github.io/Subject-Oriented-Model-of-the-Claude-Code-Agent-Architecture/**

The viewer is a single, self-contained HTML file (`index.html`), so it also works offline once
downloaded. Click a subject in the SID to open its behavior diagram; notes explain each element.
Downloadable snapshots are attached to the [releases](../../releases).

## Authors

Matthes Elstermann (Chair for Software Engineering, Department of Information Systems,
University of Münster), together with the students Theo Westphal, Fynn Lasthoff and Luna Brand.

Modeled in MS Visio with the ALPS Visio Add-In; exported with its interactive HTML exporter.

---
*This is an independent academic model. Claude and Claude Code are products of Anthropic;
the model describes the system from the outside and is not affiliated with or endorsed by Anthropic.*
