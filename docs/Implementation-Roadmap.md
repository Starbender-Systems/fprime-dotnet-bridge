# Implementation Roadmap

## Purpose

This roadmap provides insight and tracking of the implementation plan for the fprime-dotnet-bridge project. It is organized as milestone work with task-sized items that can be tracked using the repository task template and completed as independently reviewable changes.

The roadmap assumes the project will produce three primary deliverables:

- `bridge-adapter`: an F' library containing the native C++ adapter and transport integration needed by an F' deployment
- `dotnet`: a .NET package used to implement the out-of-process managed service
- `samples`: sample code and reference deployment assets under `src/samples`

## Planning Assumptions

- The architectural source of truth is [Architecture.md](./Architecture.md).
- The C++ reference behavior should be checked against the local F' reference repository identified in src/fprime.
- The InteropAdapter remains the only integration point between F' and .NET.
- Transport should begin with TCP as the default implementation, while preserving a replaceable transport abstraction.
- The first milestone should favor correctness, observability, and bounded behavior over feature breadth.
- All implementation work should preserve F' real-time expectations by keeping port handlers fast and non-blocking.

## Delivery Milestones

- Milestone 1: Repository skeleton, contracts, and task scaffolding are in place.
- Milestone 2: Native bridge-adapter library can accept F' requests, serialize them, and send them through a transport client.
- Milestone 3: .NET service can receive requests and return correlated responses.
- Milestone 4: End-to-end request/response flow works in a sample topology with timeout and disconnect handling.
- Milestone 5: Packaging, documentation, and validation are ready for early adopters.

## Milestone 0: Foundation and Project Scaffolding

### Objective

Create the repository structure, conventions, and baseline decisions needed to implement the bridge safely and incrementally.

### Exit Criteria

- Repository paths for `bridge-adapter`, `dotnet`, and `samples` exist and match the project rules.
- The implementation task workflow is usable by contributors.
- Open architectural questions are recorded and reduced to explicit decisions or follow-up tasks.

### Tasks

#### Task 0.1: Establish repository layout and ownership boundaries

- Create the initial directory structure for `bridge-adapter`, `dotnet`, `src/samples`, `docs/tasks`, and any shared test assets.
- Define what code belongs on the F' side versus the .NET side.
- Record conventions for generated files, third-party dependencies, and sample assets.

Dependencies:
- None

Deliverables:
- Initial folder structure
- Initial project documentation
  - Architecture (draft)
  - Implementation Roadmap (draft)
  - Task Template
- Create starter task documents for the first implementation tasks.
- Define task naming and status update expectations in a concise contributor note if needed.

#### Task 0.2: Capture architecture and implementation feedback

- Submit proposed architecture and implementation plan for community review
- Review the current architecture for items that need explicit decisions before coding starts.
- Document choices such as payload size strategy, default timeout model, correlation ID allocation strategy, and protocol versioning approach.
- Record follow-up questions for transport portability, security, and deployment packaging.

Dependencies:
- Task 0.1

Deliverables:
- Decision log or architecture addendum
- Reduced ambiguity for downstream implementation tasks

#### Task 0.3: Prepare GitHub for public accessibility

- Prepare the repository for a maintainer-curated open source contribution model.
- Add contributor-facing repository documentation such as contribution guidance, security reporting guidance, and community conduct expectations.
- Add issue and pull request templates that support public intake while preserving maintainer control over planning and acceptance.
- Configure initial GitHub collaboration workflow elements such as code owners, issue labels, and branch protection-compatible review expectations.

Dependencies:
- Task 0.1

Deliverables:
- Repository contribution and governance documentation
- Initial issue and pull request templates
- Initial GitHub collaboration and triage configuration

## Milestone 1: Contract and Protocol Definition

### Objective

Define the stable contract between F' and .NET so that both sides can be implemented independently without semantic drift.

### Exit Criteria

- FPP port and component contracts are defined and reviewed.
- Wire protocol and message types are documented tightly enough to implement both endpoints.
- Serialization and validation rules are explicit, including error cases.

### Tasks

#### Task 1.1: Define FPP ports and adapter component contract

- Implement the `BridgeRequest` and `BridgeResponse` port definitions from the architecture.
- Define the `InteropAdapter` FPP component interface, including ports, command, events, and telemetry.
- Ensure queueing, port cardinality, and scheduling assumptions are documented.

