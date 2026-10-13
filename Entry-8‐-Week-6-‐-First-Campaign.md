# Lab Exercise: Post-Exploitation and Local Privilege Escalation Operations

## Objective
#### Students will simulate a Red Team operation involving initial access, reconnaissance, data exfiltration, and local privilege escalation. The exercise requires students to document their methodology in a formal penetration testing report and articulate the technical weaknesses exploited during each phase.

#### For screenshots, do not piece together long output. Generally, showing the command and the first few lines of output is sufficient

***

## Phase 0: RAT Development
#### Objective: Create and explain the options used to create a RAT and set up a listener.

1. Create two RATs using msfvenom’s reverse_https meterpeter module and don’t use a port below 12000.
2. Set up one listener for the Phase 1 attack below.

### Documentation Requirement for Phase 0
* **Report Section:** Document the exact commands used to generate the payloads and configure the listener. For each parameter set using set, provide a brief justification explaining why that specific value was selected (e.g., matching the LHOST from payload generation, selecting a high port for stealth).