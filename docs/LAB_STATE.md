# Estado del Laboratorio (`devops-lab`)

> Última actualización verificada: `2026-12-13`

## Topología Hyper-V (`10.10.20.0/24`)
| Nodo | IP privada | SO | Seguridad / Red |
| --- | --- | --- | --- |
| `srvubuntu01` | `10.10.20.11` | Ubuntu 26.04.1 LTS | `ufw` (deny incoming, `22/tcp`, `8000/tcp` desde `10.10.20.0/24`) |
| `srvrocky01` | `10.10.20.12` | Rocky Linux 10.3 | `firewalld` (rich rule `8000/tcp` desde `10.10.20.0/24`) + SELinux `Enforcing` |

- Nodo de control: WSL 2 (Ubuntu 26.04.1 LTS) con Ansible, Terraform, TFLint, Trivy, AWS CLI v2 y Docker Engine nativo.

## Repositorios
- **`syspulse`**: repositorio público en GitHub ([`astduqlop-coder/syspulse`](https://github.com/astduqlop-coder/syspulse)) + imagen pública en GHCR (`ghcr.io/astduqlop-coder/syspulse`).
- **`devops-lab`**: repositorio público en GitHub ([`astduqlop-coder/devops-lab`](https://github.com/astduqlop-coder/devops-lab)) con infraestructura y despliegue en Ansible (`ansible/playbooks/bootstrap.yml`, `deploy-syspulse.yml`; roles `firewall`, `docker_engine`, `syspulse`).
- **`terraform-aws-syspulse`**: repositorio público en GitHub ([`astduqlop-coder/terraform-aws-syspulse`](https://github.com/astduqlop-coder/terraform-aws-syspulse)) con IaC modular en Terraform (`SAA-C03`) para AWS Academy Learner Lab.

## Capas completadas (`syspulse` y `devops-lab`, Capas 1–5)
- [x] **Capa 1 — App y tests**: FastAPI (`app/main.py`, `app/config.py`, `app/metrics.py`) con `/health`, `/api/metrics`, `/metrics` (Prometheus) y `/` endurecido (CSP/anti-XSS); 20 tests en `pytest` (`tests/test_app.py`) y lint con `ruff`.
- [x] **Capa 2 — Contenedor**: `Dockerfile` multi-stage sobre `python:3.12-alpine`, usuario non-root (`10001:10001`), `.dockerignore` y `HEALTHCHECK` sobre `/health`.
- [x] **Capa 3 — CI/CD**: GitHub Actions (`.github/workflows/ci.yml`) con `ruff`, `pytest`, Hadolint, build Docker Buildx, escaneo Trivy (`CRITICAL,HIGH`, `exit-code: 1`) y publicación en GHCR.
- [x] **Capa 4 — Despliegue Ansible**: `deploy-syspulse.yml` idempotente en Ubuntu y Rocky (`changed=0` en `--check --diff` y ejecución real); firewall por subred (`ufw`/`firewalld`), aserción SELinux `Enforcing` compatible con `--check` (`check_mode: false`), clave GPG de Docker verificada por SHA-256, `docker_user` dinámico, Docker CE en EL10 con `nftables` + `ip_forward=1` y contenedor endurecido (`read_only`, `tmpfs`, `cap_drop: ALL`, `no-new-privileges`).
- [x] **Capa 5 — Portfolio local**: `README.md` técnico en inglés en `syspulse` y `devops-lab` y registro inicial en `docs/LAB_STATE.md`.

## Bloque AWS + Terraform (`SAA-C03`) completado
- [x] **Fase 1 (`modules/network`)**: VPC Multi-AZ (`10.20.0.0/16`, 2 subredes públicas / 2 privadas, NAT Gateway opcional con `enable_nat_gateway=false` por defecto), S3 Gateway Endpoint gratuito, CI en GitHub Actions con actions pineadas por SHA (`fmt`, `validate`, `tflint`, `trivy`) y `ADR-001`.
- [x] **Fase 2 (`modules/compute`)**: ALB + ASG Multi-AZ en subredes privadas, encadenamiento SG-a-SG sin SSH, IMDSv2 (`hop_limit=1`), EBS `gp3` cifrado, `LabInstanceProfile`/SSM, contenedor `syspulse` endurecido, prevención de race condition NAT→ASG, `ADR-002` y verificación real con `apply`/`destroy` en Learner Lab.
- [x] **Documentación portfolio AWS**: `README.md` técnico en inglés con diagrama Mermaid, matriz `SAA-C03`, runbook reproducible y enlaces cruzados.

## Siguiente paso inmediato
- [ ] **Próximos bloques abiertos**: observabilidad/autoescalado AWS opcional (CloudWatch Alarms + Target Tracking Scaling) o inicio del proyecto `netprobe` (Go).
