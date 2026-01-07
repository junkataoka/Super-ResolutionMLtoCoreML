<!--
SYNC IMPACT REPORT
Version: 0.0.0 → 1.0.0
Modified Principles: N/A (initial creation)
Added Sections:
  - Core Principles (I-VIII): Modularity, Abstraction, Model Flexibility, Conversion Pipeline,
    Configuration-Driven, Quality Validation, Code Quality, Testing/TDD
  - Technical Constraints: Technology stack, model standards, CoreML requirements
  - Development Workflow: Code organization, adding new models, conversion cycle, TDD cycle
  - Governance: Amendment process, compliance, versioning
Removed Sections: None (template placeholders replaced)
Templates Status:
  ✅ plan-template.md - Constitution Check references gates (compatible)
  ✅ spec-template.md - No updates needed (requirements structure compatible)
  ✅ tasks-template.md - Task phases support TDD workflow (compatible)
  ✅ agent-file-template.md - Generic template (no updates needed)
  ✅ checklist-template.md - Generic template (no updates needed)
Follow-up TODOs:
  - Create src/ directory structure as defined
  - Add pytest, pytest-cov, pytest-mock to development dependencies
  - Create tests/ directory structure (tests/unit/, tests/integration/, tests/fixtures/)
-->

# Super-ResolutionMLtoCoreML Project Constitution

## Core Principles

### I. Modularity & Separation of Concerns

All functionality MUST be organized into distinct, self-contained modules with clear boundaries:

- **Model Definitions** (`models/`): Super-resolution model architectures (ESRGAN, SRCNN, etc.)
- **Converters** (`converters/`): Framework-to-CoreML conversion logic per source framework
- **Validators** (`validators/`): Quality validation and accuracy verification of converted models
- **Utilities** (`utils/`): Cross-cutting concerns, image processing helpers, and common functions
- **CLI** (`cli/`): Command-line interface for conversion and validation workflows

**Rationale**: Clear module boundaries enable independent development, testing, and maintenance
of each component. Changes to one module MUST NOT require changes to unrelated modules.

### II. Abstraction Through Base Classes

When supporting multiple implementations of the same concept, an abstract base class MUST be
defined:

- Base classes MUST use Python's `ABC` (Abstract Base Class) module
- Abstract methods MUST define the contract that all implementations follow
- Concrete implementations MUST be in separate files named after the variant
  (e.g., `esrgan_converter.py`, `srcnn_converter.py`)
- Base classes MUST be in `base.py` within their module

**Rationale**: Abstract base classes ensure consistent interfaces across model variants and
conversion backends, making it easy to add new models without modifying existing code. This
supports the Open-Closed Principle.

### III. Model Flexibility & Extensibility

The codebase MUST support multiple super-resolution models through a plugin-style architecture:

- New models MUST be added by creating a new converter class that inherits from `BaseConverter`
- Model-specific logic MUST be encapsulated within the model's converter implementation
- Shared logic MUST be extracted to the base class or utility functions
- Model selection MUST be configuration-driven, not hard-coded
- Supported source frameworks: PyTorch, TensorFlow, ONNX

**Rationale**: Super-resolution research evolves rapidly. New models (ESRGAN, Real-ESRGAN,
SRCNN, EDSR, etc.) emerge frequently. The architecture MUST allow adding support for new SR
models without refactoring existing implementations.

### IV. Conversion Pipeline Architecture

The conversion workflow MUST follow a structured pipeline with clear stages:

- **Input Validation**: Verify source model format, architecture, and compatibility
- **Preprocessing**: Normalize input specifications, handle dynamic shapes
- **Conversion**: Transform model to CoreML format using coremltools
- **Optimization**: Apply CoreML optimizations (quantization, compute unit selection)
- **Output Generation**: Produce .mlmodel or .mlpackage with metadata

Each stage MUST be independently testable and configurable.

**Rationale**: A structured pipeline enables debugging at each stage, allows skipping or
customizing stages, and ensures reproducible conversions.

