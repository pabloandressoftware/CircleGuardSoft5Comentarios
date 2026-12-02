# CircleGuard Monorepo

**Absolute Privacy. High-Speed Containment. Secure Campus.**

CircleGuard is a state-of-the-art university contact tracing and fencing system designed to identify interconnected contact groups ("Circles") and apply rapid health fences while preserving individual anonymity.

---

## Vision & Mission

Our vision is a university campus where health containment speed outpaces lab confirmation timelines without compromising student privacy. CircleGuard leverages campus-native intelligence—class schedules and WiFi infrastructure—to deliver a human-validated, graph-based protection ecosystem.

### Key Differentiators
- **Privacy-as-Code**: Zero real-name exposure outside a secure Health Center vault.
- **Recursive Containment**: Status promotion cascades (Suspect → Probable → Confirmed) that trigger in milliseconds.
- **Campus Integration**: Smart check-ins using existing WiFi AP triangulation and Bluetooth Low Energy (BLE).

---

## Success Metrics

| Metric | Target | Measurement |
|:---|:---|:---|
| **Containment Speed** | < 60 Seconds | Automated test of promotion engine cascade |
| **Privacy Compliance** | 100% Anonymity | Penetration test on graph database (Zero real names) |
| **Check-in Adoption** | > 70% | Analytics on scheduled class contact validation |
| **False Positive Rate** | < 15% | Post-fence surveys of actual vs. suspected contact |
| **System Uptime** | 99.5% | 7:00 AM – 10:00 PM (Academic Peak Hours) |

---

## Architecture Overview

CircleGuard follows a **Microservice Architecture** built on a **Hybrid Data Model**.

### Core Engine
1. **Status Promotion Machine**: Uses **Neo4j** for recursive graph traversals to identify contacts within a 14-day temporal window.
2. **Anonymization Vault**: A segregated **PostgreSQL** vault handles salted-hash identity mapping, compliant with **FERPA** regulations.
3. **Event-Driven Core**: **Apache Kafka** manages asynchronous status changes, audit logs, and notification dispatches.

### Services Directory
- **Auth Service**: Dual-chain LDAP (University) / Local (Guest) auth with Dynamic RBAC.
- **Identity Service**: Cryptographic vault for anonymizing real identities.
- **Promotion Service**: The status engine (Recursive Graph Processing).
- **Notification Service**: Multi-channel dispatcher (Push/Email/SMS).
- **Form Service**: Dynamic health questionnaire engine.
- **Gateway Service**: Campus entry validation via signed, time-limited QR tokens.
- **Dashboard Service**: Geospatial hotspot analytics (Privacy-preserving).
- **File Service**: Secure certificate and document storage (S3-compatible).

---

## Technical Stack

| Layer | Technology | Rationale |
|:---|:---|:---|
| **Backend** | Spring Boot 3.2.4 / Java 21 | Enterprise-grade maturity & low-latency Jakarta EE support. |
| **Graph DB** | Neo4j 5.26 | High-performance recursive traversals unreachable with SQL. |
| **Relational DB**| PostgreSQL 16 | ACID compliant storage for identity and configuration. |
| **Message Bus** | Apache Kafka 7.6 | Persistent, audit-trailed event log for status dispatches. |
| **Caching** | Redis 7.2 | L2 distributed cache for rapid entry-gate status validation. |
| **Mobile/Web** | Expo (React Native) | Unified codebase across iOS, Android, and Browser. |
| **Infra** | Kubernetes | Orchestration for high availability and auto-scaling. |

---

## Roadmap

### Phase 1: MVP — The Intelligence Core (Current)
- [x] Status Promotion Machine (Suspect → Probable → Confirmed).
- [x] Temporal graph with 14-day TTL edges.
- [x] Multi-channel fence notifications (Push/Email/SMS).
- [ ] Health Center de-identification console.

### Phase 2: Growth — Spatial Intelligence
- [ ] WiFi AP triangulation integration.
- [ ] Campus entry validation (Gatekeeper) QR integration.
- [ ] LMS integration for "Remote Attendance" status automation.

### Phase 3: Vision — Full Ecosystem
- [ ] Off-campus circle detection via P2P Bluetooth.
- [ ] Global Health Dashboard with hotspot visualization.
- [ ] Lab API bridge for automated test result ingestion.

---

## Local Development

### 1. Infrastructure
Ensure Docker is installed, then start the middleware stack:
```bash
docker-compose -f docker-compose.dev.yml up -d
```
*Middleware includes: PostgreSQL, Neo4j, Kafka, Zookeeper, Redis, and OpenLDAP.*

