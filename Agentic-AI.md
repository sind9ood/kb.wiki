### Foundation Models (Cognition Layer)
### Planning, Reasoning & Control
* Instruction prompt (vis ADK or Playbook) VS flow/page design (Dialogflow)
### Knowledge & Infrastructure
### Infrastructure & Systems
### Tool Use & Action Layer
* OpenAPI, APIgee for external APIs
### Memory Systems
* Short term memory: Session state - Direct access or through callback context
### Agent orchestration and coordination
#### Pattern A: Supervisor / Orchestrator
```Agent A → hands off → Agent B → Agent C```
* One central agent:
  * plans tasks
  * routes to specialized agents
* Other agents are treated as tools
#### Pattern B: Handoff (decentralized agents)


#### Overhead of multiple agents
* Exponential Token Consumption: Each agent interaction requires LLM calls
* "Coordination Tax": Agents must share context, update states, and negotiate, which creates a "coordination tax"
* Increased Latency: What should execute in parallel often gets serialized by coordination steps
* Component Failure: The system becomes more fragile
* Deadlocks
* Debugging Difficulty
### Safety, Alignment & Governance
* Design the roles of help desk agents with allowed activities
* Don't expose sensitive information like acc number
### Evaluation & Monitoring
* Monitoring: Tool failure tracking
* Evaluation: Next Route, Tool calls, States, Success criteria, 
  * Simulation environment, Grounded on historical data
  * Test case management/generation
### Human Interface
* Chat UI
* Feedback loops
