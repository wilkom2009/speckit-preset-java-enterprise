# Spec Kit — Java Enterprise Preset

Reusable engineering conventions for Java projects using
[GitHub Spec Kit](https://github.com/github/spec-kit)
and Spec-Driven Development.

This preset helps engineering teams standardize specification,
technical planning and task generation while preserving
project-specific architecture and governance.

## Objectives

- Standardize enterprise engineering practices.
- Improve business decision and requirements traceability.
- Promote security, data integrity and backward compatibility.
- Require Test-Driven Development (TDD) for behavior changes.
- Preserve application-specific architecture and governance.
- Support human approval of significant decisions.

## What This Preset Provides

| Artifact            | Engineering conventions                                                                |
| ------------------- | -------------------------------------------------------------------------------------- |
| Specification       | Business decision traceability, functional scope boundaries and compatibility analysis |
| Implementation plan | Architecture, security, migration, testing and operational reviews                     |
| Tasks               | Test-first development, Red-Green-Refactor and completion criteria                     |
| Tasks command       | TDD instructions and execution environment prerequisite checks                         |

## Requirements

- GitHub Spec Kit CLI >= 1.4.0 and < 2.0.0
- An existing Spec Kit project
- Python 3 with PyYAML for template composition

### Tested Environment

| Component        | Environment           |
| ---------------- | --------------------- |
| Spec Kit CLI     | 1.4.0                 |
| Operating system | macOS                 |
| Package manager  | uv                    |
| AI integration   | GitHub Copilot Skills |
| PyYAML           | 6.0.4                 |

## Installation

Run the following commands from the root directory
of an existing Spec Kit project.

### Install from GitHub

```bash
specify preset add \
  --from https://github.com/wilkom2009/speckit-preset-java-enterprise/archive/refs/tags/v0.1.0.zip
```

### Local Development

Clone this repository alongside your application repository.

```bash
specify preset add --dev ../speckit-preset-java-enterprise
```

### Python Environment

Template composition requires a Python interpreter
with PyYAML installed.

For uv-based Spec Kit installations, if PyYAML is unavailable
in the default Python environment, configure the interpreter
used by Spec Kit.

```bash
export SPECKIT_PYTHON_EXECUTABLE="$(uv tool dir)/specify-cli/bin/python"
```

Verify that the interpreter can import PyYAML.

```bash
"$SPECKIT_PYTHON_EXECUTABLE" -c "import yaml; print(yaml.__version__)"
```

Ensure that the execution environment used by your AI agent
also receives this environment variable.

## Verification

### Verify Installation

```bash
specify preset list
```

The `java-enterprise` preset should be listed as enabled.

### Verify Template Resolution

```bash
specify preset resolve spec-template
specify preset resolve plan-template
specify preset resolve tasks-template
```

Expected resolution strategies:

| Contribution   | Type     | Strategy |
| -------------- | -------- | -------- |
| spec-template  | Template | Append   |
| plan-template  | Template | Append   |
| tasks-template | Template | Replace  |
| tasks          | Command  | Replace  |

### Verify Template Composition

For projects using Bash scripts, inspect the resolved
specification template.

```bash
bash -c '
  source .specify/scripts/bash/common.sh
  resolve_template_content "spec-template" "$PWD"
'
```

The output should contain the standard Spec Kit
specification template followed by the additional
enterprise sections.

Expected enterprise headings include:

- `Business Decision Traceability`
- `Functional Scope Boundaries`
- `Functional Compatibility`
- `Outstanding Decisions`

## Usage

Use the standard Spec Kit commands in GitHub Copilot.

```text
/speckit-specify
/speckit-plan
/speckit-tasks
```

The preset provides additional engineering instructions
through the resolved templates and tasks command.

### Test-Driven Development

For behavior changes, the preset requires explicit test
tasks before implementation, even when TDD is not
explicitly requested.

The expected development cycle is:

1. **RED** — Write or update focused tests and verify
   that they fail for the expected reason.
2. **GREEN** — Implement the minimum change required
   to pass the tests.
3. **REFACTOR** — Improve the design while preserving
   passing tests.
4. Record reproducible verification evidence.

Test types should be selected according to actual
requirements and engineering risks.

## Complementary Extension

The preset can be used alongside
[Enterprise Artifact Audit](https://github.com/wilkom2009/speckit-extension-enterprise-audit)
to perform structural checks on Spec Kit artifacts.

The extension is optional and installed independently.

| Component                 | Responsibility                                               |
| ------------------------- | ------------------------------------------------------------ |
| Java Enterprise Preset    | Define engineering conventions for artifact generation       |
| Enterprise Artifact Audit | Verify selected structural conventions in existing artifacts |

The combination has been tested with both components
at version `v0.1.0`.

All five structural audit checks (EA-001 through EA-005)
passed against the resolved preset templates.

Structural validation does not establish business correctness
or semantic completeness.

## Update

For local development installations:

```bash
specify preset update java-enterprise \
  --dev ../speckit-preset-java-enterprise
```

## Removal

```bash
specify preset remove java-enterprise
```

Verify that the preset is no longer installed.

```bash
specify preset list
```

Review any remaining changes in your working tree.

```bash
git status --short
```

## Governance

The preset complements the project's constitution,
approved specifications and local engineering rules.

Project-specific architecture, Java versions,
frameworks and database technologies remain under
the responsibility of consuming projects.

Generated artifacts remain subject to human review
and applicable automated quality checks.

## Known Limitations

- Integration testing is currently limited to macOS,
  Spec Kit 1.4.0 and GitHub Copilot Skills.
- Template composition requires PyYAML in the Python
  execution environment.
- Existing specifications, plans and tasks are not
  automatically migrated.
- Generated content depends on AI agent behavior
  and available project context.
- TDD instructions do not guarantee that tests are
  executed or that the implementation is correct.
- Preset removal may leave formatting differences in
  regenerated skill files and an empty preset registry.
- Compatibility with other presets overriding the same
  templates or commands has not been verified.

## Maintenance

Review overridden templates and commands whenever
upgrading Spec Kit.

Validate compatibility in an isolated project before
distributing a new preset version.

## Acknowledgements

This preset builds upon
[GitHub Spec Kit](https://github.com/github/spec-kit),
distributed under the MIT License.

The following files are adapted from Spec Kit v1.4.0:

- `commands/tasks.md`
- `templates/tasks-template.md`

Original copyright belongs to GitHub, Inc.

Modifications introduce enterprise engineering
conventions, mandatory TDD for behavioral changes,
Java-specific examples and execution environment
prerequisite checks.

This is an independent community project and is
not affiliated with or endorsed by GitHub.

## Author

**Wilson Koffi KOMLAN**<br>
Technical Lead | Software Architecture | Engineering Leadership | AI Enablement

[GitHub](https://github.com/wilkom2009)

## License

Released under the [MIT License](LICENSE).
