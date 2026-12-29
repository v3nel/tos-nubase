# Nubase for TerraMaster TOS 7

Nubase is an open-source, self-hosted AI-native backend platform bundling PostgreSQL 15 with pgvector, Redis, a REST/Auth/Storage/Functions API, durable AI memory, MCP server tools, and the Studio web dashboard in one container.

TOS 7 App Center package (Docker, x86_64 and aarch64) of [Nubase](https://github.com/OtterMind/Nubase), published by Venel.

- Help and privacy policy (config.ini help link): https://v3nel.github.io/tos-nubase/
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Web interface after install: http://<NAS-IP>:19998/studio/

## Features

- All-in-one self-hosted backend: PostgreSQL 15 with pgvector, Redis, Java 17 API, and Studio web UI on port 19998
- Isolated per-project databases with PostgREST-compatible /rest/v1 API and Row Level Security
- Built-in Auth (signup, login, MFA/TOTP, JWTs), Storage configuration, Assets, Functions, Cron, and AI Memory APIs
- MCP server endpoint (/mcp) for AI coding agents
- PostgreSQL and Redis bound strictly to 127.0.0.1 inside the container (port 5432 not exposed on the host)

## How to use

1. Wait for PostgreSQL, Redis, and the Nubase backend to initialize on first start (usually 30–90 seconds), then open http://&lt;NAS-IP&gt;:19998/studio/.
2. Create your Studio account directly (email verification is disabled by default because no SMTP server is included), then create a project and click Provision to initialize its database.
3. Back up the entire DockerAppData/nubase/data directory, especially data/secrets/, so generated encryption keys and database credentials remain intact.
4. PostgreSQL (5432) and Redis (6379) listen only on 127.0.0.1 inside the container and are not exposed on your LAN.

## Package details

| Item | Value |
|---|---|
| App ID | nubase |
| Package version | 0.1.4 |
| Image | ottermind/nubase:v0.1.4 (Docker Hub) |
| Multi-arch index digest | sha256:0a69fe49581627edae8f5930406d53dc2c42e4ade82df0eaf747f8530efbcf46 |
| x86_64 digest | sha256:1c129dcbb1d44957b6f719a095638ebe40aa5941e4cfcc0daf7d3503b1dc32be |
| aarch64 digest | sha256:fb361bdc73bfecc7e5c69f6f15ca7c87c199119df0ecd4fe65495d712faa2cd1 |
| User | 999:999 (non-root) |

Ports (NAS → container):

| NAS | Container | Use |
|---|---|---|
| 19998 | 9999 | web interface (http) |

Data folders:

| NAS | Container | Content |
|---|---|---|
| `DockerAppData/nubase/data` | `/data` | PostgreSQL 15 + pgvector database, Redis state, writable HOME, and generated secrets (mode 600 inside mode 700) |

Archives (dist/):

~~~
b8ca5d0f5654a2effd686630067ff6a4be3ea6d483213e7d8ab2c531898a31bc  nubase_x86_64.tar.gz
c08959235b5c70fdfb9354aa5c126642c8fce2aee4291b0fdf671e812796f878  nubase_aarch64.tar.gz
~~~

## Build and test

~~~sh
make build   # regenerate package/ and dist/ from tos7-spec.json + image-lock.json
make test    # static checks, official TOSAppSelfTestingTool, live Docker smoke test
~~~

No timezone is set: the containers use the NAS timezone. No root, no privileged mode, no host network, no reserved TOS port.

## License

Packaging files: MIT, see [LICENSE](LICENSE). Nubase itself: Apache-2.0, see [NOTICE](NOTICE).