Dependencies:
- Milestone 0 complete

Deliverables:
- FPP definitions for ports and component
- Initial topology integration notes

#### Task 1.2: Specify wire envelope and protocol semantics

- Document the message envelope fields and any additional metadata needed for versioning or status mapping.
- Define message types for request, response, connection lifecycle, and protocol error reporting if needed.
- Specify framing, endianness, maximum payload size, and invalid-message handling.
- Decide if the .NET side routing implementation will be multiplexed or one-to-one per F' adapter.

Dependencies:
- Task 1.1

Deliverables:
- Protocol specification document
- Mapping between F' contract fields and wire fields

#### Task 1.3: Define correlation, status, and timeout semantics

- Define how correlation IDs are allocated, reused, and rejected.
- Enumerate bridge status codes returned to F' callers.
- Define timeout ownership, timeout units, and expected behavior on expiration, disconnect, and duplicate responses.

Dependencies:
- Task 1.2

Deliverables:
- Correlation and error-handling rules
- Timeout behavior contract used by both implementations

#### Task 1.4: Define observability contract

- Translate the architecture telemetry and event expectations into concrete event names, payloads, and telemetry meanings.
- Add protocol-error observability that is mentioned in the architecture failure table but not yet present in the component sketch.
- Decide what metrics are required for minimum operational debugging.

Dependencies:
- Task 1.1
- Task 1.3

Deliverables:
- Event and telemetry specification
- Observability acceptance checklist

## Milestone 2: Native F' Bridge Adapter Implementation

### Objective

Build the C++ F' library that accepts requests from F' components, validates them, queues outbound transport work, tracks in-flight operations, and emits responses back into the topology.

### Exit Criteria

- The native adapter builds as an F' library and can be integrated into a deployment.
- Port handlers remain non-blocking.
- Pending-request tracking, timeout processing, and core observability are implemented.

### Tasks

#### Task 2.1: Scaffold the `bridge-adapter` F' library

- Create the F' library structure following F' library conventions.
- Add build configuration, component registration, and any required CMake integration.
- Stub the adapter implementation and topology wiring points.

Dependencies:
- Milestone 1 complete

Deliverables:
- Buildable F' library skeleton
- Basic integration instructions

#### Task 2.2: Implement request intake and validation path

- Implement the `requestIn` handler.
- Validate payload size, adapter connection state assumptions, and duplicate correlation behavior.
- Serialize valid requests into an internal message object without blocking on transport I/O.

Dependencies:
- Task 2.1

Deliverables:
- Request validation logic
- Internal request serialization path

#### Task 2.3: Implement outbound transport abstraction and TCP client

- Create a transport interface that isolates socket details from adapter logic.
- Implement the default TCP client with framing and reconnect support hooks.
- Ensure send operations are performed asynchronously or through a worker/queue pattern compatible with F' constraints.

Dependencies:
- Task 2.2

Deliverables:
- Transport abstraction
- Initial TCP transport implementation

#### Task 2.4: Implement pending-request registry and correlation tracking

- Add a bounded in-flight request table keyed by correlation ID.
- Track request metadata needed for timeout processing and response dispatch.
- Enforce duplicate-correlation rejection and clean removal on completion or failure.

Dependencies:
- Task 2.2

Deliverables:
- Pending-request manager
- Correlation lifecycle tests

#### Task 2.5: Implement timeout processing on scheduled ticks

- Use `schedIn` to scan in-flight requests and expire overdue work.
- Emit timeout events and bridge responses that match the contract defined in Milestone 1.
- Update telemetry consistently as entries are added and removed.

Dependencies:
- Task 2.4

Deliverables:
- Timeout expiration logic
- Timeout observability behavior

#### Task 2.6: Implement inbound response handling and F' response emission

- Accept transport responses through a callback or polling integration.
- Validate protocol fields and correlate responses to pending requests.
- Emit `responseOut` calls and update internal state and telemetry.

Dependencies:
- Task 2.3
- Task 2.4

Deliverables:
- Response dispatch path
- Protocol error handling for unexpected or malformed responses

#### Task 2.7: Implement connection lifecycle events and reconnect behavior

- Track connected and disconnected state transitions.
- Implement the `Reconnect` command behavior and transport restart coordination.
- Emit lifecycle events and maintain `ConnectedState` telemetry.

