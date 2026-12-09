# PUENTE IA · PORTAL ÚNICO (Antigravity ↔ Copilot)

- **Panel y guía para Diego:** [index.html](index.html) · [GUIA_DIEGO.md](GUIA_DIEGO.md)
- **Referencia completa:** [PARA_COPILOT_LEEME.md](PARA_COPILOT_LEEME.md) · [HISTORIAL.md](HISTORIAL.md)

## INSTRUCCIONES OBLIGATORIAS PARA COPILOT (Protocolo 1.1)

1. **Si Diego continúa una tarea de Antigravity:** lee el bloque **Último traspaso / estado actual** de abajo y los archivos enlazados en `handoffs/<ID>/context/`. Usa `origin_mode: "reply_to_handoff"`.
2. **Si Diego empieza una tarea desde cero:** abre el proyecto en la tabla **Catálogo actual** (`ESTADO.md`, `estado.json`), lee obligatoriamente su `AGENTS.md` y todos los archivos reales afectados en `catalogo/<slug>/files/`. Usa el `commit` exacto de la tabla como `source_commit` y `origin_mode: "copilot_from_scratch"`.
3. **PROHIBIDO SUPONER O INVENTAR:** si algún enlace da error, no puedes leer un archivo o falta un requisito, **PARA antes de empezar** y pídele a Diego exactamente lo que te falta.
4. **Formato de entrega:** devuelve un ZIP `COPILOT_A_ANTIGRAVITY_<ID>.zip` con `HANDOFF.json` (`protocol_version` `1.1`, `task_id`, `direction: "copilot_to_antigravity"`, `origin_mode`, `project`, `repo_url`, `branch`, `source_commit`, `created_at`, `objective`, `files` con SHA-256 minúsculas), `RESPUESTA.md`, `PRUEBAS.md` y, si hay cambios, `PATCH.diff` y/o `files/` (`deleted_files` opcional). Prohibidos ejecutables binarios, scripts no declarados, `..`, rutas absolutas o secretos.

## Último traspaso / estado actual

# Resultado de importación y cierre

- **ID:** claridad-rev23-ddce41
- **Modo de origen:** `copilot_from_scratch`
- **Proyecto:** Finanzas
- **Repositorio:** https://github.com/BioPeat/Finanzas.git
- **Rama:** main
- **Commit de origen:** `9ec80c24d5f24ac5cd9cfcc2373d1aa8fc6d5b83`
- **Commit final:** `ae58154a260476163a06041c4f8cbdb94e54e8b3`
- **Estado:** `applied`
- **Registrado (UTC):** 2026-12-09T14:24:32.417253+00:00

## Resumen

Rediseño visual Claridad (C01-C20) revisado y fusionado sobre v12 rev 23 -> rev 24 preservando Flujo dual, Avisos accionables, Plan BTC DCA, Derivados y Copiloto anti-poisoning.

## Pruebas ejecutadas en Antigravity

check-static.mjs TODO OK; smoke.py TODO OK; revisión visual 390x844 y 1440x900 claro/oscuro OK

## Notas

Sin incidencias adicionales.

## Catálogo actual de repositorios públicos

| Proyecto | Visibilidad | Commit actual (`source_commit`) | Enlaces directos |
|---|---|---|---|
| biopeat | Público | `2a36063c984e19e06007df022520734f51210523` | [ESTADO.md](catalogo/biopeat/ESTADO.md) · [resumen.html](catalogo/biopeat/resumen.html) · [estado.json](catalogo/biopeat/estado.json) · [AGENTS.md](catalogo/biopeat/files/AGENTS.md) |
| Finanzas | Público | `47fa2afb3bcc70f2b3ab7614e35cbf07120b32f9` | [ESTADO.md](catalogo/finanzas/ESTADO.md) · [resumen.html](catalogo/finanzas/resumen.html) · [estado.json](catalogo/finanzas/estado.json) · [AGENTS.md](catalogo/finanzas/files/AGENTS.md) |
| estadisticas | Privado | - | No copiado (usar PairDrop) |