### V. Configuration-Driven Behavior

Behavior variation MUST be achieved through configuration, not code modification:

- Conversion parameters MUST be configurable via command-line arguments or config files
- Input/output specifications (image sizes, color spaces) MUST be configurable
- Compute unit preferences (CPU, GPU, Neural Engine) MUST be configurable
- Default values MUST be specified with rationale in comments or docs
- Hard-coded values MUST be justified in code comments

**Rationale**: Configuration-driven design allows experimentation without code changes, reduces
merge conflicts, and enables reproducible conversions through configuration versioning.

### VI. Quality Validation & Accuracy Verification

All converted models MUST pass validation before release:

- **Numerical Accuracy**: Output difference between source and CoreML model MUST be below
  threshold (configurable, default: PSNR > 40dB or MSE < 0.001)
- **Visual Quality**: PSNR and SSIM metrics MUST be computed and logged
- **Performance Benchmarks**: Inference time MUST be measured on target hardware
- **Input/Output Consistency**: Shape, dtype, and range MUST match specifications
- Validation results MUST be logged with model metadata

**Rationale**: CoreML conversions can introduce numerical differences. Systematic validation
ensures converted models maintain quality parity with source models.

### VII. Code Quality & Standards

Code MUST adhere to Python best practices and project conventions:

- Type hints MUST be used for function signatures and class attributes
- Docstrings MUST follow Google style for all public functions and classes
- Module-level docstrings MUST explain the purpose and key concepts
- Constants MUST be defined at module level with UPPER_CASE naming
- Poetry or pip MUST be used for dependency management with pinned versions

**Rationale**: Consistent code style reduces cognitive load, type hints catch bugs early,
docstrings serve as inline documentation, and pinned dependencies ensure reproducibility.

### VIII. Testing, TDD & Quality Assurance

Automated testing and Test Driven Development (TDD) MUST ensure correctness, prevent regressions,
and drive design:

- **Test Driven Development (TDD)**: New features and significant refactors MUST follow the
  Red-Green-Refactor cycle: (1) Write a failing test that defines desired behavior (Red), (2)
  Write minimal code to make the test pass (Green), (3) Refactor for clarity and efficiency while
  keeping tests green (Refactor).
- **Unit Testing**: Core modules (converters, validators, utils) MUST have unit tests with >80%
  coverage using pytest. External dependencies (model loading, file I/O) MUST be mocked.
- **Integration Testing**: End-to-end workflows (load → convert → validate) MUST be validated
  with lightweight test models for fast execution.
- **Test Structure**: Tests MUST be organized in `tests/unit/` (mirroring src/ structure),
  `tests/integration/` (workflow tests), and `tests/fixtures/` (test data/models).
- **ML-Specific Testing**: Conversion correctness (output shape, dtype), numerical accuracy
  (PSNR/SSIM thresholds), and CoreML metadata validity MUST be verified.
- **CI/CD Integration**: Tests MUST run on every PR and block merges on failures.

**Rationale**: ML conversion pipelines are prone to silent failures (incorrect tensor shapes,
precision loss, metadata errors). TDD catches errors at design time. Tests become living
documentation that never drifts from code.

## Technical Constraints

### Technology Stack

