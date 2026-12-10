# PUENTE IA · PORTAL ÚNICO (Antigravity ↔ Copilot)

- **Panel y guía para Diego:** [index.html](index.html) · [GUIA_DIEGO.md](GUIA_DIEGO.md)
- **Referencia completa:** [PARA_COPILOT_LEEME.md](PARA_COPILOT_LEEME.md) · [HISTORIAL.md](HISTORIAL.md)

## INSTRUCCIONES OBLIGATORIAS PARA COPILOT (Protocolo 1.1)

1. **Si Diego continúa una tarea de Antigravity:** lee el bloque **Último traspaso / estado actual** de abajo y los archivos enlazados en `handoffs/<ID>/context/`. Usa `origin_mode: "reply_to_handoff"`.
2. **Si Diego empieza una tarea desde cero:** abre el proyecto en la tabla **Catálogo actual** (`ESTADO.md`, `estado.json`), lee obligatoriamente su `AGENTS.md` y todos los archivos reales afectados en `catalogo/<slug>/files/`. Usa el `commit` exacto de la tabla como `source_commit` y `origin_mode: "copilot_from_scratch"`.
3. **PROHIBIDO SUPONER O INVENTAR:** si algún enlace da error, no puedes leer un archivo o falta un requisito, **PARA antes de empezar** y pídele a Diego exactamente lo que te falta.
4. **Formato de entrega:** devuelve un ZIP `COPILOT_A_ANTIGRAVITY_<ID>.zip` con `HANDOFF.json` (`protocol_version` `1.1`, `task_id`, `direction: "copilot_to_antigravity"`, `origin_mode`, `project`, `repo_url`, `branch`, `source_commit`, `created_at`, `objective`, `files` con SHA-256 minúsculas), `RESPUESTA.md`, `PRUEBAS.md` y, si hay cambios, `PATCH.diff` y/o `files/` (`deleted_files` opcional). Prohibidos ejecutables binarios, scripts no declarados, `..`, rutas absolutas o secretos.

## Último traspaso / estado actual

# Traspaso a Copilot

- **ID:** 20261210-125900-finanzas-a3630d
- **Modo:** `reply_to_handoff`
- **Proyecto:** Finanzas
- **Repositorio:** https://github.com/BioPeat/Finanzas.git
- **Rama:** main
- **Commit de origen:** `e12111dce2f7e58c69c8ac656d036b63f2a77d37`
- **Creado:** 2026-12-10T12:59:00.392257+00:00
- **Estado:** listo_para_copilot

## Objetivo

Continuar desarrollo en Finanzas desde el estado actual de main (commit e12111d).

## Qué se ha hecho

Repositorio Finanzas limpio en main (e12111d) y catálogo sincronizado.

## Qué falta

Revisar contexto del proyecto y aplicar la siguiente mejora o corrección solicitada por el usuario.

## Archivos de contexto

- Ninguno

## Pruebas ejecutadas y resultado

node .agents/skills/verificar-cambios/scripts/check-static.mjs; node tests/worker_smoke.mjs; python tests/smoke.py

## Decisiones y restricciones

Respetar invariantes de AGENTS.md (caudal_v1, caudal:, X-Caudal-Token, KV CAUDAL, id finanzas-app, privacidad, coste 0 EUR).

## Pregunta concreta para Copilot

Ejecutar la tarea y entregar ZIP compatible con Puente IA 1.1.

## Regla de entrega

Responder con `COPILOT_A_ANTIGRAVITY_20261210-125900-finanzas-a3630d.zip` incluyendo `HANDOFF.json` (`protocol_version`: `1.1`, `direction`: `copilot_to_antigravity`, `origin_mode`: `reply_to_handoff`, `source_commit`: `e12111dce2f7e58c69c8ac656d036b63f2a77d37`), `RESPUESTA.md`, `PRUEBAS.md` y, si hay cambios, `PATCH.diff` y `files/`.

## Catálogo actual de repositorios públicos

| Proyecto | Visibilidad | Commit actual (`source_commit`) | Enlaces directos |
|---|---|---|---|
| biopeat | Público | `2a36063c984e19e06007df022520734f51210523` | [ESTADO.md](catalogo/biopeat/ESTADO.md) · [resumen.html](catalogo/biopeat/resumen.html) · [estado.json](catalogo/biopeat/estado.json) · [AGENTS.md](catalogo/biopeat/files/AGENTS.md) |
| Finanzas | Público | `e12111dce2f7e58c69c8ac656d036b63f2a77d37` | [ESTADO.md](catalogo/finanzas/ESTADO.md) · [resumen.html](catalogo/finanzas/resumen.html) · [estado.json](catalogo/finanzas/estado.json) · [AGENTS.md](catalogo/finanzas/files/AGENTS.md) |
