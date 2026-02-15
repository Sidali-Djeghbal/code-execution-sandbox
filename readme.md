## Project Approach
This project implements a multi-layered security stack to execute untrusted code safely. The architecture separates the execution environment from the host system using containerization and strict resource constraints.
# TODOs
## Phase 1: Backend Infrastructure (FastAPI & Docker)

- [ ] Initialize FastAPI project and define Pydantic schemas for request/response.
- [ ] Install `docker` Python SDK and verify connection to Docker socket.
- [ ] Create a `sandbox.py` utility to handle container lifecycle.
- [ ] Configure Docker host limits.
- [ ] Implement a 2-second SIGKILL timeout for infinite loops.
- [ ] Create an endpoint to capture and return `stdout` and `stderr`.

## Phase 2: Frontend Implementation (React & Monaco)

- [ ] Scaffold React app and install `@monaco-editor/react`.
- [ ] Implement the code editor component with Python language support.
- [ ] Create an execution service using `fetch` or `axios`.
- [ ] Build a terminal display component for execution results.
- [ ] Add UI indicators for "Security Violation" (non-zero exit codes or timeouts).

## Phase 3: Security & Hardening

- [ ] Configure the container to run as a non-root user (UID 1000).
- [ ] Mount the code as a read-only volume.
- [ ] Implement a "tmpfs" mount for `/tmp` to allow limited, non-persistent writes.
- [ ] Add a rate-limiter to the FastAPI `/run` endpoint to prevent API abuse.

## Phase 4: Observability

- [ ] Log container exit codes to identify common attack patterns (e.g., OOMKilled).
- [ ] Display execution time and memory usage for each run in the UI.
