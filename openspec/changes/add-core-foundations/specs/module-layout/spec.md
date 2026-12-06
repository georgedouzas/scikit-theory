# Spec Delta

## Purpose

Defines where the public names of `sktheory` live and how its subpackages depend on each other, so a user finds a name
in one place and the package never forms an import cycle.

## ADDED Requirements

### Requirement: Subpackages own the public surface
The top-level package SHALL hold subpackages only, and every public name SHALL be importable from exactly one
subpackage. The top-level `sktheory` module SHALL NOT re-export any subpackage name.

#### Scenario: Import a shared name from core
- **WHEN** a user runs `from sktheory.core import RiskBound, Estimate, ExactERMMixin, BaseBinaryClassifier`
- **THEN** every import succeeds

#### Scenario: No name re-exported twice
- **WHEN** the `__all__` lists of all `sktheory` subpackages are collected
- **THEN** no name appears in more than one list, and `sktheory.__all__` is empty

### Requirement: Imports run downward from core
Modules in `sktheory.core` SHALL import no other `sktheory` subpackage, and domain subpackages SHALL import only
`sktheory.core` and subpackages listed below them in the Project Profile.

#### Scenario: Core imports alone
- **WHEN** `sktheory.core` is imported in a fresh interpreter
- **THEN** no other `sktheory` subpackage appears in `sys.modules`

### Requirement: Package front page
The `sktheory` package docstring SHALL carry a one-line tagline and a short overview of the subpackages.

#### Scenario: Read the front page
- **WHEN** a user reads `sktheory.__doc__`
- **THEN** its first line describes the package and the overview names `sktheory.core`
