# Ansible Role: Grafana

## Deployment notes

Anonymous administrator access is disabled. Configure authenticated access before upgrading. Set use_flame, use_traefik and use_traefik_tls explicitly when needed.

Requires community.docker >= 3.6 and the Docker Compose v2 CLI plugin. The module uses Docker CLI discovery instead of docker_compose_bin. Provision the external network first if use_dkr_net is enabled. The role reconciles the project without running compose down.
