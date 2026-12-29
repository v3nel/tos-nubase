# Privacy policy — Nubase for TerraMaster TOS 7

Last updated: 2026-12-28. This policy covers the TOS 7 package of Nubase published by Venel (https://github.com/v3nel/tos-nubase). The package runs the upstream application (https://github.com/OtterMind/Nubase) on your own NAS.

## 1. Who is responsible

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics and no crash reports are added by the package.

## 2. What is stored, data flows, and where

All data stays on your NAS, under the application data folder:

- Platform user accounts, project configurations, encrypted project credentials, SQL snippets, execution history, AI memory records, embeddings, PostgreSQL 15 database files, and Redis state.
- Auto-generated database password and encryption keys stored under data/secrets/ (directory mode 700, files mode 600).
- DockerAppData/nubase/data (mounted at /data): PostgreSQL 15 + pgvector database, Redis state, writable HOME, and generated secrets (mode 600 inside mode 700)

**Data flows:** All API requests, database queries, and Studio sessions stay between your browser/clients and the Nubase container on your NAS. PostgreSQL and Redis communicate solely over loopback (127.0.0.1) inside the container, and all persistent state lives under DockerAppData/nubase/data.

## 3. Retention period

Data is kept on your NAS until you delete it in the application or remove the application data folder. Container logs are rotated automatically (3 files of 10 MB). Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is removed.

## 4. Your rights (access, rectification / correction, portability / export, erasure / deletion)

Because all data lives locally on your NAS, you can exercise every right yourself without contacting the package author:

- **Access**: inspect stored files directly in the TOS File Manager under `DockerAppData/nubase`, or view your records in the application interface.
- **Rectification / Correction**: edit settings, configuration files, or records directly inside the application or in `DockerAppData/nubase` (restart the app after editing config files).
- **Portability / Export**: copy or archive `DockerAppData/nubase` (and use any built-in export feature of Nubase) with the TOS File Manager or standard backup tools.
- **Erasure / Deletion**: delete individual records inside the application, or erase everything permanently by uninstalling Nubase in the App Center with "delete application data" enabled (or removing `DockerAppData/nubase`).

If other people use your instance, you are responsible for answering their requests (GDPR articles 15 to 21 where they apply).

## 5. Security measures

- The containers run as a non-root user (UID:GID 999:999), with init: true, stop_grace_period: 30s, all Linux capabilities dropped (cap_drop: [ALL]), and no-new-privileges:true.
- Shell wrappers terminate with exec so SIGTERM stops PID 1 cleanly with zero zombie processes.
- No privileged mode, no host network, no Docker socket, no sensitive host bind mount, and no reserved TOS system port are used.
- No secrets, tokens, or passwords are hardcoded or set empty in docker-compose.yml; first-start secrets (where generated) use umask 077 with mode 700 directories / mode 600 files and are never logged.
- The image is pulled from Docker Hub and pinned by digest (ottermind/nubase:v0.1.4).
- Runs non-root as postgres (UID:GID 999:999), with internal PostgreSQL and Redis bound to 127.0.0.1 only (reserved port 5432 is not published).
- Generated secrets (postgres_password, pgrst_encryption_master_key, metadata_service_role_key) are created on first start with umask 077 (dir mode 700, files mode 600) and never logged.
- Upstream image caveat: ottermind/nubase:v0.1.4 is the latest available Docker Hub tag (Debian 12.13, Java 17); Trivy reports unpatched upstream CVEs in the base image/JAR/gosu that cannot be fixed solely by packaging.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Sharing with third parties — APIs, endpoints, and regions

The package itself shares nothing and sends no telemetry. Network connections, third-party APIs, endpoints, and regions used by the application:

- 100% local / no third-party APIs contacted by default without explicit user configuration.
- Optional integrations contacted only if you configure keys/endpoints in Nubase: OpenAI (https://api.openai.com, United States), Anthropic (https://api.anthropic.com, United States), Zenmux (https://zenmux.ai/api/vertex-ai), custom OpenAI-compatible LLM endpoints (or local Ollama), Cloudflare Workers API (https://api.cloudflare.com/client/v4, Global/US), S3/R2 object storage, OAuth providers (Google, GitHub, WeChat), and your SMTP server.

## 7. Deletion channel and contact

- To delete all data: App Center → Nubase → Uninstall → choose to delete the application data, or delete the folder DockerAppData/nubase in the file manager.
- Questions about this package or this policy: open an issue at https://github.com/v3nel/tos-nubase/issues (no account data is needed; do not post personal data).
- Questions about the application itself: https://github.com/OtterMind/Nubase/issues

## Résumé en français

Toutes les données restent sur votre NAS, dans le dossier DockerAppData/nubase. L'auteur du paquet ne reçoit aucune donnée (pas de télémétrie). Conservation : jusqu'à ce que vous les supprimiez. Vos droits en libre-service (accès, rectification/correction, portabilité/export, effacement/suppression) s'exercent directement sur le NAS via l'application ou le gestionnaire de fichiers TOS. API tierces : voir la section 6 ci-dessus. Suppression : désinstaller l'app en choisissant de supprimer les données, ou supprimer le dossier DockerAppData/nubase. Contact : https://github.com/v3nel/tos-nubase/issues