### 2. Build & Run
CircleGuard uses Gradle for parallel builds across services:
```bash
# Start all microservices in parallel
./gradlew bootRun --parallel

# Start a specific service
./gradlew :services:<service-name>:bootRun
```

### 3. API Exploration
Every service exposes an OpenAPI 3.0 interface. Once running, visit:
`http://localhost:<service-port>/swagger-ui/index.html`

---

## Frontend Development

The frontend is built using **Expo (React Native)**, supporting iOS, Android, and Web from a single codebase located in `/mobile`.

### 1. Prerequisites
Ensure you have Node.js installed and dependencies loaded:
```bash
cd mobile
npm install
```

### 2. Run the Application
You can run the app in various modes depending on your target platform:

| Platform | Command | Notes |
|:---|:---|:---|
| **Development Menu** | `npm run start` | Opens the Expo Go start-up menu. |
| **Android** | `npm run android` | Requires Android Studio / Emulator or a connected device. |
| **iOS** | `npm run ios` | Requires macOS with Xcode / Simulator installed. |
| **Web Browser** | `npm run web` | Launches the dashboard/app in your default browser. |

### 3. Testing
To run frontend unit and component tests:
```bash
npm run test
```

---

## Testing

We maintain high system integrity via multi-level testing:

| Command | Scope |
|:---|:---|
| `./gradlew test` | Full system suite (Unit + Integration) |
| `./gradlew :services:<name>:test` | Single service testing |

**Note**: Integration tests use **Testcontainers** to spawn ephemeral Neo4j and PostgreSQL instances for zero-side-effect validation.

## Sprint 1

The [Sprint 1 runbook](docs/sprint-1-persona-a.md) covers versioned releases, AWS
EC2 bootstrap for dev/stage/prod, and the Playwright gate in Jenkins.

| Environment | EC2 hostname in Ohio (`us-east-2`) |
| --- | --- |
| Dev | `ec2-18-188-13-235.us-east-2.compute.amazonaws.com` |
| Stage | `ec2-13-59-101-106.us-east-2.compute.amazonaws.com` |
| Prod | `ec2-18-189-44-203.us-east-2.compute.amazonaws.com` |

These hostnames are for SSH. The application HTTPS URLs will be available
after the environment Compose and deployment are integrated. If an instance
is stopped and started again, check the stack's current `PublicDns` output.

The [CI and image packaging runbook](docs/sprint-1-persona-b.md) covers the
Jenkins, SonarQube and Nexus stack and the build and publication of the nine
application images.

### Deployment and promotion (HU-10)

The official deployment runs only for tags `vX.Y.Z` created by Release Please
when its release PR is merged into `main`. A normal merge to `main` does not
publish or deploy. The tag pipeline reuses the same immutable image:

```
tag vX.Y.Z → quality → publish 9 images → dev + smoke → E2E → stage + smoke
             → approver input → prod + smoke
```

