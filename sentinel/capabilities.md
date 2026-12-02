# SENTINEL – Technical Capabilities

## 1. Overview

SENTINEL is an infrastructure monitoring and automation platform designed to provide operational visibility across Linux servers and containerized environments.

The platform combines host resource telemetry, Docker monitoring, service health checks, and Ansible-based infrastructure health validation.

## 2. Infrastructure Monitoring

### Host Resource Telemetry
- CPU information and logical processor count.
- System load monitoring.
- Memory utilization monitoring.
- System uptime tracking.

### Disk Monitoring
- Filesystem utilization monitoring.
- Disk utilization warning evaluation against an 85% threshold.
- Disk utilization alerts in generated reports.

### Docker Resource Monitoring
- Container inventory and operational status.
- Container CPU utilization.
- Container memory utilization.
- Container network I/O statistics.
- Container block I/O statistics.
- Container process count monitoring.

### Service Monitoring
- Cloudflare Tunnel system service status monitoring.
- Operational service status visibility.
- Service health information through the monitoring backend.

## 3. Infrastructure Automation

SENTINEL includes an Ansible-based infrastructure health-check workflow.

Key capabilities:
- Ansible-based infrastructure health checks.
- Linux uptime and CPU load collection.
- Memory and filesystem utilization collection.
- Docker container status collection.
- Disk utilization threshold evaluation.
- Automated JSON health report generation.
- Separate operational workflow from the dashboard API.

## 4. Reporting and Observability

- Timestamped JSON health reports.
- Infrastructure resource utilization reporting.
- Disk utilization alert reporting.
- Centralized browser-based monitoring dashboard.
- Automatic dashboard refresh at 30-second intervals.
- Structured JSON responses for API integration.

## 5. Application Architecture

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Infrastructure Automation | Ansible |
| Container Monitoring | Docker CLI |
| Operating System | Ubuntu Linux |
| API Communication | REST API / JSON |
| Process Management | systemd |
| Remote Access | Cloudflare Tunnel |

## 6. Engineering Focus

SENTINEL demonstrates practical engineering capabilities in:

- Infrastructure observability.
- Linux server administration.
- Container resource monitoring.
- Infrastructure automation.
- REST API development.
- Backend and frontend integration.
- Operational reporting.
- Self-hosted platform deployment.
- Linux service management.
- Infrastructure health assessment.

## 7. Project Status

**Current Release:** v0.3.0

**Development Status:** Active Development

**Project Category:** Infrastructure Monitoring / Platform Engineering

---

*This documentation describes the publicly shareable capabilities of SENTINEL. Internal infrastructure configurations, production endpoints, credentials, and sensitive operational information are intentionally excluded.*