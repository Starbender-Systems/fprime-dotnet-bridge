# F' ↔ C# Out-of-Process Bridge Architecture
## Objective
The objective of this project is to provide a F' to .NET adapter implementation given the following implementation constraints:
- Preserve F' real-time characteristics
- Isolate managed runtime behavior (GC, threading, faults)
- Provide a clean, versioned integration boundary
- Enable independent deployment and evolution 
---

## High-Level Architecture

![Architecture Workflow](./Architecture-Workflow.png)

__The **InteropAdapter is the ONLY integration point** between F' and C#.__

---

## Core Components

### 1. F' Calling Component
- Uses a typed output port:
  - `BridgeRequest`
- Receives responses via:
  - `BridgeResponse`

### 2. InteropAdapter (C++)
- Active F' component
- Responsibilities:
  - Validate requests
  - Serialize payloads
  - Manage correlation IDs
  - Track pending requests
  - Handle timeouts
  - Translate responses back into F' ports/events

### 3. Transport Layer
- Out-of-process communication
- Options:
  - TCP (recommended default)
  - Unix domain sockets
  - UART?
  - Named pipes? (Windows, possible but unlikely of value)

- Responsibilities:
  - Message framing
  - Delivery guarantees
  - Correlation tracking

### 4. C# Service (Out-of-Process)
- Runs independently of F'
- Handles:
  - Business logic
  - External integrations
  - Non-real-time processing
- Single mux service or per F' adapter?

---

## FPP Contract

### Ports

```
port BridgeRequest(
  correlationId: U32,
  opcode: U32,
  payload: Fw.Buffer
)

port BridgeResponse(
  correlationId: U32,
  status: U32,
  payload: Fw.Buffer
)
```

---

## Adapter Component (FPP)

```
active component InteropAdapter {

  sync input port requestIn: BridgeRequest[8]
  output port responseOut: BridgeResponse[8]

  sync input port schedIn: Svc.Sched

  async command Reconnect

  event Connected severity activity high format "Bridge connected"
  event Disconnected severity warning high format "Bridge disconnected"
  event RequestTimeout severity warning high format
    "Timeout corr={} opcode={}"

  telemetry InFlight: U32
  telemetry ConnectedState: U32
}
```

---

## Message Envelope (Wire Format)

```
struct BridgeMessage {
    uint32_t length;
    uint32_t messageType;
    uint32_t correlationId;
    uint32_t componentId; // Only needed if MUXing
    uint32_t opcode;
    uint8_t  payload[];
};
```

---

## Data Flow

1. F' component calls `BridgeRequest`
2. Adapter receives request
3. Adapter:
   - Validates input
   - Registers pending request
   - Serializes message
   - Sends via transport
4. C# service processes request (mux/routing if implemented)
5. Response sent back (payload TBD)
6. Adapter:
   - Matches correlation ID
   - Emits `BridgeResponse`
7. F' component handles response

---

## Adapter Design Rules

### DO
- Keep input handlers fast and non-blocking
- Use correlation IDs for all requests
- Enforce payload size limits
- Emit telemetry and events for observability
- Use scheduled ticks for timeout processing

### DO NOT
- Block inside port handlers
- Call managed code directly
- Share memory structures across boundary
- Assume transport reliability

---

## Threading Model

- F' → Adapter: synchronous port call
- Adapter → Transport: async / queued
- Transport → Adapter: callback or polling
- Adapter → F': output port invocation

---

## Failure Handling

| Failure Type | Handling |
|-------------|----------|
| Transport down | Emit Disconnected event |
| Timeout | Emit RequestTimeout + response |
| Protocol error | Emit ProtocolError |
| Duplicate correlation ID | Reject request |

---

## Observability

### Telemetry
- InFlight requests
- Connection state

### Events
- Connected / Disconnected
- Timeout
- Protocol errors

---

## Extension Points

- Replace transport implementation
- Add message compression
- Add authentication/encryption
- Add batching support

---

## Minimal Implementation Checklist
### F' Bridge Adapter
- [ ] Define FPP ports
- [ ] Implement InteropAdapter (C++)
- [ ] Implement transport client
- [ ] Add pending request tracking
- [ ] Add timeout handling
- [ ] Wire into topology
- [ ] Add events and telemetry

### .NET Library
- [ ] Implement transport service
- [ ] Implement request handler
- [ ] Implement response sender

### .NET Sample SignalGen service
- [ ] .NET Sample SignalGen service

---

## Codex Usage Notes

This file is intended to:
- Provide architectural grounding for AI-assisted development
- Serve as a stable reference for generating:
  - FPP definitions
  - C++ adapter code
  - Transport implementations

### Recommended Prompt Pattern
> "Using the Out-of-Process Bridge architecture, generate..."

---

## Version

Generated: 2026-03-31T21:04:19.727957 UTC
