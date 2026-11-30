# AduanaTrack — Contexto del proyecto

## 1. ¿De qué trata?

**AduanaTrack** es un *Sistema de Seguimiento Aduanero de Importaciones Marítimas* (código `PROY-ADU-2026-01`).
Permite a una agencia de aduanas llevar el control interno y la trazabilidad de cada **despacho de importación marítima**, desde su apertura hasta el levante de la mercancía.

- Proyecto académico: Universidad de San Martín de Porres (USMP), Facultad de Ingeniería y Arquitectura, curso *Diseño e Implementación de Sistemas*, **Grupo 2**. Docente: Mg. Juan Manuel Huapalla García.
- Metodología: **Scrum**, 3 sprints (15 historias de usuario, 85 story points).
- No se integra con SUNAT: datos como la numeración de la DAM, el canal de control o el levante se **registran manualmente** (se obtienen de sistemas externos).

### Roles de usuario
Agente de aduana, Cliente (importador) y Administrador. Usuarios demo: `agente`, `admin`, `cliente`.

### Equipo Scrum
| Integrante | Rol |
|---|---|
| Altamirano Zuñiga, Juan Diego | Product Owner |
| Tipian Jacobo, Alvaro Gustavo | Scrum Master |
| Linares Estivariz, Kiara Leticia | Developer · Frontend |
| Ponce Simeón, Patrick Vossler | Developer · Backend |
| Saavedra García, Fabio Enrique | Developer · Backend / DevOps |

## 2. Funcionalidades (Product Backlog)

| Sprint | Historias |
|---|---|
| **Sprint 1** (23 SP) | HU-01 Inicio de sesión · HU-02 Dashboard de despachos · HU-03 Registro de despacho · HU-04 Registro de importador (cliente) · HU-05 Embarque marítimo (BL) |
| **Sprint 2** (34 SP) | HU-06 Documentos del despacho · HU-07 Clasificación arancelaria · HU-08 Cálculo de tributos y liquidación · HU-09 Numeración de la DAM · HU-10 Canal de control |
| **Sprint 3** (28 SP) | HU-11 Citas en depósito · HU-12 Resultado de inspección · HU-13 Levante · HU-14 Notificaciones y alertas · HU-15 Reportes e indicadores |

Módulos ya presentes en el backend: `auth`, `auditoria`, `catalogo` (aduanas, regímenes), `cliente` (incl. cartas de poder), `despacho`, `embarque`, `documento`, `clasificacion` (partidas e ítems de factura), `liquidacion`, `dam`, `dashboard`, `seguridad`, `config`, `common`.

## 3. Stack tecnológico

### Backend
- **Java 21** + **Spring Boot 3.5** (Maven)
- Spring Web (API REST), Spring Security, Spring Data JPA, Bean Validation
- **PostgreSQL** como base de datos
- **Flyway** para migraciones (`backend/src/main/resources/db/migration`, V001–V010)
- **JWT (jjwt 0.12.6)** para autenticación; cookie con flag `COOKIE_SECURE`
- **Apache POI 6** (generación/lectura de Excel)
- Pruebas: Spring Boot Test + Spring Security Test
- Arquitectura por módulos de dominio: `controller → service → repository → entity`, con `dto` por módulo

### Frontend
- **React 19** + **TypeScript 6** + **Vite 8**
- **Material UI (MUI) 9** + Emotion
- **React Router 8**, **Axios**
- Pruebas: **Vitest**, Testing Library, jsdom
- Linter: **oxlint**
- Servido con **nginx** (contenedor) con proxy hacia el backend

### Base de datos
- PostgreSQL 16 (local en Docker; **Neon** en producción, plan gratuito)

## 4. Herramientas e infraestructura

| Área | Herramienta |
|---|---|
| Gestión del proyecto | **Jira Software** (proyecto SCRUM, tablero Kanban/Scrum) |
| Control de versiones | **Git + GitHub**, flujo **GitFlow** (`main`, `develop`, `feature/HU-XX-*`); commits con clave Jira (`SCRUM-27 ...`) |
| CI/CD | **GitHub Actions** (`ci.yml`: build y pruebas de backend/frontend) |
| Seguridad | **CodeQL**, **Semgrep**, **Gitleaks**, **Trivy**, Dependabot; reportes SARIF convertidos a Markdown (`.github/scripts/sarif_to_md.py`); política en `SECURITY.md` |
| Calidad | **SonarQube Cloud** (opcional, `sonar-project.properties`) |
| Contenedores | **Docker** y **Docker Compose** (`docker-compose.yml` local, `docker-compose.prod.yml`) |
| Despliegue | **Render** (plan gratuito, blueprint `render.yaml`): servicios `aduanatrack-backend` y `aduanatrack-frontend`; despliega desde `develop` |
| Estilo de código | `.editorconfig` |

### Notas de despliegue
- URL: https://aduanatrack-frontend.onrender.com
- El servicio se duerme tras 15 min sin uso (primera visita puede tardar ~1 min).
- Los PDF subidos (cartas de poder, documentos, cargo de DAM) se guardan en disco y se pierden al reiniciar el servicio (plan gratuito).
- Variables clave (`.env.example`): `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `JWT_SECRET` (≥32 caracteres), `COOKIE_SECURE`. Los secretos nunca se suben al repositorio.

## 5. Estructura del repositorio

```
AduanaTrack/
├── backend/        # API Spring Boot (Java 21, Maven, Dockerfile)
├── frontend/       # React + TS + Vite (pages, components, api, auth, theme)
├── database/       # Scripts de esquema
├── docs/           # product-backlog, sprint-1, sprint-2, seguridad, despliegue
├── .github/        # workflows (ci, codeql, security-scan), dependabot, scripts
├── docker-compose.yml / docker-compose.prod.yml
├── render.yaml
└── sonar-project.properties
```

## 6. Cómo levantarlo en local

```bash
cp .env.example .env      # completar POSTGRES_PASSWORD y JWT_SECRET
docker compose up --build # abre http://localhost
```

## 7. Flujo de trabajo

1. Tomar la subtarea en Jira → *En curso*.
2. Trabajar en la rama `feature/HU-XX-...` creada desde `develop`.
3. Commit con clave Jira.
4. Pull Request a `develop` (debe pasar CI + Security Scan + 1 revisión).
5. Al cerrar el sprint: PR `develop` → `main` y tag (`v0.1.0` para el Sprint 1).

Reglas completas en `CONTRIBUTING.md`.
