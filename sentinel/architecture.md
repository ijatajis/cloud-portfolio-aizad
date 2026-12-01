# SENTINEL – System Architecture

## 1. Architecture Overview

SENTINEL uses a lightweight, modular architecture built around a Python FastAPI backend, Linux system telemetry collectors, Docker CLI integration, Ansible automation, and a browser-based monitoring dashboard.

The architecture separates real-time telemetry collection from infrastructure health-check automation.

## 2. Architecture Components

### 2.1 FastAPI Backend

The backend provides two primary API endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | Serves the monitoring dashboard |
| `/api/health` | GET | Returns infrastructure health and telemetry data |
| `/api/ansible/run` | POST | Executes an Ansible health-check workflow |

### 2.2 Linux Host Telemetry

The backend collects host-level information, including:

- CPU count
- System load average
- Memory utilization
- System uptime
- Filesystem utilization

Linux system information is collected using operating system interfaces and system utilities.

### 2.3 Docker Telemetry

Docker monitoring uses two separate collection operations:

**Container Discovery**
- Enumerates running and stopped containers.
- Collects container names, states, status and port information.

**Resource Statistics**
- Collects CPU utilization.
- Collects memory consumption and percentage.
- Collects network and block I/O.
- Collects process counts.

Resource statistics are associated with containers by name.

If Docker statistics are unavailable, container inventory remains available where possible. This approach prevents telemetry failures from unnecessarily hiding container status.

### 2.4 Ansible Automation

Ansible operates as a separate infrastructure health-check workflow.

The FastAPI backend can trigger the Ansible playbook through the `/api/ansible/run` endpoint.

The workflow:

1. Validates local request access.
2. Checks the availability of the playbook, inventory and Ansible executable.
3. Executes the health-check playbook.
4. Collects uptime, memory, disk and Docker information.
5. Evaluates disk utilization against an 85% warning threshold.
6. Generates a timestamped JSON health report.
7. Returns the latest report through the API.

The execution includes a 60-second timeout.

### 2.5 Frontend Dashboard

The browser-based frontend consists of:

- HTML for dashboard structure.
- CSS for presentation and responsive layouts.
- JavaScript for API integration and telemetry rendering.

The dashboard retrieves information from `/api/health` and refreshes automatically every 30 seconds.

### 2.6 Service Monitoring

The backend checks the status of the Cloudflare Tunnel service through system service information.

This provides an additional operational visibility component for external connectivity.

## 3. Data Flow

```mermaid
flowchart TD
    A[Linux Host] --> B[FastAPI Backend]
    C[Docker CLI] --> B
    D[System Services] --> B

    B --> E[GET /api/health]
    E --> F[Browser Frontend]
    F --> G[Monitoring Dashboard]

    G -->|Refresh every 30 seconds| E

    H[Operator] -->|Local API Request| I[POST /api/ansible/run]
    I --> J[Ansible Playbook]
    J --> A
    J --> K[JSON Health Report]
    K --> I
```

## 4. Runtime Architecture

The application is managed through systemd on a Linux environment.

The FastAPI service runs behind a local application endpoint. External connectivity can be provided through a configured Cloudflare Tunnel.

## 5. Security Considerations

The current implementation includes a localhost request restriction for the Ansible execution endpoint.

Additional security considerations include:

- Authentication and authorization for operational endpoints.
- Secure handling of infrastructure credentials.
- Restricting access to sensitive telemetry.
- Protecting automation execution privileges.
- Reviewing reverse proxy and tunnel access controls.

The localhost restriction is an access check, not a complete authentication mechanism.

## 6. Design Considerations

The architecture follows several practical engineering principles:

- Separation of monitoring and automation workflows.
- Independent Docker inventory and resource-statistics collection.
- Graceful handling of unavailable telemetry.
- Structured JSON responses for integration.
- Time-bounded automation execution.
- Browser-based operational visibility.

## 7. Summary

SENTINEL demonstrates a practical approach to lightweight infrastructure monitoring and automation by combining Linux telemetry, Docker resource monitoring, FastAPI services and Ansible-based health checks.

The architecture is designed to improve operational visibility, simplify infrastructure health assessment and support proactive infrastructure maintenance.