- **Python**: 3.10+ (compatible with coremltools requirements)
- **Package Manager**: Poetry or pip with requirements.txt
- **ML Frameworks**: PyTorch, TensorFlow (as source frameworks)
- **Conversion Tool**: coremltools (Apple's official CoreML conversion library)
- **Target Platform**: CoreML for iOS 15+, macOS 12+, tvOS 15+, watchOS 8+

All dependencies MUST be declared with version constraints that ensure compatibility.

### Supported Model Standards

- **Source Formats**: PyTorch (.pt, .pth), TensorFlow SavedModel, ONNX (.onnx)
- **Target Format**: CoreML (.mlmodel, .mlpackage)
- **Supported Architectures**: ESRGAN, Real-ESRGAN, SRCNN, EDSR, and extensible for new models
- **Input/Output**: Configurable image sizes, RGB/grayscale, float16/float32 precision

### CoreML Requirements

- Models MUST include proper input/output descriptions and metadata
- Models SHOULD support flexible input sizes where architecture permits
- Models MUST specify compute unit compatibility (CPU, GPU, Neural Engine, ALL)
- Models MUST be tested on target hardware when possible

## Development Workflow

### Code Organization

```
src/
├── models/               # SR model architecture definitions
│   ├── base.py          # Abstract base model class
│   ├── esrgan.py        # ESRGAN architecture
│   └── srcnn.py         # SRCNN architecture
├── converters/          # Framework-to-CoreML converters
│   ├── base.py          # Abstract base converter
│   ├── pytorch_converter.py
│   └── tensorflow_converter.py
├── validators/          # Model validation logic
│   ├── numerical.py     # Accuracy validation
│   └── performance.py   # Benchmark validation
├── utils/               # Shared utilities
│   ├── image.py         # Image processing helpers
│   └── config.py        # Configuration management
└── cli/                 # Command-line interface
    └── main.py          # CLI entry point

tests/
├── unit/                # Unit tests (mirrors src/ structure)
├── integration/         # End-to-end workflow tests
└── fixtures/            # Test models and data
```

### Adding a New Model

When adding support for a new super-resolution model:

1. Create `src/models/[model_name].py` with architecture definition (if needed)
2. Create `src/converters/[model_name]_converter.py` inheriting from `BaseConverter`
3. Implement abstract methods: `load_model`, `convert`, `validate_output`
4. **Write tests first**: Create `tests/unit/converters/test_[model_name]_converter.py`
5. Add model-specific validation thresholds and configurations
6. Test with sample models before full integration
7. Document model-specific requirements in `docs/`

### Conversion Workflow

1. Load source model (PyTorch/TensorFlow/ONNX)
2. Configure conversion parameters (input shape, precision, compute units)
3. Execute conversion via coremltools
4. Validate numerical accuracy against source model
5. Benchmark performance on target hardware
6. Export with metadata and documentation

### Test Driven Development Cycle

When adding new features or modifying existing code, follow the TDD Red-Green-Refactor cycle:

1. **Red - Write Failing Test**: Before writing implementation, write a test that defines
   desired behavior. Run and verify it fails.
2. **Green - Minimal Implementation**: Write the simplest code to make the test pass.
3. **Refactor - Improve Design**: With passing tests as safety net, refactor for clarity.
4. **Repeat**: For each new behavior or edge case, repeat the cycle.

Run tests: `pytest tests/` after each phase to ensure tests stay green.

## Governance

### Amendment Process

This constitution defines the non-negotiable architectural principles for this project.
Amendments require:

1. **Rationale**: Document why the change is needed
2. **Impact Analysis**: Identify affected code and templates
3. **Version Increment**: Follow semantic versioning (MAJOR.MINOR.PATCH)
4. **Template Updates**: Ensure `.specify/templates/*` remain aligned
5. **Migration Plan**: Provide steps for bringing existing code into compliance

### Compliance & Review

- All new code MUST comply with principles I-VIII before merge
- Code reviews MUST verify adherence to architectural patterns and TDD practices
- Tests MUST be written before implementation (Red-Green-Refactor cycle)
- Tests MUST pass and coverage MUST meet >80% threshold before merge
- Deviations from TDD MUST be explicitly justified in PR descriptions

### Versioning Policy

- **MAJOR**: Backward-incompatible changes to core principles
- **MINOR**: New principles added or substantial principle refinements
- **PATCH**: Clarifications, wording improvements, non-semantic updates

### Runtime Guidance

For day-to-day development guidance (not constitutional principles), refer to:

- `README.md` for project overview and getting started
- `docs/` for conversion guides and model-specific documentation
- `.specify/templates/` for specification and planning templates

**Version**: 1.0.0 | **Ratified**: 2026-01-07 | **Last Amended**: 2026-01-07
