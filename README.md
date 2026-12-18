# Índice de referencia

> **Para el asistente:** este repo es el punto de entrada. Lee primero **"Mis proyectos"**
> (lo que hay que revisar de verdad) y luego las tablas por área (fuentes de verdad públicas).
> Los repos de referencia son públicos: se clonan por URL, no hace falta copiarlos.

Propietario: `TUUSUARIO` · Última actualización: 2026-12-18

---

## Mis proyectos

| Repo | Qué contiene | Cuándo consultarlo |
|---|---|---|
| [`router-lab`](https://github.com/TUUSUARIO/router-lab) | Exports de RouterOS saneados, scripts `.rsc`, notas de laboratorio CHR/GNS3, checklist de hardening marcada | "revisa mi configuración del MikroTik", cambios de firewall/VPN |
| [`infra-docker`](https://github.com/TUUSUARIO/infra-docker) | `compose.yaml` de mailcow/Nextcloud/uptime-kuma, `.env.example`, notas de despliegue, plan de backup | "monta/arregla el correo o la nube", diagnóstico de TLS o entregabilidad |
| [`landing-demo`](https://github.com/TUUSUARIO/landing-demo) | Web actual (HTML/CSS o Next), capturas, textos y métricas de Lighthouse | "analiza mi web y dame una versión mejorada" |
| [`skills-bank`](https://github.com/TUUSUARIO/skills-bank) | `skills/` con las 6 SKILL.md, `_lib/bootstrap.sh`, `_lib/doctor.sh`, guías en Markdown | arrancar en conversación nueva sin reconstruir nada |

**Nada de esto lleva secretos.** Variables con `.env.example`; claves, tokens y contraseñas fuera.
Los `/export` de router van saneados: IPs públicas, usuarios y claves tapados.

### Qué subir a cada repo

- **`router-lab/`** → `exports/config-AAAA-MM-DD.rsc` · `scripts/*.rsc` · `NOTAS.md` · `hardening-checklist.md`
- **`infra-docker/`** → `mail/compose.yaml` · `mail/.env.example` · `nextcloud/compose.yaml` ·
  `backup/restic-plan.md` · `DESPLIEGUE.md`
- **`landing-demo/`** → el código de la web · `capturas/` · `LIGHTHOUSE.md` (salida de la auditoría)
- **`skills-bank/`** → contenido de `skills-bank.tar.gz` descomprimido

---

## Cómo pido las cosas

```
Revisa github.com/TUUSUARIO/router-lab, exports/config-2026-12-18.rsc.
RouterOS 7.15, CHR para pruebas. Foco: reglas de input y servicios expuestos.
```

```
Usa la skill correo-linux. Dominio en Namecheap, VPS con PTR disponible, 8 cuentas.
Ya tengo A, MX y SPF. Necesito DKIM + DMARC y el compose.
```

```
Analiza github.com/TUUSUARIO/landing-demo y dame una versión mejorada.
Adjunto captura. Prioriza rendimiento móvil y accesibilidad.
```

```
Lee github.com/TUUSUARIO/skills-bank y usa la skill revisar-codigo sobre este repo: <url>
```

---

## Revisión de código

| Repo | Qué resuelve |
|---|---|
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | CVEs en dependencias, imágenes y configs |
| [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) | Secretos filtrados en todo el historial de git |
| [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) | Secretos verificados en vivo (menos falsos positivos) |
| [semgrep/semgrep](https://github.com/semgrep/semgrep) | Patrones de bugs multilenguaje |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | Linter y formateador Python |
| [pre-commit/pre-commit](https://github.com/pre-commit/pre-commit) | Chequeos automáticos antes de cada commit |
| [oxsecurity/megalinter](https://github.com/oxsecurity/megalinter) | 50+ linters en una pasada |
| [kucherenko/jscpd](https://github.com/kucherenko/jscpd) | Código duplicado |
| [renovatebot/renovate](https://github.com/renovatebot/renovate) | Actualización automática de dependencias |
| [google/eng-practices](https://github.com/google/eng-practices) | Criterios objetivos de code review |
| [joho/awesome-code-review](https://github.com/joho/awesome-code-review) | Recursos y checklists de revisión |

## MikroTik / RouterOS

| Repo | Qué resuelve |
|---|---|
| [tikoci/restraml](https://github.com/tikoci/restraml) | Esquema REST por versión: valida rutas y parámetros del `/export` |
| [tikoci/rosetta](https://github.com/tikoci/rosetta) | Docs, comandos y changelogs: evita mezclar sintaxis v6 y v7 |
| [tikoci/lsp-routeros-ts](https://github.com/tikoci/lsp-routeros-ts) | Autocompletado y validación de `.rsc` en VS Code |
| [tikoci/routeros-skills](https://github.com/tikoci/routeros-skills) | Buenas prácticas de RouterOS v7 |
| [eworm-de/routeros-scripts](https://github.com/eworm-de/routeros-scripts) | Scripts de producción: backup, update, firewall |
| [ansible-collections/community.routeros](https://github.com/ansible-collections/community.routeros) | Configuración idempotente y auditable |
| [nshttpd/mikrotik-exporter](https://github.com/nshttpd/mikrotik-exporter) | Métricas Prometheus del router |
| [GNS3/gns3-server](https://github.com/GNS3/gns3-server) | Laboratorio de red virtual antes de tocar producción |

## Correo

| Repo | Qué resuelve |
|---|---|
| [docker-mailserver/docker-mailserver](https://github.com/docker-mailserver/docker-mailserver) | Correo completo en contenedor, didáctico |
| [mailcow/mailcow-dockerized](https://github.com/mailcow/mailcow-dockerized) | Correo con panel web, varios dominios |
| [Mailu/Mailu](https://github.com/Mailu/Mailu) | Despliegue declarativo en Docker |
| [mail-in-a-box/mailinabox](https://github.com/mail-in-a-box/mailinabox) | Puesta en marcha en un comando |
| [stalwartlabs/stalwart](https://github.com/stalwartlabs/stalwart) | Un binario en Rust, JMAP |

## Nube corporativa y servidor Linux

| Repo | Qué resuelve |
|---|---|
| [nextcloud/server](https://github.com/nextcloud/server) | Nube de archivos autoalojada |
| [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | Catálogo de servicios self-hosted |
| [dev-sec/ansible-collection-hardening](https://github.com/dev-sec/ansible-collection-hardening) | Hardening de Linux/SSH/nginx/MySQL repetible |
| [imthenachoman/How-To-Secure-A-Linux-Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) | Guía de endurecimiento justificada |
| [certbot/certbot](https://github.com/certbot/certbot) | Certificados Let's Encrypt con renovación |
| [acmesh-official/acme.sh](https://github.com/acmesh-official/acme.sh) | Cliente ACME en shell puro |
| [restic/restic](https://github.com/restic/restic) | Backups cifrados y restaurables |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | Monitorización y alertas |
| [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) | Almacenamiento S3 propio |
| [minio/minio](https://github.com/minio/minio) | Almacenamiento S3 propio |

## Web

| Repo | Qué resuelve |
|---|---|
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | Componentes accesibles de fábrica |
| [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | Estilos que no colisionan al crecer |
| [tabler/tabler-icons](https://github.com/tabler/tabler-icons) | +7000 iconos SVG ligeros |
| [motiondivision/motion](https://github.com/motiondivision/motion) | Animación con `prefers-reduced-motion` |
| [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse) | Auditoría de rendimiento medible |
| [dequelabs/axe-core](https://github.com/dequelabs/axe-core) | Accesibilidad automatizada |
| [a11yproject/a11yproject.com](https://github.com/a11yproject/a11yproject.com) | WCAG traducido a tareas |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | Prototipo rápido sin build |
| [hakimel/reveal.js](https://github.com/hakimel/reveal.js) | Presentaciones en HTML |

## Vídeo

| Repo | Qué resuelve |
|---|---|
| [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | 9:16, subtítulos, compresión por plataforma |
| [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | Quitar silencios automáticamente |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Transcripción local, sin nube |
| [jianfch/stable-ts](https://github.com/jianfch/stable-ts) | Timings de subtítulo correctos |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Vídeo con datos, generación en lote |
| [Zulko/moviepy](https://github.com/Zulko/moviepy) | Edición por script en Python |
| [mifi/lossless-cut](https://github.com/mifi/lossless-cut) | Cortes sin recodificar |
| [obsproject/obs-studio](https://github.com/obsproject/obs-studio) | Captura y grabación de pantalla |
| [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | Programar publicaciones sin SaaS |

> Nota: `kkroening/ffmpeg-python` está sin mantenimiento desde 2024. Mejor FFmpeg directo o Remotion.

---

## Aviso de seguridad

Este repo es **público**. Antes de cada commit: `gitleaks detect --source . -v`.
Si algo se filtra: **rotar la clave primero**, luego limpiar el historial con `git filter-repo`.
