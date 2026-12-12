# Data Engineering Pipeline — Local Development & Docker

A reproducible workflow for developing Python data pipelines on Windows using PowerShell, VS Code, uv, and Docker Desktop.

## 1. Architecture

```mermaid
flowchart TD
    A[Windows host] --> B[uv: initialize project and manage dependencies]
    B --> C[Local virtual environment .venv]
    C --> D[Test pipeline locally]
    D --> E[Dockerfile]
    E --> F[Docker build: create image]
    F --> G[Docker run: execute container]
```

| Tool | Responsibility |
|---|---|
| PowerShell | Execute commands |
| Python | Execute pipeline code |
| uv | Manage Python environments and dependencies |
| Docker | Package and isolate the execution environment |
| VS Code | Develop and debug code |

## 2. One-time setup

Install uv and verify the tools. Start Docker Desktop before building or running containers.

```powershell
python -m pip install uv
python -V
uv --version
docker version
```

If uv is not recognized, verify installation with `python -m uv --version` and ensure its Scripts directory is on PATH.

## 3. Initialize a new project

Run from the parent directory. Skip initialization if the project already has a pyproject.toml.

```powershell
mkdir pipeline
cd pipeline
uv init --python=3.13 --no-package
uv add pandas pyarrow
New-Item pipeline.py -ItemType File
```

**Important:** In the tested uv 0.13.15 setup, `uv init --python=3.13` generated a packaged application with `src/pipeline/__init__.py`, `[project.scripts]`, and `[build-system]`. Explicitly using `--no-package` produced the standalone application structure required by this workshop. The underlying reason for the default behavior (version or configuration) has not been verified.

## 4. Develop and test locally

Save the following in `pipeline.py`:

```python
import sys
import pandas as pd

print("arguments", sys.argv)
day = int(sys.argv[1])

df = pd.DataFrame({"A": [1, 2], "B": [3, 4]})
print(df.head())
df.to_parquet(f"output_day_{day}.parquet")
print(f"Running pipeline for day {day}")
```

```powershell
uv run python pipeline.py 12
Get-ChildItem -Force
```

Expected output file: `output_day_12.parquet`.

### Verify the Python environment

```powershell
where.exe python
uv run where.exe python
python -c "import sys; print(sys.executable)"
uv run python -c "import sys; print(sys.executable)"
```

`where.exe` lists discoverable executables; `sys.executable` identifies the interpreter actually running. uv prioritizes the project's `.venv` environment. The global and virtual interpreters can share a Python version while using different dependencies.

In VS Code, use **Python: Select Interpreter** to select `.venv/Scripts/python.exe`.

## 5. Prepare Docker files

```powershell
New-Item Dockerfile, .dockerignore -ItemType File
```

Add to `.dockerignore`:

```text
.venv/
.git/
__pycache__/
*.parquet
```

Add to `.gitignore` (preserve existing entries):

```text
.venv/
__pycache__/
*.parquet
```

### Project structure

```text
pipeline/
├── .venv/            # Local Windows virtual environment
├── .python-version   # Python version preference
├── pyproject.toml    # Project metadata and dependencies
├── uv.lock           # Resolved dependency versions
├── main.py           # Optional uv-generated starter script
├── pipeline.py       # Pipeline code
├── Dockerfile        # Image build instructions
├── .dockerignore     # Docker build context exclusions
├── .gitignore        # Git exclusions
├── README.md         # Documentation
└── output_day_12.parquet  # Generated data
```

## 6. Define the Docker image

Save in `Dockerfile`:

```dockerfile
FROM python:3.13.11-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code

COPY pyproject.toml .python-version uv.lock ./
RUN uv sync --locked

COPY pipeline.py .

ENTRYPOINT ["uv", "run", "python", "pipeline.py"]
```

| Instruction | Purpose |
|---|---|
| FROM | Inherit an existing Linux/Python base image |
| COPY --from | Copy the uv executable from another image |
| WORKDIR | Set the working directory inside the image |
| COPY | Copy project files from the build context |
| RUN uv sync --locked | Create the container's Python environment using the lock file; fail if the lock needs updating |
| ENTRYPOINT | Define the executable at container runtime |

The host's Windows `.venv` is not copied into Docker. Docker creates its own Linux environment from the shared dependency specifications. For stronger reproducibility, pin the uv image version or digest instead of `latest`.

## 7. Build and run

From the directory containing the Dockerfile:

```powershell
docker build -t test:pandas .
docker images
docker run --rm test:pandas 12
```

`docker build` creates an image; `docker run` creates and executes a container. The argument `12` is passed to the entrypoint. `--rm` removes the container after execution.

### Optional: Persist generated data

Without a mount, output inside a removed container is lost. To retain output, create a host output directory:

```powershell
New-Item -ItemType Directory -Path output -Force
docker run --rm -v "${PWD}/output:/output" test:pandas 12
```

This requires changing the pipeline to write to `/output/output_day_{day}.parquet` when running in Docker (and rebuilding the image). For local execution, retain the original relative path or make the output directory configurable.

## 8. Troubleshooting

### Dockerfile not found

```powershell
Get-ChildItem -Recurse -Filter "Dockerfile*"
```

Navigate to the directory containing the Dockerfile and rebuild. The `.` in `docker build -t test:pandas .` selects the current directory as the build context.

### uv sync fails: Expected a Python module at src/pipeline/__init__.py

The project is configured as an installable package, but its source files were not copied into Docker before `uv sync`.

For this standalone workshop, remove `[project.scripts]` and `[build-system]` from the existing `pyproject.toml`, preserving the project metadata and dependencies. Then run:

```powershell
uv lock
uv sync --locked
uv run python pipeline.py 12
docker build -t test:pandas .
```

If dependencies are missing, first run `uv add pandas pyarrow`. Restore the Dockerfile if it was removed. The generated `src/` directory can remain unused; only delete it after verifying it contains no needed code.

For an intentionally packaged project, instead copy `README.md` and `src/` into the image before `uv sync`, or use a dependency-only installation with `uv sync --locked --no-install-project` and an appropriate runtime command such as `uv run --no-sync python pipeline.py` for a standalone script.

## 9. Daily development workflow

| Change | Commands |
|---|---|
| Python code | `uv run python pipeline.py 12`, rebuild, run container |
| Add dependency | `uv add <package>`, test, rebuild, run container |
| Remove dependency | `uv remove <package>`, test, rebuild, run container |
| Dockerfile | Rebuild and run container |
| Runtime argument only | `docker run --rm test:pandas 10` (no rebuild) |
| New project | Initialize with `uv init --python=3.13 --no-package` |

## 10. PowerShell cheat sheet

| Objective | Command |
|---|---|
| List files | `Get-ChildItem -Force` |
| Create file | `New-Item pipeline.py` |
| Read file | `Get-Content pyproject.toml` |
| Locate Python | `where.exe python` |
| Check Python version | `python -V` |
| Initialize standalone project | `uv init --python=3.13 --no-package` |
| Install dependencies | `uv add pandas pyarrow` |
| Update lock file | `uv lock` |
| Synchronize environment | `uv sync --locked` |
| Run script locally | `uv run python pipeline.py 12` |
| Build image | `docker build -t test:pandas .` |
| List images | `docker images` |
| Run container | `docker run --rm test:pandas 12` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| Open Bash inside a new container | `docker run -it --rm --entrypoint bash test:pandas` |
| Remove stopped containers (all) | `docker container prune` |

## Key takeaway

Develop locally → test with uv → define Dockerfile → build image → run container.

Python executes code, uv manages dependencies, and Docker reproduces the execution environment. The local and container environments are independent, but share the project's dependency specifications.
