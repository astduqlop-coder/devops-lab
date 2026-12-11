# Estado del Laboratorio (`devops-lab`)

> Última actualización verificada: `2026-12-11`

## Topología Hyper-V (`10.10.20.0/24`)
| Nodo | IP privada | SO | Seguridad / Red |
| --- | --- | --- | --- |
| `srvubuntu01` | `10.10.20.11` | Ubuntu 26.04.1 LTS | `ufw` (deny incoming, `22/tcp`, `8000/tcp` desde `10.10.20.0/24`) |
| `srvrocky01` | `10.10.20.12` | Rocky Linux 10.3 | `firewalld` (rich rule `8000/tcp` desde `10.10.20.0/24`) + SELinux `Enforcing` |

- Nodo de control: WSL 2 (Ubuntu 26.04.1 LTS) con Ansible y Docker Engine nativo.

## Repositorios
- **`syspulse`**: repositorio público en GitHub ([`astduqlop-coder/syspulse`](https://github.com/astduqlop-coder/syspulse)) + imagen pública en GHCR (`ghcr.io/astduqlop-coder/syspulse`).
- **`devops-lab`**: repositorio público en GitHub ([`astduqlop-coder/devops-lab`](https://github.com/astduqlop-coder/devops-lab)) con infraestructura y despliegue en Ansible (`ansible/playbooks/bootstrap.yml`, `deploy-syspulse.yml`; roles `firewall`, `docker_engine`, `syspulse`).

## Capas completadas (`syspulse` y `devops-lab`, Capas 1–5)
- [x] **Capa 1 — App y tests**: FastAPI (`app/main.py`, `app/config.py`, `app/metrics.py`) con `/health`, `/api/metrics`, `/metrics` (Prometheus) y `/` endurecido (CSP/anti-XSS); 20 tests en `pytest` (`tests/test_app.py`) y lint con `ruff`.
- [x] **Capa 2 — Contenedor**: `Dockerfile` multi-stage sobre `python:3.12-alpine`, usuario non-root (`10001:10001`), `.dockerignore` y `HEALTHCHECK` sobre `/health`.
- [x] **Capa 3 — CI/CD**: GitHub Actions (`.github/workflows/ci.yml`) con `ruff`, `pytest`, Hadolint, build Docker Buildx, escaneo Trivy (`CRITICAL,HIGH`, `exit-code: 1`) y publicación en GHCR.
- [x] **Capa 4 — Despliegue Ansible**: `deploy-syspulse.yml` idempotente en Ubuntu y Rocky (`changed=0` en `--check --diff` y ejecución real); firewall por subred (`ufw`/`firewalld`), aserción SELinux `Enforcing` compatible con `--check` (`check_mode: false`), clave GPG de Docker en Ubuntu verificada por checksum SHA-256 (`docker_ubuntu_gpg_checksum`), `docker_user` dinámico sin usuarios locales codificados, Docker CE en EL10 con `"firewall-backend": "nftables"` + `net.ipv4.ip_forward=1`, y contenedor endurecido (`read_only`, `tmpfs /tmp`, `cap_drop: ALL`, `no-new-privileges:true`, montaje `:ro`/`:ro,Z` de `host-os-release`).
- [x] **Capa 5 — Documentación de portfolio**: `README.md` técnico en inglés en `syspulse` y `devops-lab` (badges reales, diagramas Mermaid, tablas de endpoints/decisiones técnicas, guías reproducibles y comandos de verificación post-despliegue) y actualización de `docs/LAB_STATE.md`.

## Siguiente paso inmediato
- [ ] **Siguiente bloque**: iniciar AWS + Terraform (enfoque `SAA-C03`) y proyecto `netprobe` (Go).
