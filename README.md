# fprime-dotnet-bridge

## Objective
The objective of this project is to provide a F' to .NET adapter implementation given the following implementation constraints:
- Preserve F' real-time characteristics
- Isolate managed runtime behavior (GC, threading, faults)
- Provide a clean, versioned integration boundary
- Enable independent deployment and evolution 

## Project Deliverables
1. An F' library containing all code needed to wire the provided adapter into a C++ F' deployment
2. A NuGet package that .NET developers can use to build the out-of-process managed service
3. Code samples under `src/samples`, including a reference deployment and sample .NET services.

Additional documentation:
- [Architecture and Design](./docs/Architecture.md) documentation.
- [Implementation Roadmap](./docs/Implementation-Roadmap.md)

## Contributing

This project accepts public issues and pull requests, but planning and roadmap curation are maintainer-managed.

- Use [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution expectations and issue workflow
- Use [SECURITY.md](./SECURITY.md) to report security concerns privately
- Use [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) for collaboration expectations
