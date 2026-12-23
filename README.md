# Spec Kit — Java Enterprise Preset

Reusable engineering conventions for Java projects
using GitHub Spec Kit and Spec-Driven Development.

## Objectives

- Standardize enterprise engineering practices.
- Improve business decision traceability.
- Promote security and backward compatibility.
- Require Test-Driven Development for behavior changes.
- Preserve application-specific architecture and governance.
- Support human approval of significant decisions.

## Requirements

- Spec Kit CLI >= 1.4.0 and < 2.0.0
- Python 3 with PyYAML for template composition

Validated with Spec Kit 1.4.0, macOS, uv and
GitHub Copilot Skills.

## Contributions

| Contribution   | Type     | Strategy |
| -------------- | -------- | -------- |
| spec-template  | Template | Append   |
| plan-template  | Template | Append   |
| tasks-template | Template | Replace  |
| tasks          | Command  | Replace  |

## Installation

From an existing Spec Kit project:

```bash
specify preset add --dev ../speckit-preset-java-enterprise
```

## Verification

```bash
specify preset list
specify preset resolve spec-template
specify preset resolve plan-template
specify preset resolve tasks-template
```

## Update

```bash
specify preset update java-enterprise \
  --dev ../speckit-preset-java-enterprise
```

## Removal

```bash
specify preset remove java-enterprise
```

## Python Environment

For uv-based Spec Kit installations, if PyYAML is
unavailable in the default Python environment:

```bash
export SPECKIT_PYTHON_EXECUTABLE="$(uv tool dir)/specify-cli/bin/python"
```

Ensure the execution environment receives this variable.

## Governance

The preset complements the project's constitution,
approved specifications and local engineering rules.

Project-specific architecture, Java versions,
frameworks and database technologies remain under
the responsibility of consuming projects.

Generated artifacts remain subject to human review
and applicable automated quality checks.

## Maintenance

Review overridden templates and commands whenever
upgrading Spec Kit.

Validate compatibility in an isolated project before
distributing a new preset version.

## Author

Wilson Koffi KOMLAN
