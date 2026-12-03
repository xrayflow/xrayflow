# Xrayflow

**X-ray your codebase. Watch the data flow.**

Xrayflow turns your codebase into an interactive visual map. Run one command at the root of your project, and it opens in your browser: the architecture of your system, the data flowing between components, the sequence of calls behind each request, and your database schema.

Inspired by visual ETL tools, Xrayflow shows code as components connected by data flows. Static analysis finds the facts. An LLM, local or through an API, adds summaries and groups. Every element is marked as verified in the code or inferred by the LLM.

Built for developers who write code with AI agents and want to see what their code does without reading every file.

> **Status: early design.** There is no working tool yet.

## Planned usage

```bash
cd my-project
xrayflow map
# → opens http://localhost:4321
```

## Views

| View | Question it answers |
|---|---|
| Architecture | What is the system made of? Zoom from context to applications to components. |
| Data flow | Where does the data go? Components, flows and the fields they carry, like an ETL job. |
| Sequence | In what order do things happen for a given request? |
| Database | How is data stored, and which code reads or writes each table? |

Selection is shared across views: select a component in one view and it stays highlighted in the others.

## First version scope

- Languages: Python and TypeScript
- LLM: local or through an API, chosen by the user
- Runs locally: your code stays on your machine when you use a local LLM

## License

[Apache 2.0](LICENSE)
