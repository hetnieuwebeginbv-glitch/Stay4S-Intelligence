# Stay4S Knowledge Graph

## Agent Registry

### Active Agents

| Agent | Type | Status | Source |
|-------|------|--------|--------|
| Boss (Orchestrator) | TypeScript | Active | opencode-worker-fleet |
| Researcher | Python | Active | opencode-worker-fleet |
| Planner | Python | Active | opencode-worker-fleet |
| Coder | Python | Active | opencode-worker-fleet |
| Summarizer | Python | Active | opencode-worker-fleet |
| Data Processor | Python | Active | opencode-worker-fleet |
| Reviewer | Python | Active | opencode-worker-fleet |
| Custom | Python | Active | opencode-worker-fleet |

### AetherBridge Agents (Phone)

| Agent | Status | Purpose |
|-------|--------|---------|
| Privacy Guard | Active | Privacy monitoring |
| Context Collector | Active | Context gathering |
| Device Agent | Active | Device management |
| Battery Optimizer | Active | Battery optimization |
| Security Monitor | Active | Security monitoring |
| Glyph Controller | Active | Glyph interface control |

## Relationship Map

```
Boss → Workers (HTTP)
Phone → AetherBridge → Agents (local)
Stay4S-Intelligence → Prompts → Schemas → Templates
```
