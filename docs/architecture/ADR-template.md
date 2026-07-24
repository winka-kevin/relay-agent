# Architecture Decision Record (ADR) Template

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-###]

## Context
Describe the issue or decision that prompted this ADR. Include relevant background, constraints, and requirements.

## Decision
State the decision clearly and concisely.

## Rationale
Explain why this decision was made:
- Advantages
- Disadvantages considered
- Trade-offs

## Consequences
- Positive consequences
- Negative consequences
- Implementation impact

## References
- Related decisions
- External documentation
- Implementation commits

---

## Example

### Status
Accepted

### Context
Our API needs to handle real-time updates efficiently. We need to choose between polling, WebSockets, and Server-Sent Events.

### Decision
Implement Server-Sent Events (SSE) for real-time updates.

### Rationale
- Simpler than WebSockets (no bidirectional overhead if not needed)
- Better than polling (reduces server load)
- Works with existing HTTP infrastructure
- Automatic reconnection support

### Consequences
- Client must maintain SSE connection
- Single connection per client
- No low-latency bidirectional communication (not needed)
