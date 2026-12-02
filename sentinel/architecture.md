# SENTINEL – System Architecture

## 1. Architecture Overview

SENTINEL uses a lightweight, modular architecture built around a Python FastAPI backend, Linux system telemetry collectors, Docker CLI integration, Ansible automation, and a browser-based monitoring dashboard.

The architecture separates dashboard telemetry collection from infrastructure health-check automation.

## 2. Architecture Components

### 2.1 FastAPI Backend

The application exposes the following primary routes:

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | Serves the monitoring dashboard |
| `/api/health` | GET | Returns infrastructure health and telemetry data |

The backend acts as the central interface between infrastructure telemetry collectors and the browser-based dashboard.

### 2.2 Linux Host Telemetry

The backend collects host-level information, including:

- CPU information and logical processor count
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

The playbook performs the following operations:

1. Collects system uptime and CPU load.
2. Collects memory utilization.
3. Collects filesystem utilization.
4. Collects Docker container status.
5. Evaluates disk utilization against an 85% warning threshold.
6. Assembles infrastructure health information.
7. Generates a timestamped JSON health report.

The generated reports are stored under `ansible/reports/`.

Ansible health checks are currently a separate operational workflow and are not integrated into the dashboard API.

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

    H[Operator] --> I[Ansible Playbook]
    I --> A
    I --> J[JSON Health Report]
```

## 4. Runtime Architecture

The application is managed through systemd on a Linux environment.

The FastAPI service runs behind a local application endpoint. External connectivity can be provided through a configured Cloudflare Tunnel.

## 5. Security Considerations

Security considerations for the current architecture include:

- Excluding infrastructure-specific configuration and inventory files from the public portfolio.
- Avoiding publication of operational reports and production logs.
- Protecting production credentials and private network information.
- Applying appropriate access controls to infrastructure monitoring services.
- Restricting automation execution privileges.
- Reviewing reverse proxy and tunnel access controls.

Ansible health checks are executed as a separate operational workflow.

## 6. Design Considerations

The architecture follows several practical engineering principles:

- Separation of monitoring and automation workflows.
- Independent Docker inventory and resource-statistics collection.
- Graceful handling of unavailable telemetry.
- Structured JSON responses for integration.
- Timestamped infrastructure health reporting.
- Browser-based operational visibility.

## 7. Summary

SENTINEL demonstrates a practical approach to lightweight infrastructure monitoring and automation by combining Linux telemetry, Docker resource monitoring, FastAPI services and Ansible-based health checks.

The architecture is designed to improve operational visibility, simplify infrastructure health assessment and support proactive infrastructure maintenance.