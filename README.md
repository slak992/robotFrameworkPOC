# Robot Framework — Test Automation POC

A Python and Robot Framework proof of concept for browser-based test automation and configurable execution.

## What it explores

- SeleniumLibrary-based browser automation
- Resource files, page objects and reusable keywords
- Parameterized tests and smoke/regression tags
- Sequential Robot Framework and parallel Pabot execution

## Structure

| Path | Purpose |
| --- | --- |
| `tests/` | Robot test suites, resources and configuration |
| `POM/` | Page object resources |
| `customLibrary/` | Custom library code |
| `Runner.py` | Configurable test runner |
| `readme.txt` | Existing execution command examples |

## Setup and execution

Use an isolated Python environment. Install Robot Framework, SeleniumLibrary and Pabot, then review browser and test-environment configuration.

```bash
python -m pip install robotframework robotframework-seleniumlibrary robotframework-pabot
robot --dryrun tests/testDemo1.robot
```

See the [original command reference](readme.txt) for runner examples and tag filtering. Review target URLs and use only approved test environments before live execution.

**Status:** Learning and proof-of-concept project; full suite execution has not been verified here.
