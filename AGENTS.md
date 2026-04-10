# fprime-dotnet-bridge Project

## Rules
- For C++ code, adhere to the style guide at https://github.com/nasa/fprime/wiki/F%C2%B4-Style-Guidelines 
- Implement the C++ F' adapter as an F' library according to the documented process at https://fprime.jpl.nasa.gov/latest/docs/how-to/develop-fprime-libraries.
- Keep F' deployment side C++ code, C# Nuget library and sample code in separate paths named 'src/bridge-adapter', 'src/dotnet' and 'src/samples' respectively. 
- Never include the full local path anywhere in the code or documentation. Always use relative paths in documentation and appropriate relative paths in code.
- For C# code, follow these Microsoft conventions:
  - [C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
  - [C# Naming Conventions](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions)
  - Always follow the src/dotnet/.editorconfig as the authoritative language guide 

## Implementation Work
- The master implementation plan is in the [Implementation Roadmap](./docs/Implementation-Roadmap.md)
- Per task rules:
  - Create a task status file using the Task-Template.md template under docs/tasks
  - Keep the implementation plan and task tracker files up to date as work proceeds
  - Task filenames and commit messages should be in the form: M{m}T{t}_{n}
    - {m}: milestone number
    - {t}: task number (without the milestone, e.g. Milestone 0, Task 0.1 => M0T1)
    - {n}: task name, no spaces, camelcase

## Source control
  - Always create a commit once each task item is complete.
  - Each task should be merged into devel using a pull request. 
  - Branches should be named using the same convention as the task tracker filenames
  - There should a submodule of the authoritative NASA fprime repo at `src/fprime`    

## Reference documentation
- The implementation design should follow the [Architecture document](./docs/Architecture.md). 
- The authoritative F' Reference C++ implementation is the `devel` branch of the [NASA fprime](https://github.com/nasa/fprime) repo. It should be accessible locally as a submodule at src/fprime
- Read the documents under https://fprime.jpl.nasa.gov/latest/docs/how-to for guidance on F' implementation






