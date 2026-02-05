# CST Roadmap

This outlines staged development to turn CST from spec to prototype. Focus on verifiable, minimal implementations first.

## v0.1: Core Invariant Enforcement (Single-Agent)
- Define authority chain data structures (e.g., signed delegation objects).
- Implement Authority Conservation + Freeze on Ambiguity in pseudocode/Python.
- Basic tests: reject escalation, freeze on unclear input.

## v0.2: Clarity Kernel Prototype
- Simple MD-1 metric (e.g., embedding distance via sentence-transformers).
- Integrate with freeze logic.
- Example: halt on semantic drift in a toy delegation scenario.

## v0.3: Minimal MAG-1 (Multi-Agent Basics)
- 2-3 agents with scoped fusion.
- Enforce No Implicit Fusion.
- Tests for freeze propagation.

## Future
- Full Omega-Scan static checker.
- Domain frameworks (e.g., for scheduling agents).
- Formal proofs for invariants.

Track progress via GitHub Issues/Projects.