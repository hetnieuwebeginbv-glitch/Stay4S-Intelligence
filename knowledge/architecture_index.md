# Stay4S Architecture Index

## Current Architecture

### Stay4OS (Android ROM)

Target: Nothing Phone 3a (asteroids)
Base: LineageOS 23.2 (Android 15)
Device Tree: carlyle-felix → hetnieuwebeginbv-glitch fork
Kernel: carlyle-felix lineage-23.2
Status: Boot confirmed working

### Boss Worker Fleet

Boss: TypeScript (Express REST API)
Workers: Python (7 types)
Communication: HTTP with retry/backoff
Database: SQLite
Status: Active

### AetherBridge

Platform: Python (Flask)
Agents: 6 local agents
Status: Running on phone

## Proposed Architecture

### Stay4S Nexus
Status: Planned
Purpose: Central knowledge graph

### SAIP
Status: Planned
Purpose: Self-aware protocol

### MCP Hub
Status: Planned
Purpose: Model Context Protocol hub

## Architecture Decisions

See `adr/` directory for full ADR records.

## Pending Decisions

- Nexus hosting (local vs cloud?)
- SAIP protocol design
- MCP Hub implementation strategy
- Knowledge Vault persistence
