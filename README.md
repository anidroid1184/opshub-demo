# OpsHub Demo (GitHub Pages)

Demo **estática** de portafolio de **OpsHub**: consola operativa multi-rol para dropshipping.

> **Aviso de origen.** Tomado/adaptado de trabajo desarrollado para cliente (u origen equivalente). Historial reiniciado; secretos y marcas sensibles excluidos. Refactors y esta demo pueden incluir **asistencia de IA**. **No** es el repositorio ni el entorno de producción del cliente.

**Pages:** https://anidroid1184.github.io/opshub-demo/

## Contexto / problema

El producto completo (monorepo local `coinnecta_web`, rama `portfolio/v2`) es un backend FastAPI con frontend Jinja2, JWT por rol, Redis y Postgres/Docker. GitHub Pages solo sirve estáticos: no puede ejecutar FastAPI ni Redis. Esta demo aísla la **UI de portafolio** (login mock + dashboard por rol) para mostrar el look OpsHub sin secretos ni API.

## Decisiones técnicas

| Tema | Decisión | Por qué |
|------|----------|---------|
| Stack demo | HTML/CSS/JS estático + CSS del producto | Deployable en Pages; cero runtime |
| Auth | Mock `sessionStorage` (rol seleccionado) | Pages no puede emitir JWT real |
| Roles | CEO, supervisor, gestores, dropshipper (narrativa + stats fixture) | El producto real filtra menús/API por claim `role` en JWT |
| DB | Ninguna en Pages | Catálogo/órdenes viven en Postgres/SQLite del monorepo |
| Cache | N/A en Pages | Redis en stack Docker del origen (sesiones/colas) |
| Pages vs API | Solo UI mock | FastAPI no corre en Pages |
| Rebrand | **OpsHub** (no marca cliente) | Portafolio público seguro |
| Docker | No en este repo | Compose queda en el monorepo origen |

## Alternativas descartadas

- **SPA Vite/React solo para Pages:** overkill; el front origen ya es MPA HTML/Jinja.
- **Proxy a API pública:** expondría superficie sin valor de demo y requeriría secretos.
- **GitHub Actions construyendo Docker:** Pages no sirve contenedores; solo artefactos estáticos.

## Cómo ver la demo

1. Abre https://anidroid1184.github.io/opshub-demo/
2. Elige un rol mock → Continuar → dashboard con fixtures.

Localmente: sirve la carpeta del repo (`python -m http.server 8080` o Live Server) y abre `/`.

## Cómo correr el backend completo

En el workspace de portafolio (no este repo):

```bash
cd /home/sebastian/projects/portfolio/coinnecta_web   # producto OpsHub
mise trust && mise install
cp .env.example .env   # opcional
mise run up            # API :18000, Redis, Postgres
mise run ready
```

Auth real: JWT (`python-jose` / bcrypt), claims `sub` + `role`. Ver README del monorepo.

## Limitaciones honestas de la demo estática

- No hay login real, persistencia ni llamadas API.
- Los números del dashboard son fixtures.
- No se muestran todos los pantallazos por rol del monorepo; solo una vista representativa.
- Sin Redis, Celery, connectors ni Alembic.

<!-- Generated: 2026-08-09 -->
