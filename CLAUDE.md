# Twinelike Testbench

Sandbox for exercising the **Twinelike** library (`E:\Git\twinelike`): throwaway host programs that load stories, drive `StorySession`, and try out `IRenderOutput` adapter ideas, without touching the main solution's tests or history. Not a production project: no CI, no published artifact, no API to preserve.

Work for the choose-your-own-adventure game lives in `E:\Git\ai-choose-your-own-story`. Use this repo for that game only to reproduce a Twinelike bug before turning it into a test in the main repo.

The library's shape (entry points, adapters, file layout) is documented in Twinelike's own `README.md`, `CLAUDE.md` and `ARCHITECTURE.md`. Read those rather than copying them here; copies drift.

## Referencing Twinelike
Prefer a project reference, so library changes show up immediately and the debugger steps into source:

```xml
<ItemGroup>
  <ProjectReference Include="..\twinelike\Twinelike.csproj" />
</ItemGroup>
```

To check a packaged build, reference `..\twinelike\bin\Release\netstandard2.0\twinelike.dll`, or test the NuGet package as a consumer would:

```sh
dotnet pack ../twinelike/Twinelike.csproj -c Release -o ../twinelike/dist
dotnet add package Twinelike --source ../twinelike/dist
```

## Typical uses
- **Smoke-test a story:** drop the `.html` or `.tw` in, write a short `Program.cs` that loads it, renders, walks every reachable passage and prints the text.
- **Prototype an `IRenderOutput` adapter** (ANSI terminal, Spectre.Console, JSON events), then decide whether it belongs in the library.
- **Reproduce a bug:** minimal failing input here, then port it to an xUnit test in `HarloweParser.Tests` before fixing.
- **Try a candidate slice** from Twinelike's `TODO.md` ("Candidate next slices") end to end before settling its API in the main repo.

## Working agreements
- **Throwaway is fine.** Overwrite or delete dead experiments. Each commit should still build and run.
- **No abstractions.** A `static void Main` and some `Console.WriteLine`s is the default shape. No DI, plugin loaders or test framework unless an experiment needs one.
- **Findings live in the main repo.** Port anything proven (a fix, a test, an `ARCHITECTURE.md` note) into Twinelike. This repo's history isn't authoritative.
- **No secrets, no large story corpora.** Keep big story files local or gitignored.
