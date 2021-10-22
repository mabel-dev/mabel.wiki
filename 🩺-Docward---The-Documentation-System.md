## Principles:

- Documentation as Code (it's version managed and controlled, there is a 'live' version) 
- It should be obvious what the Engineer should do next

## Use Cases:

- When do I update documentation? - Documentation is updated when code is updated.
- Where is the documentation? - Documentation is made centrally available on a (read-only) Wiki or custom site.
- How do I update documentation? - Documentation is submitted to the `main` branch - the system takes it from there.

## Outline Design:

- Documentation is plain text (markdown) with extensions such as Graphviz or [mermaid](https://mermaid-js.github.io/mermaid/#/)
- A **docs/** folder is added to each repository - a HOME.md template is provided in empty folders to give Engineers a starting point
- If **Docward** finds a **docs/** folder, it reads well-known .md files in this folder (e.g. quickstart.md, design.md)
- **Docward** looks for docstrings in code and creates an automatic spec

## Quality Indicators

- Quality Indicators - doc updates should have a cadence inline with the code
- Quality Indicators - doc size should be a ratio of the KLOC