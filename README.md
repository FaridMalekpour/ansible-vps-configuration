# Containerized Ansible VPS Configuration

Automated configuration and validation of Linux VPSs using Ansible, Docker and Docker Compose.

## Features

- Multi-host configuration over SSH
- Reusable Ansible roles and Jinja2 templates
- Package, directory, user and service management
- Nginx configuration and conditional handlers
- HTTP health checks and failure handling
- Idempotent configuration
- Containerized Ansible controller with read-only SSH credential mounts

## Requirements

- Docker and Docker Compose
- Ubuntu target servers with SSH and Python 3
- SSH key authentication and verified host keys

## Usage

Copy and configure the example inventory:

```bash
cp inventory.ini.example inventory.ini
```

Build the controller:

```bash
docker compose build controller
```

Execute the playbook:

```bash
docker compose run --rm controller
```

## Failure Test

```bash
docker compose run --rm controller \
  ansible-playbook -i inventory.ini site.yml \
  -e "nginx_expected_content=INVALID"
```

## Test Results

| Scenario | Result |
|---|---|
| Existing VPS | 0 changes |
| Fresh VPS | 6 changes |
| Multi-host second run | 0 changes on both hosts |
| Successful execution | Exit code 0 |
| Intentional health check failure | Exit code 2, approval prevented |

Execution logs are available in `test-results/`.

## Security and Scope

SSH credentials are mounted at runtime and are not included in the Docker image or repository.

This project was tested against two Linux VPSs in a lab environment. Deployment approval is simulated, not integrated with a production provisioning system.