Part 1 deploys auth, identity, promotion, form, gateway, the web client and the
middleware. Notification, file and dashboard are compiled, tested and published
but stay behind the `part2` Compose profile. See
[docs/sprint-1-persona-c.md](docs/sprint-1-persona-c.md#hu-10--despliegue-y-promoción-entre-ambientes)
for credentials, approval and local validation with `SKIP_DEPLOY=true`.

### Pending for the next operator: VM keys and deploy credentials

HU-10 is implemented and validated locally, but **no real deployment has been
executed yet**. The next operator needs to provide the VM access and the
environment secret files before running a release tag:

1. **Get the current VM hostnames.** Read the `PublicDns` output of the
   CloudFormation stacks `circleguard-dev`, `circleguard-stage` and
   `circleguard-prod` in `us-east-2`. The hostnames in the table above belong to
   an older run and must not be reused. This workstation has no AWS CLI, so a
   session with AWS credentials (or the stack outputs) is required.
2. **Confirm SSH.** The Jenkins host must reach TCP 22 on each VM; the security
   groups only allow the `SSH_CIDR` configured at bootstrap.
3. **Add the VM private key to Jenkins** as an *SSH Username with private key*
   credential:
   - ID: `circleguard-env-ssh`
   - Username: `ubuntu`
   - Private key: the `.pem` of the EC2 key pair (for example
     `circleguard-sprint1.pem`). Never commit the key to Git.
4. **Generate and upload the environment files.** Run these where `openssl` is
   available (the Jenkins container works), then upload each file as a Jenkins
   *Secret file*:
   - `circleguard-env-dev` → `bash deploy/new-env.sh dev <PublicDns-dev> [IP]`
   - `circleguard-env-stage` → `bash deploy/new-env.sh stage <PublicDns-stage> [IP]`
   - `circleguard-env-prod` → `bash deploy/new-env.sh prod <PublicDns-prod> [IP]`
   - Validate each one with `bash deploy/check-env.sh <file>`.
5. **Set the approver and the developer.** Define `CI_APPROVER_USER`
   (default `aprobador`), `CI_APPROVER_PASSWORD`, `CI_DEVELOPER_USER`
   (default `desarrollador`) and `CI_DEVELOPER_PASSWORD` in the CI `ci.env`.
   The local `C:\Users\Rodol\circleguard-ci.env` already has a generated
   approver password; set your own on a new CI host. The developer user only
   builds jobs and cannot administer Jenkins (HU-21).
6. **Baseline Sonar (recommended).** Run one analysis from `main`/`dev` before
   the first release tag so the 60 % new-coverage gate has a baseline.
7. **Release.** Merge `hu-10-deploy` into `dev`, merge `dev` into `main`, merge
   the Release Please PR to create the `vX.Y.Z` tag, and let the tag pipeline
   deploy dev, run E2E, promote stage and wait for the approver for prod.

Already created automatically: `nexus-registry` and `circleguard-e2e-health`
(the CI initializer) and `sonar-token` (the Sonar–Jenkins script). Still
missing by design: `circleguard-env-ssh` and `circleguard-env-dev/stage/prod`.
Until those exist, use `SKIP_DEPLOY=true` to validate the pipeline without
touching any VM.

HU-19 adds two optional paths: `kubeconfig-dev/stage/prod` (Kubernetes/k3s) and
`aws-terraform` (Terraform). Rebuild the Jenkins image to get `terraform`,
`helm`, `kubectl` and the AWS CLI. The expected Terraform layout, registry
requirements and Ingress/DNS steps are in
[docs/hu-19-pipeline.md](docs/hu-19-pipeline.md) and
[docs/hu-17-terraform-contrato.md](docs/hu-17-terraform-contrato.md).

Expected evidence after a real run: `published-images.txt`, the image digests,
`docker compose ps` per environment, smoke output, the Playwright report,
`deploy-<env>.txt` and `approval-prod.txt`.

---

## Parte 2 · Despliegue en AWS (v1.1.2) y cierre del Sprint 2

| Documento | Contenido |
| --- | --- |
| [Informe de la Parte 2](docs/informe/informe-parte-2.md) | Resumen, estado de las HU, problemas, limitaciones y guion de la sustentación |
| [Executive summary (EN)](docs/executive-summary.md) | Resumen de una página en inglés |
| [Arquitectura](docs/arquitectura.md) | Aplicación, infraestructura AWS, pipeline y observabilidad |
| [Manual de operaciones](docs/manual-operaciones.md) | CI, k3s, Helm, TLS, alertas, rollback, seguridad y retiro |
| [Costos](docs/costos.md) | Estimados, reales y ventana de cierre del 25-nov |
| [Evidencia HU-17 a HU-27](docs/evidencias/sprint-2.md) | Builds, digests, alertas y rollback |
| [Sprint 2](docs/agil/sprint-2.md) · [HU-22 eliminada](docs/agil/hu-22-eliminada.md) | Review, burndown y retrospectiva |
| [Presentación (PDF)](docs/presentacion/sustentacion-parte-2.pdf) | Diapositivas y guía de estudio |

## Parte 1 · Operación del pipeline y evidencias

Documentos: [arquitectura y pipeline (diagramas)](docs/arquitectura.md) ·
[informe de la Parte 1](docs/informe/informe-parte-1.md) ·
[registro de uso de IA](IAG_REGISTRO.md) · [gobierno de cambios](docs/gobernanza/cambios.md).

**Cómo se opera**

| Tarea | Cómo |
| --- | --- |
| Levantar el CI local (Jenkins, SonarQube, Nexus) | `bash infra/bootstrap/bootstrap-ci.sh --local <ci.env>`; usa `infra/ci/ci.env.example` como plantilla y guarda el archivo fuera del repositorio. |
| Pruebas unitarias y cobertura (≥ 60 % de líneas en auth, identity, promotion, form y gateway) | `gradle test jacocoTestReport jacocoTestCoverageVerification` |
| Pruebas de integración con Testcontainers (PostgreSQL y Kafka reales, requiere Docker) | `gradle :services:circleguard-identity-service:integrationTest :services:circleguard-form-service:integrationTest` |
| Probar el pipeline sin tocar ninguna VM | Ejecutar el job con `SKIP_DEPLOY=true` |
| Publicar y desplegar | Un tag `vX.Y.Z` (lo crea Release Please al unir su PR en `main`) recorre dev, E2E, stage, aprobación y prod. |
| **Terraform (HU-19)** | Un PR que toca `infra/` ejecuta `terraform plan`; un tag aplica dev/stage y, tras la aprobación, prod. Requiere la credencial `aws-terraform` y `infra/terraform/envs/<ambiente>` (HU-17). |
| **Kubernetes (HU-19)** | `DEPLOY_TARGET=helm` despliega con Helm en k3s y espera `kubectl rollout status`; `compose` conserva el despliegue por SSH. Credenciales `kubeconfig-dev/stage/prod`. |
| **Middleware en k3s** | Ejecutar el tag con `DEPLOY_MIDDLEWARE=true` para instalar PostgreSQL, Redis, Kafka, Neo4j y OpenLDAP en el namespace antes de los servicios. |
| **Rollback** | Ejecutar el job con `ROLLBACK_TAG=vX.Y.Z` y `ROLLBACK_ENV=dev|stage|prod`. Redespliega esa etiqueta ya publicada y corre la prueba de humo; prod pide la aprobación del usuario `aprobador`. |
| **Notificaciones de fallo** | El pipeline avisa por Discord (credencial `discord-webhook`) y por correo (`CI_SMTP_*` y `CI_NOTIFY_EMAILS` del `ci.env`). |
| **Observabilidad (HU-24)** | `CI_DISCORD_WEBHOOK=... GRAFANA_ADMIN_PASSWORD=... bash observability/instalar.sh`. Grafana/Prometheus/Alertmanager se abren con `kubectl port-forward`. Ver [docs/observabilidad.md](docs/observabilidad.md). |
| **Roles de Jenkins (HU-21)** | `admin` = `CI_JENKINS_USER`, `developer` = `CI_DEVELOPER_USER`, `approver` = `CI_APPROVER_USER`. Define `CI_DEVELOPER_PASSWORD` en el `ci.env` y reconstruye el CI. |
| **TLS de Kubernetes (HU-21)** | `bash deploy/k8s/cert-manager.sh` instala cert-manager y el emisor autofirmado; los Ingress de dev/stage/prod piden su certificado. Verifica con `bash deploy/k8s/verificar-tls.sh <host>`. |
| **Acceso a servicios (HU-21)** | auth-service queda cerrado por defecto; `/identities/map` exige JWT o clave interna y `/admin/**` exige `dashboard:view`. Ver [docs/seguridad-k8s.md](docs/seguridad-k8s.md). |

**Secretos.** Ningún servicio trae contraseñas ni claves por defecto: se inyectan por variables de entorno
(`deploy/new-env.sh` genera las de cada ambiente). Para correr un servicio en local hay que exportar
`DB_PASSWORD`, `JWT_SECRET`, `QR_SECRET` y, en identity, `VAULT_SECRET`, `VAULT_SALT` y `VAULT_HASH_SALT`.

**URLs de los ambientes.** Los nombres EC2 de la tabla anterior son solo para SSH y pertenecen a una ejecución
anterior; las URL HTTPS de la aplicación estarán disponibles cuando se complete un despliegue real.

---

## Versiones por ambiente y rollback (HU-27)

El [runbook HU-27](docs/hu-27-versiones-rollback.md) explica las notas de release,
el inventario observado de dev/stage/prod y la restauración mediante `helm rollback`.
Jenkins archiva las imágenes/revisiones antes y después y el tiempo hasta superar
el humo. La [demostración local](docs/evidencias/hu-27/README.md) restauró web de
v0.2.0 a v0.1.0 en 12.717 s; los ambientes reales siguen pendientes.

## Privacy & Compliance

- **FERPA Compliance**: Student identities are never stored in the contact graph.
- **Right to be Forgotten**: Users can trigger complete data purging via the Identity Vault.
- **Temporal Privacy**: All contact edges are automatically purged after 14 days.

## Infraestructura Terraform (HU-17)

Los ambientes dev/stage/prod reutilizan los módulos `network`, `cluster`,
`registry`, `storage` y `observability`. El [runbook HU-17](docs/hu-17-terraform.md)
explica cuenta/cuotas, bootstrap S3/DynamoDB, k3s, kubeconfigs, bloqueo,
idempotencia y apagado/destroy. La [evidencia](docs/evidencias/hu-17.md) distingue
validación local de aprovisionamiento real pendiente. Las configuraciones AWS
son plantillas que requieren cuenta y presupuesto confirmados.

## Jira del proyecto

[Abrir Jira (seraph.atlassian.net)](https://seraph.atlassian.net/?continue=https%3A%2F%2Fseraph.atlassian.net%2Fwelcome%2Fsoftware%3FprojectId%3D10000&atlOrigin=eyJpIjoiYWY4MGVkMmZlY2I1NDQwNWI1YjBmOTk4ZDNiNDc1MTgiLCJwIjoiamlyYS1zb2Z0d2FyZSJ9)
