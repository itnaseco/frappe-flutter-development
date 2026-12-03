# Documentation and writing

Use the installed `technical-writing` skill for prose. If an approved documentation skill is installed, use it for document structure or review. The guidance here works independently of those skills.

## Choose the document by reader need

Use [Diátaxis](https://diataxis.fr/) to select the format. Create only the documents readers need.

- Tutorial. Lead a new reader through a safe example with sample data and an observable result.
- How-to guide. State the task, role, prerequisites, steps, success check, and recovery path. Use this format for field procedures and operator runbooks.
- Reference. Describe fields, API contracts, permissions, configuration, and sync states in a predictable order. Include constraints and errors where they affect callers.
- Explanation. Explain why the system works this way. Link architecture decisions and focused diagrams when they clarify ownership, tradeoffs, or data flow.

## Connect documentation to delivery

- Use OpenSpec for requirements and acceptance criteria. Mark proposed behavior clearly. Update affected user and operator guides when behavior is verified.
- Check Frappe labels, role names, API fields, and errors against source code and tests. Link to the contract or schema where readers can find details.
- Explain Flutter states in terms of what the user can do. For example, distinguish saved on the device from accepted by the Frappe site and explain how to recover rejected work.
- Link BPMN processes and DMN decisions by stable identifiers. Follow [models and diagrams](models.md) for Mermaid views. Use prose to explain the implications for the reader.
- For migrations and releases, record the affected versions, operator actions, compatibility changes, verification steps, and recovery limits.

## Write and verify

Name the audience and put its task first. Use active voice, short sentences, and one term for each concept. Match actual screen labels and use numbered steps for procedures. Explain expected results and concrete recovery actions.

Follow the repository's documentation conventions and update existing pages by default. Check links and examples. Run safe procedures in an authorized test environment when available. Label anything unverified and use synthetic data in public examples.