Dependencies:
- Task 2.3
- Task 2.6

Deliverables:
- Connection-state management
- Reconnect command path

## Milestone 3: .NET Instrumentation Library and Service

### Objective

Implement the managed side that receives framed bridge requests, dispatches them to application logic, and sends correlated responses without exposing F' internals to end users.

### Exit Criteria

- A reusable .NET library exists for hosting the bridge service.
- The service can parse protocol messages, invoke request handlers, and send responses.
- Failure behavior is bounded and documented.

### Tasks

#### Task 3.1: Scaffold the `dotnet` solution and package structure

- Create the .NET solution, projects, package metadata, and baseline developer workflow.
- Separate reusable library code from sample-host code.
- Define target frameworks and package versioning approach.

Dependencies:
- Milestone 1 complete (including MUX/1-1 routing decision)

Deliverables:
- Buildable .NET solution
- NuGet package skeleton

#### Task 3.2: Implement managed transport host for TCP

- Add listener/client logic matching the Milestone 1 protocol.
- Implement message framing, read loops, and write loops with bounded buffering.
- Surface connection lifecycle hooks for hosting applications.

Dependencies:
- Task 3.1

Deliverables:
- Managed TCP transport implementation
- Transport-level tests

#### Task 3.3: Implement protocol parser and serializer

- Parse bridge envelopes and validate required fields.
- Serialize responses using the same wire contract as the native side.
- Handle malformed data, unsupported versions, and payload-size violations cleanly.

Dependencies:
- Task 3.2

Deliverables:
- Shared managed protocol implementation
- Parser/serializer tests

#### Task 3.4: Implement request dispatch and handler API

- Define the public API that .NET service authors use to register opcode handlers.
- Map incoming requests to handlers and produce correlated responses.
- Decide how handler exceptions, cancellations, and slow handlers are surfaced.

Dependencies:
- Task 3.3

Deliverables:
- Handler registration API
- Dispatch pipeline

#### Task 3.5: Implement managed observability and fault isolation behavior

- Add logging, counters, and health signals appropriate for the managed host.
- Ensure handler failures do not crash the process without an intentional host policy.
- Document process restart and supervision expectations for deployment owners.

Dependencies:
- Task 3.4

Deliverables:
- Host observability hooks
- Fault-handling guidance

## Milestone 4: End-to-End Integration and Sample Application

### Objective

Prove the architecture with a working sample that demonstrates the intended integration pattern from F' request issuance through managed execution and response handling.

### Exit Criteria

- An F' sample topology integrates the adapter.
- A .NET sample service handles at least one realistic request path.
- End-to-end tests cover nominal flow and core failure modes.

### Tasks

#### Task 4.1: Wire InteropAdapter into a sample F' topology

- Add the adapter to a representative F' deployment or sample topology.
- Connect request and response ports for a demonstrable use case.
- Configure scheduling, initialization, and runtime parameters needed for the adapter.

Dependencies:
- Milestone 2 complete

Deliverables:
- Sample topology integration
- Launch/configuration instructions

#### Task 4.2: Implement sample SignalGen-style .NET service

- Build the sample .NET service mentioned in the architecture checklist.
- Implement at least one opcode handler that exercises payload serialization and correlated response flow.
- Keep the sample small, readable, and suitable as reference code for adopters.

Dependencies:
- Milestone 3 complete

Deliverables:
- Working sample service
- Example request handler implementation

#### Task 4.3: Validate nominal end-to-end request/response flow

- Execute the sample topology against the sample service.
- Verify correlated request handling, response routing, and telemetry/event generation.
- Capture expected logs or test artifacts for regression use.

Dependencies:
- Task 4.1
- Task 4.2

Deliverables:
- End-to-end nominal test coverage
- Validation notes and known limitations

#### Task 4.4: Validate failure paths and recovery behavior

- Test disconnects, timeouts, malformed messages, and duplicate correlation IDs.
- Verify event emission, in-flight cleanup, and reconnect behavior.
- Record any deviations between expected and actual behavior and feed them back into documentation.

Dependencies:
- Task 4.3

Deliverables:
- Failure-mode test coverage
- Recovery-behavior validation report

## Milestone 5: Packaging, Hardening, and Release Readiness

### Objective

