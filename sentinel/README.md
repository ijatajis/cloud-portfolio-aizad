# SENTINEL – Infrastructure Monitoring & Automation

**Version:** 0.3.0  
**Category:** Infrastructure Monitoring / Platform Engineering  
**Status:** Active Development

## Overview

SENTINEL is a lightweight infrastructure monitoring and automation platform developed to improve operational visibility across Linux hosts and containerized environments.

The platform combines a Python FastAPI backend, browser-based monitoring dashboard, Docker telemetry collection, and Ansible-based infrastructure health checks.

## Key Capabilities

- **Host Telemetry:** CPU information, system load, memory utilization and uptime.
- **Disk Monitoring:** Filesystem utilization with configurable warning thresholds.
- **Docker Monitoring:** Container inventory, operational status, CPU, memory, network I/O and block I/O statistics.
- **Service Monitoring:** Cloud connectivity service status.
- **Infrastructure Automation:** On-demand Ansible health-check execution through a REST API.
- **Health Reporting:** Timestamped JSON reports with disk utilization alerts.
- **Dashboard:** Browser-based monitoring interface with automatic 30-second refresh.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Infrastructure Automation | Ansible |
| Container Monitoring | Docker CLI |
| Operating System | Linux / Ubuntu |
| API | REST / JSON |
| Runtime Management | systemd |

## Architecture

SENTINEL uses a modular architecture consisting of:

1. FastAPI backend for telemetry collection and API services.
2. Linux host telemetry collectors.
3. Docker CLI integration for container monitoring.
4. Ansible playbook for infrastructure health checks.
5. Browser-based dashboard for operational visibility.
6. JSON-based reporting for health-check results.

See [Architecture Documentation](architecture.md) for further details.

## Operational Workflow

- The dashboard retrieves infrastructure information through the `/api/health` endpoint.
- Docker inventory and resource statistics are collected independently.
- Ansible health checks can be triggered through `/api/ansible/run`.
- The automation workflow generates timestamped JSON health reports.
- Disk utilization reaching 85% triggers a warning.

## Security Considerations

- Infrastructure-specific configuration and inventory files are excluded from this public portfolio.
- Operational reports and production logs are not published.
- The Ansible execution endpoint includes a localhost access restriction in the current implementation.
- Production credentials, private network details and sensitive operational information are not included.

## Project Scope

SENTINEL demonstrates practical engineering experience in:

- Linux infrastructure monitoring.
- Container resource telemetry.
- REST API development.
- Infrastructure automation.
- Operational reporting.
- Monitoring and troubleshooting workflows.

This repository contains sanitized technical documentation for portfolio and demonstration purposes. It does not expose production source code or confidential infrastructure configurations.
