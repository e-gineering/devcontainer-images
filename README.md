# Devcontainer Images

Development container images for Microsoft Fabric Runtime environments, providing local development environments that match the production runtime specifications.

## Overview

This repository contains devcontainer configurations for different versions of Microsoft Fabric Runtime. Each version is configured to match the Python, PySpark, and Delta Lake versions used in the corresponding Fabric Runtime environment.

## Available Runtimes

### Fabric Runtime 1.1
- **Python**: 3.10
- **Debian**: Buster
- **Java**: 8
- **PySpark**: 3.3.1
- **Delta-Spark**: 2.2.0
- **Documentation**: [Microsoft Fabric Runtime 1.1](https://learn.microsoft.com/en-us/fabric/data-engineering/runtime-1-1)
- **Source**: [Synapse Spark Runtime - Spark 3.3](https://github.com/microsoft/synapse-spark-runtime/tree/main/Fabric/spark3.3)

### Fabric Runtime 1.2
- **Python**: 3.10
- **Debian**: Bullseye
- **Java**: 11
- **PySpark**: 3.4.1
- **Delta-Spark**: 2.4.0
- **Documentation**: [Microsoft Fabric Runtime 1.2](https://learn.microsoft.com/en-us/fabric/data-engineering/runtime-1-2)
- **Source**: [Synapse Spark Runtime - Spark 3.4](https://github.com/microsoft/synapse-spark-runtime/tree/main/Fabric/spark3.4)

### Fabric Runtime 1.3
- **Python**: 3.11
- **Debian**: Bullseye
- **Java**: 11
- **PySpark**: 3.5.1
- **Delta-Spark**: 3.1.0
- **Documentation**: [Microsoft Fabric Runtime 1.3](https://learn.microsoft.com/en-us/fabric/data-engineering/runtime-1-3)
- **Source**: [Synapse Spark Runtime - Spark 3.5](https://github.com/microsoft/synapse-spark-runtime/tree/main/Fabric/spark3.5)

## Usage

### Using Pre-built Images

The devcontainer images are automatically built and published to GitHub Container Registry when changes are pushed to the main branch. You can reference these images in your own projects:

```json
{
  "image": "ghcr.io/e-gineering/devcontainer-images/fabric-runtime:1.2"
}
```

### Building Locally

To build a specific runtime version locally using the DevContainers CLI:

```bash
npx @devcontainers/cli build --workspace-folder ./src/fabric-runtime/1.2
```

### Running the Container

To run a built container:

```bash
docker run --rm -it -v .:/mnt ghcr.io/e-gineering/devcontainer-images/fabric-runtime:1.2 bash
```

## Development

### Project Structure

```
.
├── src/
│   └── fabric-runtime/
│       ├── Dockerfile              # Shared Dockerfile for all versions
│       ├── 1.1/
│       │   └── .devcontainer/
│       │       ├── devcontainer.json
│       │       ├── requirements.in
│       │       └── requirements.txt
│       ├── 1.2/
│       │   └── .devcontainer/
│       │       ├── devcontainer.json
│       │       ├── requirements.in
│       │       └── requirements.txt
│       └── 1.3/
│           └── .devcontainer/
│               ├── devcontainer.json
│               ├── requirements.in
│               └── requirements.txt
├── .github/
│   └── workflows/
│       └── build.yaml              # Automated build workflow
├── Taskfile.yaml                    # Task automation
└── README.md
```

### Regenerating Requirements

The `requirements.txt` files are generated from `requirements.in` using `pip-tools`. To regenerate the pinned dependencies for a specific version:

```bash
# For Runtime 1.1
task regenerate-requirements-txt-1.1

# For Runtime 1.2
task regenerate-requirements-txt-1.2

# For Runtime 1.3
task regenerate-requirements-txt-1.3
```

### Included Python Packages

All runtime versions include:
- **PySpark**: For distributed data processing
- **Delta-Spark**: Delta Lake support
- **pip-tools**: For dependency management
- **requests**: HTTP library
- **python-dateutil**: Date/time utilities
- **python-dotenv**: Environment variable management
- **dummy-notebookutils**: Mock utilities for Fabric notebook development

### Adding New Versions

To add a new Fabric Runtime version:

1. Create a new directory under `src/fabric-runtime/` (e.g., `1.4/`)
2. Add a `.devcontainer/` subdirectory
3. Create `devcontainer.json` with appropriate build args
4. Create `requirements.in` with the runtime's package versions
5. Add a task in `Taskfile.yaml` to regenerate requirements
6. Run the task to generate `requirements.txt`

The GitHub Actions workflow will automatically detect and build the new version.

## CI/CD

This repository uses GitHub Actions to automatically build and publish devcontainer images:

- **Trigger**: Pushes to `main` branch or manual workflow dispatch
- **Process**:
  1. Discovers all runtime versions in `src/` directory
  2. Builds each version as a separate matrix job
  3. Tags images with version and timestamp
  4. Pushes to GitHub Container Registry at `ghcr.io/e-gineering/devcontainer-images/fabric-runtime`

Images are tagged with both the version (e.g., `1.2`) and a timestamped version (e.g., `1.2_2024-01-15T10-30-45Z`).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2024 E-gineering

## Resources

- [Microsoft Fabric Documentation](https://learn.microsoft.com/en-us/fabric/)
- [Synapse Spark Runtime Repository](https://github.com/microsoft/synapse-spark-runtime)
- [DevContainers Specification](https://containers.dev/)