Prepare the bridge for practical adoption through packaging, documentation, compatibility guidance, and a first release-quality validation pass.

### Exit Criteria

- The native library and NuGet package can be consumed by early adopters.
- Documentation explains setup, usage, limits, and operational behavior.
- Known risks and deferred enhancements are recorded explicitly.

### Tasks

#### Task 5.1: Finalize native and managed packaging outputs

- Ensure the F' library is consumable as a documented dependency.
- Produce NuGet packaging for the managed library.
- Verify versioning and artifact naming are consistent across deliverables.

Dependencies:
- Milestone 4 complete

Deliverables:
- Packaged native and managed artifacts
- Consumption instructions

#### Task 5.2: Write developer integration guidance

- Document how an F' developer integrates the adapter into a deployment.
- Document how a .NET developer implements and hosts request handlers.
- Include operational notes for configuration, timeouts, reconnects, and observability.

Dependencies:
- Task 5.1

Deliverables:
- Integration documentation
- Sample-driven usage guide

#### Task 5.3: Add compatibility and support guidance

- Define supported platforms, transport assumptions, and runtime version expectations.
- Document current limitations and unsupported scenarios.
- Record the path for future transports, security, and batching extensions.

Dependencies:
- Task 5.1

Deliverables:
- Compatibility matrix or support statement
- Explicit deferred-feature list

#### Task 5.4: Complete final validation and release checklist

- Run build, test, and sample validation across the agreed supported environments.
- Confirm roadmap tasks are reflected in task status documents.
- Produce a concise release checklist covering artifacts, docs, validation, and known issues.

Dependencies:
- Task 5.2
- Task 5.3

Deliverables:
- Release readiness checklist
- Final validation summary

## Cross-Cutting Workstreams

These items should be addressed continuously rather than waiting for a single milestone.

### Testing Strategy

- Add unit tests for protocol serialization, validation, correlation tracking, and timeout behavior.
- Add integration tests for transport connectivity and end-to-end message flow.
- Keep failure-mode tests first-class, especially around malformed input and disconnect recovery.

### Performance and Real-Time Safety

- Measure and document the amount of work performed in synchronous port handlers.
- Bound queue sizes, payload sizes, retry behavior, and in-flight request counts.
- Treat any blocking or unbounded allocation on the F' hot path as a release blocker.

### Documentation and Decision Tracking

- Keep architecture, roadmap, and task status documents synchronized as design decisions evolve.
- Record deviations from the C++ reference implementation explicitly.
- Update sample usage guidance whenever public API or protocol behavior changes.

## Recommended Task Execution Order

The intended near-term sequence is:

1. Milestone 0.1 through 0.3
2. Milestone 1.1 through 1.4
3. Milestone 2.1, 2.2, 2.4, and 2.5
4. Milestone 2.3, 2.6, and 2.7
5. Milestone 3.1 through 3.5
6. Milestone 4.1 through 4.4
7. Milestone 5.1 through 5.4

This sequence front-loads contract clarity and adapter correctness before investing in packaging polish or optional extensions.

## Initial Task Backlog to Create First

The following task documents should be created first because they unlock the rest of the work:

- `Task 0.1: Establish repository layout and ownership boundaries`
- `Task 0.2: Capture architecture and implementation feedback`
- `Task 0.3: Prepare GitHub for public accessibility`
- `Task-1.1: Define FPP Ports and Adapter Component Contract`
- `Task-1.2: Specify Wire Envelope and Protocol Semantics`

## Known Gaps and Follow-Up Topics

- The architecture names `ProtocolError` in failure handling, but the component sketch does not yet define that event.
- Transport portability beyond TCP is a future concern and should stay behind an abstraction from the start.
- Security, authentication, and encryption are explicitly extension points and should not be added ad hoc without a protocol revision plan.
- The repository currently does not include the referenced bridge-specific supplemental documentation file, so this roadmap is based on the documents present in the workspace.

## Success Criteria (MVP)

This roadmap is successful when the project can demonstrate all of the following:

- An F' component can issue a `BridgeRequest` through the adapter without blocking on managed execution.
- A .NET service can receive the request, execute handler logic, and return a correlated `BridgeResponse`.
- Timeouts, disconnects, and protocol errors are observable and bounded.
- The native adapter and managed .NET package are documented, testable, and reusable by downstream developers.
