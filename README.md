# Subagent Orchestration Patterns Lab

An interactive laboratory showcasing modern multi-agent design patterns and context optimization strategies.

## Abstract (Presentation Pitch)
*As LLM-based agents take on increasingly complex tasks, monolithic agents often struggle "context pollution" when context growth leads to recall loss and high token costs. This project demonstrates **Subagent Orchestration** techniques designed to isoldate specific tasks into specialized subagents, thereby tightly bounding context scope and parallelized execution. We demonstate four foundational Agent patterns that enable strongly managed context: Inline Tool, Fan-Out, Agent Pool, and Teams.*

## Features

This project visualizes four foundational multi-agent design patterns:
1. **Pattern 1: Inline Tool (Subagent as Function)** - Synchronous and asynchronous delegation to specialized agents.
2. **Pattern 2: Fan-Out (Parallel Wait)** - Spawning multiple agents concurrently for map-reduce style workloads.
3. **Pattern 3: Agent Pool (Persistent Mailbox)** - Maintaining persistent state across interactions via isolated mailboxes.
4. **Pattern 4: Teams (Decentralized Peer-to-Peer)** - Complex multi-agent coordination without a central orchestrator.

## Quick Start

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the application server:
   ```bash
   python3 -m subagent_patterns.server
   ```
3. Open the UI at `http://localhost:8080` (or the port specified in your console).

## Live Execution

The lab supports local execution via mocked responses, as well as live LLM execution by plugging into Ollama Cloud or Cerebras inference APIs via the UI configuration panel.
